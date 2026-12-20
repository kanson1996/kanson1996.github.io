---
title: 从关键词到语义搜索：百亿级 Agent 检索的工程化笔记
date: 2026-12-20 10:00:00
tags:
  - Milvus
  - 向量数据库
  - Agent
  - RAG
  - 架构
categories: 技术
description: 结合 Milvus Meetup 北京站笔记与官方文档，整理 Agent 检索的混合检索、多租户、热温冷分层、Snapshot、CDC 与成本优化要点。
---

上一篇写了 Milvus Meetup 北京站的整体见闻，这一篇把技术细节拆开：如果真要为一个 Agent / RAG 应用设计检索层，Milvus 这套体系里有哪些能力值得了解，哪些参数和取舍需要提前想清楚。

<!--more-->

## 1. Agent 检索到底难在哪

做一次 Demo 很容易：文档切片 → embedding → 存向量库 → top-k 相似度。难的是上线之后：

- **查得准**：用户问“E-2024 版接口的限流策略是什么”，纯语义召回可能召回一堆“限流”相关但版本不对的段落；需要关键词/稀疏向量 + 标量过滤；
- **查得全**：同义词、口语化描述、跨语言表达，需要语义召回兜底；
- **查得便宜**：全量数据常驻内存很贵；离线数据、冷数据、罕见查询不应拉高整体成本；
- **租户隔离**：SaaS 场景成百上千甚至百万租户，不可能每租户一个 Collection；
- **可回滚、可评测**：Embedding 模型一换，之前的评测集和历史版本怎么固定？
- **平台自身可靠**：跨区域容灾、迁移、升级不能停服，这些是生产系统的老问题。

这也解释了为什么 Milvus 的能力列表越来越“宽”：它不只是在做 ANN，而是把检索相关的数据基础设施一件件补上。

## 2. 混合检索：一个请求背后的多路召回

结合官方文档和现场笔记，Milvus 支持的能力可以这样看：

- **稠密向量检索**：经典 ANN，负责语义召回；
- **稀疏向量 / 学习型稀疏**：SPLADE 等模型产生的稀疏表示，兼顾关键词与语义；
- **BM25 全文检索**：原生全文检索，覆盖专有名词、编号、精确短语；
- **标量 / JSON / 地理过滤**：和向量条件组合，做权限、时间、租户、业务维度裁剪；
- **结果融合与重排**：RRF、加权融合、Boost/Decay 函数、模型化重排器。

一个典型的混合检索链路大致是：

```text
query
 ├─ 语义向量编码 ──→ 稠密向量 ANN ──┐
 ├─ BM25/稀疏编码 ─→ 全文/稀疏检索 ──┼─→ RRF/加权融合 → 过滤/重排 → top-k 上下文
 └─ 标量条件(租户/权限/时间) ────────┘
```

京东云 Milvus 的公开文章里明确提到：关键词相关性检索与向量语义检索协同，通过 RRF 及重排序筛选知识片段，为大模型生成回答提供上下文。这套组合基本已经成为 RAG 的“标准答案”。

## 3. Partition Key：多租户的折中艺术

Milvus 官方文档把多租户分成四个层级：数据库级、Collection 级、分区级、Partition Key 级。

| 维度 | 数据库级 | Collection 级 | 分区级 | Partition Key 级 |
|---|---|---|---|---|
| 数据隔离 | 物理 | 物理 | 物理 | 物理 + 逻辑 |
| 最大租户数 | 默认 64 | 默认 65,536 | 每 Collection 1,024 | 数百万 |
| Schema 灵活性 | 高 | 中 | 低 | 低 |
| RBAC | 支持 | 支持 | 不支持 | 不支持 |
| 跨租户搜索 | 不支持 | 不支持 | 支持 | 支持 |

Partition Key 的核心机制是：所有租户共享一个 Collection 和 Schema，写入时按 Partition Key 的值自动路由到最多 16 个物理分区。优点是租户数可以做到百万级、运维简单；代价是隔离性相对弱、没有 RBAC、对热冷数据管理有限制。

一个容易踩的坑：**Partition Key 字段要建标量索引**。因为一个物理分区里会混多个租户，如果不建索引，分区内按租户过滤可能退化成全表扫描。

## 4. 热温冷分层与对象存储（S3 / MinIO）

这是我觉得最值得私有化/成本敏感场景认真研究的一块。Milvus 2.6.4+ 的分层存储（Tiered Storage）把“数据加载”和“数据缓存”拆开了：

- 加载 Collection 时，QueryNode 只加载轻量元数据（Schema、索引定义、块映射等）；
- 字段数据按**块**为单位按需拉取；索引文件按**段**为单位按需加载；
- 支持**预热（warm-up）**：在 Cluster / Collection / Field / Index 级别配置；
- 支持**驱逐（eviction）**：LRU、内存/磁盘低高水位线、缓存 TTL；
- 对象存储可用 S3、MinIO 等。

官方配置模板长这样（节选）：

```yaml
# milvus.yaml
queryNode:
  segcore:
    tieredStorage:
      warmup:
        scalarField: sync
        scalarIndex: sync
        vectorField: disable
        vectorIndex: sync
      evictionEnabled: true
      backgroundEvictionEnabled: true
      memoryLowWatermarkRatio: 0.75
      memoryHighWatermarkRatio: 0.80
      diskLowWatermarkRatio: 0.75
      diskHighWatermarkRatio: 0.80
      cacheTtl: 604800   # 7 days
```

几个注意点：

1. **QueryNode 资源不要和其他工作负载共享**。分层存储会按可用资源判断水位，共享资源可能导致误判甚至崩溃；
2. 冷数据首次查询延迟会变高，延迟敏感业务要预热或保留满载模式；
3. 持久性由对象存储保证，分层存储管理的是 QueryNode 的缓存，不是删数据；
4. 内存、磁盘、MinIO/S3 本质上是同一套“热—温—冷”成本模型：热数据在内存/本地 NVMe，冷数据回到对象存储。

## 5. Snapshot：不复制数据的时间点视图

Embedding 升级、评测集版本、线上误操作回滚，这些都需要“回到某个时间点”。传统做法是全量备份，但向量数据动辄 TB 级。

Milvus / Zilliz Cloud 的 Snapshot 用 metadata + manifest 引用对象存储中的既有段文件（sealed segments、index files、delete logs），不复制全量数据：

- 创建和恢复速度快；
- 适合短期版本管理、评测、回滚；
- 建议命名体现用途（如 `before_model_v2`），并定期清理过期快照；
- 有了 Snapshot，Embedding 模型升级可以走“新增可空向量字段 → 回填 → 快照评测 → 切流”的平滑路径（Zilliz Cloud 的 Milvus 3.0 能力里也提到了在线 Schema 演进、快照评测）。

## 6. CDC：跨区域同步与一致性

现场笔记里“京东云 CDC 跨区域集群数据同步，一致性”这一条，对应的正是 Milvus CDC（Change Data Capture）：

- 拓扑：**单主一备 / 单主多备**；主集群读写，备集群只读、拒绝直接写入（防脑裂）；
- **不支持主动-主动/多主写入**；
- 计划内切换（Switchover）：等待剩余数据复制完再切，RPO=0；
- 故障转移（Failover）：立即提升备集群，可能丢失尚未复制的写入；
- CDC 延迟（lag）是核心监控指标；
- 批量导入在 CDC 拓扑下需要 2PC（`auto_commit=false`）。

这套语义和传统数据库的主备非常像，目的是给跨区域容灾、零 downtime 迁移提供一套原语。工程上要注意：不要把它当成“双活”，写入模型不对。

## 7. Batch Jobs：向量数据治理

Zilliz Cloud 的 Batch Jobs 提供了几类很实用的离线能力：

- 主键去重（Primary-Key Deduplication）
- 向量相似度去重（Vector Similarity Deduplication）
- K-Means 聚类（可用于聚类分析、打标、数据策展）
- 异常检测（Anomaly Detection，找出显著偏离主流分布的 embedding，可能对应脏数据、异常样本、需要重嵌入的数据）
- 数据回填（Data Backfill）

这和我们做评测数据/内容安全样本治理的需求高度重合：**去重、聚类打标、异常检测、回填**，正好是一条数据清洗闭环。

## 8. 成本：专属、Serverless 与 On-Demand

笔记里出现了“Zilliz Cloud、snapshot、zilliz studio、自动驾驶、S3”等关键词。结合 Zilliz 公开的 Vector Lakebase 资料，可以看到一个很清晰的成本分层：

- **在线服务（Real-Time Serving）**：内存/本地 SSD 缓存热数据，毫秒级延迟，适合高并发线上业务；
- **按需湖上检索（On-Demand Lake Search）**：数据与索引常驻对象存储，按请求加载命中的索引分片与数据块，按 CU 分钟计费；
- **External Collection**：不搬数据，直接对对象存储里的 Iceberg / Lance / Parquet / Vortex 建索引（只读、需要手动刷新）；
- **Talon**：共享远程 NVMe SSD 缓存层，提升 On-Demand 重复查询的响应速度；
- **离线场景**（如自动驾驶 Corner Case 挖掘、训练语料去重）：算力集中投入几小时，其余时间空闲——按需模式能把成本从长期常驻集群降下来。

一句话总结：**在线看延迟、离线看成本，两套计算形态共用同一份对象存储数据**。

## 9. 给落地项目的一份检查清单

如果明天要为一个 RAG/Agent 项目选型或压测，我会先问这些问题：

- [ ] 检索是纯语义，还是需要关键词/编号/专有名词？→ 是否上混合检索
- [ ] 有没有权限/租户/时间/业务过滤？→ 是否设计 Partition Key 与标量索引
- [ ] 数据量、热数据比例？→ 是否需要分层存储、预热策略、MinIO/S3
- [ ] 是否需要回滚和评测版本？→ Snapshot 策略、命名与清理
- [ ] 是否跨区域/多活？→ CDC 单主备语义、lag 监控
- [ ] 是否有大量清洗/去重/聚类/异常检测任务？→ Batch Jobs
- [ ] 查询并发与延迟 SLA？→ 专属/按需/缓存分层
- [ ] 冷数据首次查询延迟可接受吗？→ 满载 vs 分层存储的取舍

## 写在最后

从官方文档能看到，Milvus 正在把“检索”做成一个完整的数据基础设施：混合检索保证召回，分区键解决多租户，分层存储和按需计算解决成本，Snapshot/CDC 解决版本与容灾，Batch Jobs 解决数据治理。

这篇更多是带参数的技术笔记，下一篇我会从 Datastrato 的分享出发，聊企业 AI Context：**为什么加一个向量库还不够，语义层和元数据控制平面到底解决什么问题**。

## 参考

- [Milvus 中文文档：分层存储概述](https://milvus.io/docs/zh/tiered-storage-overview.md)
- [Milvus 中文文档：Milvus CDC](https://milvus.io/docs/zh/milvus_cdc_overview.md)
- [Milvus 中文文档：实现多租户功能](https://milvus.io/docs/zh/multi_tenancy.md)
- [Zilliz Cloud 文档：Batch Jobs](https://docs.zilliz.com/docs/batch-jobs)
- [Zilliz Cloud 文档：Snapshot](https://docs.zilliz.com.cn/docs/snapshots)
- [Zilliz：Vector Lakebase 全面 GA](https://zilliz.com.cn/blog/zilliz-vector-lakebase-ga-lake-search)
- [京东云 Milvus 规模化 AI 实践](https://jishuzhan.net/article/2133385746320560129)

> 说明：本文结合个人参会笔记与公开文档整理，具体能力/版本支持请以所用 Milvus 或 Zilliz Cloud 版本文档为准。
