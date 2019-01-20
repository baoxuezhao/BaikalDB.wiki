## 概述
分布式事务主要用于在分布式存储环境下，保证数据更新的ACID特性。同一事务内部在不同region上的数据更新，要么全部成功，要么全部失败。

目前BaikalDB实现了Read Committed 级别的分布式事务，支持单语句事务（autocommit=1模式下的DML形成单语句事务）和使用显式控制命令的多语句事务。
BaikalDB的分布式事务实现利用了RocksDB单机引擎的[两阶段提交](https://github.com/facebook/rocksdb/wiki/Two-Phase-Commit-Implementation) 和Savepoint机制。其中Savepoint仅用来支持跨region的更新语句的一致性，并不支持用户通过SQL设置保存点。

## 事务相关功能列表
BaikalDB支持的事务相关的SQL语句包括：
* 事务开始 BEGIN / START TRANSACTION
* 事务提交COMMIT
* 事务回滚ROLLBACK
* 设置自动提交状态SET AUTOCOMMIT=0/1

BaikalDB支持的事务相关gflags如下：

| 模块 | gflags | 类型 | 含义 |
| - | :-: | :-: | :- |
| baikaldb | fetch_instance_id| bool | baikaldb模块启动时是否通过baikalMeta获取全局唯一的实例id, 如果为false，则该baikaldb实例无法使用事务功能。|
| baikaldb | recovery_db_path | string | baikaldb模块事务LOG存储路径，用户baikaldb实例挂掉后的事务恢复。 |
| baikaldb | default_2pc | bool | 是否对单条DML开启分布式事务，如果为false，无法保证修改操作在多个region上的一致性，但性能会比true时有提升 |
| baikalStore | rocks_transaction_lock_timeout_ms | integer | 事务中DML对记录加锁时的等待超时(单位ms)，具体含义请参考RocksDB TransactionDBOptions::transaction_lock_timeout |
| baikalStore | rocks_default_lock_timeout_ms | integer | 事务中DML对记录加锁时的等待超时(单位ms)，具体含义请参考RocksDB TransactionDBOptions::default_lock_timeout |

对于单DML语句，可以通过在SQL前添加/\*{"enable_2pc":true}\*/ 或 /\*{"enable_2pc":false}\*/ 注释来强制打开/关闭两阶段提交。如果不加注释，则使用default_2pc gflag的默认设置。

## 查询计划
### 查询计划的生成逻辑

事务控制命令（Begin，Commit，Rollback）生成逻辑查询计划的代码在文件`src/new_logical_plan/transaction_planner.cpp`中，自动提交命令（set autocommit=0/1）生成逻辑查询计划的代码在文件`src/new_logical_plan/setkv_planner.cpp`的set_autocommit函数中。

对于单条DML语句的隐式事务，如果开启两阶段提交功能，则会通过LogicalPlanner::set_dml_txn_state（`src/new_logical_plan/logical_planner.cpp`）函数获取事务id，并设置事务状态。

逻辑查询计划生成后，会生成相应的物理查询计划，在该阶段对事务相关的逻辑查询计划树进行变幻，分别构造出在BaikalStore和BaikalDB端执行的计划节点，并在两部分中间插入FetchNode节点来处理两个服务之间的网络交互。物理查询计划的代码参考`src/physical_plan/separate.cpp`的separate_begin，separate_commit, separate_rollback和separate_autocommit_dml_2pc函数。

### 单语句事务的执行计划
根据用户对一致性和性能的权衡，单DML语句可以开启或者关闭两阶段提交（2PC）功能。在2PC开启时，生成的查询计划如下图所示：

![image](https://github.com/baoxuezhao/BaikalDB/blob/master/docs/resources/single_stmt.png)

其中PacketNode, CommitNode和所有的FetchNode均在baikaldb端执行，FetchNode的child在BaikalStore端执行。具体流程如下：
1. CommitNode首先调用FetchNode1, 为了减少baikaldb和baikalStore之间的网络交互次数，FetchNode1并不会将StoreBegin（对应seq_id=1）立即发送到对应的baikalStore端并执行，而是缓存在baikaldb的当前mysql会话（NetworkSocket）中。
2. CommitNode调用FetchNode2, FetchNode2将StoreDML（对应seq_id=2）缓存到当前会话中。
3. CommitNode调用FetchNode3, FetchNode3将StoreBegin，StoreDML和StorePrepare（seq_id=3）打包，根据DML操作对应的keys（或key的范围）路由信息，将打包请求通过rpc发送到BaikalStore端对应的Region上，按照seq_id的顺序依次执行Begin，DML和Prepare命令。在Region上，这三个命令也被打包在一条RAFT指令中执行。
4. 如果FetchNode3返回成功，即所有的Region上均执行成功，CommitNode调用FetchNode4，进而调用StoreCommit（seq_id=4）节点，在DML操作影响的所有region上执行本地Commit操作。如果FetchNode3返回失败，CommitNode则调用FetchNode5，进而调用StoreRollback（seq_id=5）节点，在所有DML的Region上执行回滚操作。

### 多语句事务的执行计划
多语句事务是由BEGIN （或SET AUTOCOMMIT=0） ... COMMIT/ROLLBACK（SET AUTOCOMMIT=1）及其中间包围的若干条连续查询或修改语句组成的。
![image](https://github.com/baoxuezhao/BaikalDB/blob/master/docs/resources/multi_stmt_plan.png)

上图展示了一个多语句事务的执行计划，每条用户语句（事务控制语句/DML语句/SELECT查询语句）对应一个执行计划树。每条语句的seq_id递增（Commit语句占用两个seq_id，因为内部会拆分成Prepare和Commit两条命令）。
每个BaikalDB与Client的连接实例（NetworkSocket对象）上，保存了以下与事务相关的数据：
* **事务ID（txn_id）**。事务ID由两部分组成，BaikalDB全局唯一的实例ID（server_instance_id，占用3 bytes，由BaikalMeta统一分配）和BaikalDB实例内部ID（5 bytes，实例内部全局唯一且递增）。
* **事务内部序列ID（seq_id）**。当前命令在事务内部的序列号，在事务内由1开始连续递增。
* **自动提交状态（autocommit）**。
* **BaikalDB实例ID（server_instance_id）**。
* **待回滚的命令ID（need_rollback_seq）**。在“带保存点的局部回滚实现”一节将详细介绍。
* **事务所有命令集合（cache_plans）**。缓存了事务中的所有命令的执行计划，用于在事务执行过程中发生Region分裂或RAFT切主时进行重试。
* **事务修改的所有Region信息（region_infos）**。缓存了事务中所有DML命令修改的Region的元信息，用作事务控制命令（BEGIN, PREPARE, COMMIT/ROLLBACK）的路由信息。

## 查询执行
### BaikalDB端

### BaikalStore端

