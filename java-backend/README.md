# Java 后端知识库 - 学习路径

## 第一阶段：分布式系统基础

### 1. CAP 理论
- [x] [CAP 定理](./distributed-systems/cap-theorem.md)
  - 一致性、可用性、分区容错性
  - CP/AP/CA 系统对比
  - 实际系统选择策略

### 2. 一致性算法
- [x] [一致性算法详解](./distributed-systems/consensus-algorithms.md)
  - 2PC/3PC：分布式事务基础
  - Paxos：分布式共识算法
  - Raft：更易理解的共识算法
  - ZAB：ZooKeeper 专用协议

### 3. 主流框架实现
- [x] [框架一致性算法对比](./distributed-systems/framework-consensus.md)
  - Kafka：ISR + HW / KRaft
  - ZooKeeper：ZAB 协议
  - Nacos：Raft + Distro
  - RocketMQ：主从复制 / Dledger

## 第二阶段：分布式事务（进行中）

- [ ] 本地事务与隔离级别
- [ ] 分布式事务理论基础
- [ ] TCC 模式
- [ ] Saga 模式
- [ ] 本地消息表
- [ ] Seata 分布式事务框架

## 第三阶段：微服务架构

- [ ] 服务拆分原则
- [ ] 服务注册与发现
- [ ] 负载均衡
- [ ] 熔断降级
- [ ] 链路追踪
- [ ] 服务网格（Service Mesh）

## 第四阶段：JVM 与性能

- [ ] JVM 内存模型
- [ ] 垃圾回收算法
- [ ] JVM 调优实践
- [ ] 线上问题排查

## 第五阶段：并发编程

- [ ] Java 内存模型（JMM）
- [ ] synchronized 与锁优化
- [ ] JUC 包核心类
- [ ] 线程池原理与调优
- [ ] 异步编程模型

## 推荐学习顺序

```
CAP 理论
    ↓
一致性算法 (Raft优先，理解Leader选举和日志复制)
    ↓
框架实现对比 (Kafka/ZooKeeper等)
    ↓
分布式事务 (理解 BASE 理论)
    ↓
微服务架构
    ↓
JVM + 并发编程 (深入 Java 基础)
```
