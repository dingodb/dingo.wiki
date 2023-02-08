# Features about DingoDB

## 1. 架构升级(存储层改C++)
  - 提供高效的复制架构
     - 系统框架开销小
     - 系统架构并发吞吐大
  - Coordinator重构
  - 增加组件Store
  - 扩展SDK能力提供高频计算能力

## 2.新产品特性
  - 存储层功能
     - Region的自动分裂
     - Region的可运维行
        - 新增节点
        - 节点故障替换
        - 删除节点
        - 增加Raft Learner
        - 相关监控（节点实例、Region、磁盘、Log级监控）
     - 跨集群复制
     - 分区与分区内分表的关系
     - 索引
        - 局部二级索引
  - 存储层扩展性要求
     - 官方RocksDB
     - ClickHouse library

## 3.计算层
  - 计算下推
  - SQL优化对应的Metric信息
  - MySQL语义支持