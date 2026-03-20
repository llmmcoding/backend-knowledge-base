# Backend Knowledge Base - Java 后端技术知识库

## 知识库目录结构

```
backend-knowledge-base/
├── java-backend/                    # Java 后端技术栈
│   ├── distributed-systems/         # 分布式系统
│   │   ├── cap-theorem.md          # CAP 理论
│   │   ├── consensus-algorithms.md  # 一致性算法 (2PC/3PC/Paxos/Raft/ZAB)
│   │   └── framework-consensus.md   # 主流框架一致性算法对比
│   ├── distributed-transaction/     # 分布式事务 (待完善)
│   ├── microservices/               # 微服务架构 (待完善)
│   ├── jvm/                         # JVM 原理与调优 (待完善)
│   ├── concurrency/                 # 并发编程 (待完善)
│   ├── spring-framework/            # Spring 全家桶 (待完善)
│   └── design-patterns/             # 设计模式 (待完善)
├── big-data/                        # 大数据技术栈 (待完善)
│   ├── hadoop-ecosystem/           # Hadoop 生态
│   ├── spark/                      # Spark
│   ├── flink/                      # Flink
│   └── data-warehouse/             # 数据仓库
└── ai/                             # AI 技术栈 (待完善)
    ├── machine-learning/           # 机器学习
    ├── deep-learning/              # 深度学习
    └── llm/                        # 大语言模型
```

## 已填充内容

### ✅ 分布式系统基础

| 文档 | 内容概述 |
|------|---------|
| [CAP 理论](./distributed-systems/cap-theorem.md) | CAP 定理详解、三种组合、实际系统选择 |
| [一致性算法](./distributed-systems/consensus-algorithms.md) | 2PC/3PC、Paxos、Raft、ZAB 算法详解 |
| [框架一致性算法对比](./distributed-systems/framework-consensus.md) | Kafka、ZooKeeper、Nacos、RocketMQ 一致性实现 |

## 内容规划

### 下一阶段 (Priority 1)

- [ ] 分布式事务：TCC、Saga、Seata
- [ ] 微服务：服务拆分、服务治理、服务网格
- [ ] JVM：内存模型、GC 算法、性能调优

### 后续规划

- [ ] Java 并发编程
- [ ] Spring Boot/Cloud 源码分析
- [ ] 大数据生态（Hadoop、Spark、Flink）
- [ ] AI 基础（机器学习、深度学习、LLM）

## 使用说明

1. 所有文档使用 Markdown 格式
2. 包含详细的架构图和流程图（使用 ASCII 图或 Mermaid）
3. 理论与实践相结合，包含代码示例
4. 定期更新，跟进技术发展

---

**最后更新**: 2026-03-20
