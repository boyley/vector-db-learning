# 03 · Qdrant（轻量高性能向量库）

> Qdrant 是 **Rust 写的单二进制向量数据库**：又轻、又快、过滤能力强、上手快。想要"现代、轻量、还能扛生产"的默认选择。适合中小规模到中大规模、对**元数据过滤 + 低延迟检索**要求高的场景。重要度 ⭐⭐⭐。

## 🎯 一句话定位

**想要"又轻又快又好用"的现代向量库 → 选 Qdrant。** 它用 **Rust** 写、**单二进制无外部依赖**（一个容器就能跑，不像 Milvus 要 etcd + MinIO 三件套），启动秒级、上手快；性能好（HNSW 图索引）、**payload 过滤能力是招牌强项**（带条件的语义检索又快又准），还自带 Web Dashboard。它踩在 Milvus（专业但重）和 pgvector（省事但性能/规模有限）之间的甜点位：**比 pgvector 更快更能扩，比 Milvus 更轻更好维护**。学习、原型、到千万级生产都能用。

## 📖 核心概念 / 架构

**Qdrant 为什么"轻"？** 它是单个 Rust 二进制，**数据、向量、索引、payload 全存在自己进程 + 本地磁盘**（默认 `./storage`），没有 etcd/MinIO/ZooKeeper 之类外部依赖。一个容器起来就是完整可用的向量库——这是它相对 Milvus 最大的体验差异。

**核心数据模型：**

| 概念 | 类比 | 说明 |
|---|---|---|
| **Collection 集合** | 表 | 一批同结构向量的容器；建时定 **vector 配置**：`size`(维度) + `distance`(度量) |
| **Point 点** | 行 | 最小数据单元 = `id` + `vector`(向量) + **`payload`(元数据 JSON)** |
| **payload 元数据** | 列/文档字段 | 任意 JSON（category、time、tags、原文…），检索时可**按它过滤** |
| **filter 过滤** | WHERE | Qdrant 招牌：`must`/`should`/`must_not` 组合条件，**过滤 + 向量检索一起做** |
| **HNSW 索引** | 索引 | 默认 ANN 图索引，查询快、召回高；建在向量上，Qdrant 自动维护 |
| **distance 度量** | — | `Cosine` / `Dot`(点积) / `Euclid`(欧氏)，**建集合时定死，检索沿用** |

```
Collection(集合)  ── vectors: { size: 1536, distance: Cosine }  + HNSW 索引
 └─ Points: 一条条 { id, vector:[...], payload:{ text, category, year, ... } }
      检索: 给 query 向量 → HNSW 找 Top-K 最相似
            └─ 可带 filter: 只在 payload 满足条件(category=="tech" && year>2020)的点里找
```

> **payload 过滤是 Qdrant 的核心卖点**：它把"向量相似"和"结构化条件"深度融合——不是"先粗筛再暴力算"，而是过滤与 HNSW 图遍历协同（filterable HNSW），带过滤也能保持高性能。对 RAG 很关键（"只在某部门/某时间段的文档里语义检索"）。

## 🐳 Docker 部署

**1) 一键启动**（本目录已备好 [`docker-compose.yml`](docker-compose.yml)，就一个容器）：

```bash
cd 03-qdrant
docker compose up -d           # 后台启动 1 个容器（秒级就绪，无外部依赖）
docker compose ps              # 看 qdrant 状态
```

**2) 验证就绪**：

```bash
# 根路径返回版本信息即就绪
curl http://localhost:6333
# 输出类似：{"title":"qdrant - vector search engine","version":"1.12.4",...}

# 看已有集合
curl http://localhost:6333/collections
```

**3) 关键端口 / 可视化**：

| 端口 | 用途 |
|---|---|
| **6333** | ★ REST API + **Web Dashboard**（浏览器开 http://localhost:6333/dashboard 可视化建集合/看点/跑检索） |
| **6334** | ★ gRPC 服务——**Java/Spring AI 客户端连这个**（比 REST 快、生产首选） |

**4) 停止 / 清理**：

```bash
docker compose down            # 停容器（数据卷 ./storage 保留）
docker compose down -v         # 连数据一起删（或手动 rm -rf ./storage）
```

> 💡 Web Dashboard（http://localhost:6333/dashboard）自带 Console，可直接在浏览器里敲 REST 请求、可视化看向量分布，调试比命令行直观得多。

## 🔧 基础使用

Qdrant 的 REST API 非常直白，先用 **curl** 把完整流程跑一遍（建集合 → upsert 点 → 带过滤检索）。生产用 Java/Python 官方客户端或 Spring AI（见下节）。

**1) 建 collection**（定维度 `size` + 度量 `distance`）：

```bash
curl -X PUT http://localhost:6333/collections/demo_docs \
  -H 'Content-Type: application/json' \
  -d '{
        "vectors": { "size": 4, "distance": "Cosine" }
      }'
# size=4 仅演示；真实用 embedding 模型维度(如 1536)。distance: Cosine/Dot/Euclid
```

**2) upsert points**（向量 + payload 元数据；upsert = 有则更新、无则插入）：

```bash
curl -X PUT http://localhost:6333/collections/demo_docs/points \
  -H 'Content-Type: application/json' \
  -d '{
        "points": [
          { "id": 1, "vector": [0.1,0.2,0.3,0.4],
            "payload": { "text": "Java 教程", "category": "tech", "year": 2024 } },
          { "id": 2, "vector": [0.2,0.1,0.4,0.3],
            "payload": { "text": "Python 教程", "category": "tech", "year": 2021 } }
        ]
      }'
```

**3) search**（给查询向量取 Top-K，可带 **filter** 按 payload 过滤）：

```bash
curl -X POST http://localhost:6333/collections/demo_docs/points/search \
  -H 'Content-Type: application/json' \
  -d '{
        "vector": [0.1,0.2,0.3,0.35],
        "limit": 2,
        "with_payload": true,
        "filter": {
          "must": [
            { "key": "category", "match": { "value": "tech" } },
            { "key": "year",     "range": { "gte": 2022 } }
          ]
        }
      }'
# 只在 category=="tech" 且 year>=2022 的点里做向量 Top-2 检索，返回 payload
```

> 关键点：**建集合定 `size`(维度) + `distance`(度量) → upsert 点(向量 + payload) → search 给查询向量 + limit + 可选 filter**。`filter` 支持 `must`(与)/`should`(或)/`must_not`(非) 组合，`match`(等值)、`range`(区间)、`geo` 等条件——这就是 Qdrant 过滤强的体现。

## 🌱 Java / Spring AI 集成

做 RAG 时用 Spring AI 的 `QdrantVectorStore`，把"embedding + 存 + 检索 + 过滤"封装好，业务代码只面对 `VectorStore` 接口：

```xml
<!-- Spring AI 1.1.x：Qdrant 向量库 starter（版本由 Spring AI BOM 托管，无需写 version） -->
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-vector-store-qdrant</artifactId>
</dependency>
```

```yaml
# application.yml（属性名以你的 Spring AI 版本官方文档为准）
spring:
  ai:
    vectorstore:
      qdrant:
        host: localhost
        port: 6334                 # ★ gRPC 端口（不是 6333 REST）
        collection-name: vector_store
        use-tls: false
        # api-key: xxx             # 生产/云端开鉴权时填
        initialize-schema: true    # 首次自动建 collection（维度取自 EmbeddingModel）
```

```java
// 注入即用：add 会自动调 EmbeddingModel 把文档转向量再存；search 自动向量化查询
@Autowired VectorStore vectorStore;

// 入库（Map 里的字段会作为 Qdrant payload 存下来，可用于过滤）
vectorStore.add(List.of(
    new Document("Qdrant 是 Rust 写的轻量向量库", Map.of("category", "tech", "year", 2024)),
    new Document("Spring AI 让 Java 调大模型很简单",   Map.of("category", "tech", "year", 2023))
));

// 语义检索 Top-3 + payload 过滤（Spring AI 表达式转成 Qdrant filter）
List<Document> hits = vectorStore.similaritySearch(
    SearchRequest.builder()
        .query("轻量向量库是什么")
        .topK(3)
        .filterExpression("category == 'tech' && year >= 2024")
        .build());
```

> 注意 **Spring AI 连的是 6334 gRPC 端口**（不是 6333 REST）。`Document` 的 metadata 会作为 **payload** 存入 Qdrant，从而支持 `filterExpression` 过滤——这正是 Qdrant 过滤强的价值在框架层的体现。换库时业务代码几乎不变（面向 `VectorStore` 接口编程），框架 RAG 代码见 [`../../ai-learning/spring-ai-learning`](../../ai-learning/spring-ai-learning)。

## 🎯 适用场景 / 选型

**选 Qdrant**：想要**轻量部署**（单二进制、一个容器、秒级起）+ **高性能**（Rust + HNSW）+ **强元数据过滤**（带条件的语义检索）。从学习原型到千万级生产都能覆盖，是"现代默认选择"。

**别选 Qdrant / 选别的**：
- **已有 PostgreSQL 且量不大** → 用 **pgvector**，复用现有数据库，少维护一套系统。
- **数据量海量（十亿级）、要 DiskANN/GPU/多角色水平扩展** → 用 **Milvus**，专业但运维重。
- **只要内存里跑通原型、几千条** → Chroma / SimpleVectorStore 更省事。

| 维度 | Qdrant | Milvus | pgvector |
|---|---|---|---|
| 部署复杂度 | ★ 单二进制/1 容器 | 三件套/组件多 | 复用 PG，最省 |
| 性能/规模 | 高 / 千万级+ | 最高 / 十亿级 | 中 / 百万级 |
| 元数据过滤 | ★★★ 招牌强项 | 支持 | SQL WHERE，天然强 |
| 适合 | 又轻又快又好用 | 海量专业生产 | 已有 PG、量不大 |

## ❓ 高频面试题

**Q：Qdrant 是什么？相比 Milvus、pgvector 它的定位和优势在哪？**
A：Qdrant 是 **Rust 写的开源向量数据库**，核心卖点是**单二进制、无外部依赖、轻量、上手快、性能好、过滤能力强**。定位在 Milvus 和 pgvector 之间的甜点位：**比 pgvector 更快、更能扩、原生为向量检索设计**（专用 HNSW + filterable 索引）；**比 Milvus 轻得多**——Milvus 单机都要 etcd + MinIO + Milvus 三容器，Qdrant 一个容器就是完整向量库，运维成本低得多。所以想"又轻又快又好用、又能上生产"时选 Qdrant；已有 PG 且量不大选 pgvector；数据海量、要 DiskANN/GPU/水平扩展的专业场景选 Milvus。

**Q：Qdrant 的 payload 过滤是怎么回事？为什么说它是强项？**
A：Qdrant 每个 **Point** 除了 `id` + `vector`，还能挂任意 JSON **payload**（category、time、tags、原文等元数据）。检索时可带 **filter**（`must`/`should`/`must_not` 组合，配 `match` 等值、`range` 区间、`geo` 地理等条件），实现"带条件的语义检索"。它强在**不是先粗筛全表再暴力算，而是把过滤条件与 HNSW 图遍历协同**（filterable HNSW），带过滤也能保持高性能和召回。为提速可对 payload 字段**建 payload 索引**。这对 RAG 极关键——比如"只在某部门/某时间段/某标签的文档里做语义检索"。

**Q：建 collection 时 distance 怎么选？Cosine / Dot / Euclid 有什么区别？**
A：`distance` 是相似度度量，建集合时定死：**Cosine**（余弦，比方向不比长度，文本 embedding 最常用，也是默认首选）；**Dot**（点积/内积，向量已归一化时与 Cosine 等价，且计算更省，很多模型推荐配它）；**Euclid**（欧氏距离，比绝对空间距离，图像/坐标类场景）。铁律：**度量要与你的 embedding 模型匹配**（模型文档一般会写推荐 Cosine 还是 Dot），且**建集合时选定后检索沿用，不能中途换**——换了相似度结果就错乱。文本 RAG 一般 Cosine 或 Dot。

**Q：Qdrant 用什么索引？HNSW 原理和关键参数？**
A：Qdrant 默认用 **HNSW**（Hierarchical Navigable Small World，分层可导航小世界图）做 ANN 近似最近邻检索：把向量组织成**多层图**，上层稀疏用于快速跳转、下层稠密用于精确定位，查询时自上而下贪心遍历找近邻，**查询快、召回高**。关键参数：`m`（每个节点的连接数，越大召回越高但内存/构建越贵）、`ef_construct`（构建时候选集大小，影响索引质量）、检索时 `hnsw_ef`（搜索候选集，越大越准越慢）。代价是图索引常驻内存、构建有开销。Qdrant 还支持**向量量化**（Scalar/Product/Binary Quantization）压缩内存、提速。

**Q：向量库为什么要 ANN 而不是精确最近邻？和维度一致性有什么坑？**
A：精确最近邻要和库里每个向量算距离（暴力 KNN），在千万级 + 高维（几百上千维）下延迟不可接受。**ANN**（近似最近邻，如 HNSW/IVF）用少量精度换数量级的速度提升，实际召回可做到很高，是向量库能低延迟检索的基础。维度一致性是通用铁律：**collection 的 `size` 必须与 embedding 模型输出维度严格一致**（如 `text-embedding-3-small` 是 1536），插入/检索维度不符直接报错；**换 embedding 模型维度变了要重建 collection**——老向量不能和新模型的向量混用比较。

## ⚠️ 踩坑 / 生产建议

- ⚠️ **维度必须一致**：collection 的 `vectors.size` 要与 embedding 模型输出维度严格相等（如 1536），upsert/search 向量长度不符直接报错；**换模型维度变了必须重建 collection**（Qdrant 不允许改已建集合的维度）。
- ⚠️ **gRPC 端口 vs REST 端口别搞混**：REST/curl/Dashboard 走 **6333**，Java/Spring AI 客户端走 **6334 gRPC**（`spring.ai.vectorstore.qdrant.port` 要填 6334，填 6333 连不上或报错）。
- ⚠️ **distance 度量选定后不能中途换**：建集合时按 embedding 模型推荐选 Cosine/Dot/Euclid，检索沿用；用错度量相似度结果错乱。文本一般 Cosine 或 Dot。
- ✅ **给常过滤的 payload 字段建 payload 索引**：默认 payload 不建索引，高基数字段上的 filter 会变慢；对频繁过滤的字段（category、user_id、time）建 payload index 可显著提升过滤性能。
- ✅ **内存与量化**：HNSW 索引常驻内存，容量规划算 `维度 × 条数 × 4 字节 + 图开销`；超大规模开启 **Scalar/Binary Quantization** 压缩内存、提速，必要时配 on-disk 存储。
- ✅ **别裸奔**：生产给 Qdrant 开 **API Key** 鉴权（`service.api_key`）+ 网络隔离，别把 6333/6334 直接公网暴露；集群/高可用用 Qdrant 分布式模式或 Qdrant Cloud。

---

> 🔗 向量检索原理（相似度/ANN/HNSW）→ [`../../ai-learning/llm-app-learning/12-similarity-ann.md`](../../ai-learning/llm-app-learning/12-similarity-ann.md)；RAG 全流程 → [`../../ai-learning/llm-app-learning/14-rag-overview.md`](../../ai-learning/llm-app-learning/14-rag-overview.md)；选型总表 → [`../README.md`](../README.md)；面试速答 → [`../../interview/05-ai`](../../interview/05-ai)。
