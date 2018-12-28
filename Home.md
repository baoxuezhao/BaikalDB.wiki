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

### 单语句事务的执行计划


### 多语句事务的执行计划


## 查询执行