# 05 · Chroma（轻量原型向量库）

> Chroma 是**极轻量、开箱即用**的开源向量库，Python 友好，**原型 / 本地开发 / 学习首选**。一行 `pip install chromadb` 就能跑，上手成本全场最低；代价是不适合超大规模生产。重要度 ⭐⭐。

## 🎯 一句话定位

**想最快跑通一个向量检索 / RAG demo → 选 Chroma。** 它主打"极简、零运维、Python 原生"：可以**内嵌进程里直接跑**（in-memory / 本地持久化，连 Docker 都不用），也能起 **client-server 模式**给多进程共享。API 就 `create_collection / add / query` 几个动作，几分钟上手。

和别的库比：比 Milvus 省掉一整套 etcd+MinIO 运维；比 pgvector 不用你先有 PostgreSQL；比 Qdrant/Weaviate 更"玩具化"更快。反过来——**它不是为十亿级、高并发、复杂索引调优设计的**，量一大或要上生产就该换 Milvus / pgvector / Qdrant。**学习和原型阶段用 Chroma 把概念跑通，生产再迁移**是很常见的路径。

## 📖 核心概念 / 架构

Chroma 的模型比传统向量库更"扁平"，一个 `Collection` 里直接塞四类并行数组：

| 概念 | 说明 |
|---|---|
| **Collection 集合** | 一批同类数据的容器（类比一张表 / 一个 index），检索的基本单位 |
| **documents 文档** | 原始文本（可选）。Chroma 可**自动帮你算 embedding**，也可你自己传 |
| **embeddings 向量** | 每条数据的向量。你自己传 → 用你的模型；不传 documents 的 embedding → Chroma 用内置 embedding function 现算 |
| **metadatas 元数据** | 每条一个 dict（如 `{"source":"doc1","year":2024}`），用于 `where` 过滤 |
| **ids 主键** | 每条的唯一 id（字符串），upsert/删除靠它 |

> 关键点：`documents`、`embeddings`、`metadatas`、`ids` 是**按下标一一对应的并行列表**——`ids[0]` 对应 `documents[0]` / `embeddings[0]` / `metadatas[0]`。

**query（检索）= 相似检索 + 元数据过滤：**

```
Collection
 ├─ 数据: ids[] + documents[] + embeddings[] + metadatas[]
 └─ query(query_embeddings=[...], n_results=K, where={"year":2024})
        └─ 先按 where 过滤元数据 → 再在候选里做向量 Top-K 相似检索
```

- **相似检索**：给查询向量（或查询文本，Chroma 自动向量化），返回最相似的 `n_results` 条。
- **where 元数据过滤**：`where={"source":"doc1"}`、`where={"year":{"$gte":2020}}`，支持 `$eq/$ne/$gt/$gte/$lt/$lte/$in` 等；还有 `where_document={"$contains":"关键词"}` 做全文包含过滤。
- **度量**：默认 `l2`，建集合时可用 `metadata={"hnsw:space":"cosine"}` 改成 `cosine` / `ip`（底层是 HNSW 索引）。

**两种运行模式（Chroma 最大特色）：**

| 模式 | 怎么起 | 适合 |
|---|---|---|
| **内嵌 in-memory** | `chromadb.Client()` | 跑脚本 / 单测，**进程退出数据即失** |
| **内嵌 持久化** | `chromadb.PersistentClient(path="./db")` | 本地开发，数据落磁盘目录，重启还在 |
| **client-server** | 服务端 `chroma run` / Docker，客户端 `chromadb.HttpClient(host,port)` | 多进程 / 多语言（Java 等）共享同一份数据 |

> 本教程走 **client-server（Docker）** 路线——因为要给 Java / Spring AI 连。

## 🐳 Docker 部署

**1) 一键启动**（本目录已备好 [`docker-compose.yml`](docker-compose.yml)，`chromadb/chroma:latest`，端口 8000）：

```bash
cd 05-chroma
docker compose up -d           # 后台启动 chroma 单容器（就一个，没有额外依赖）
docker compose ps              # 状态 running 即可
```

**2) 验证就绪**：

```bash
# 心跳检查（返回 {"nanosecond heartbeat": ...} 即就绪）
curl http://localhost:8000/api/v1/heartbeat
```

**3) 关键端口**：

| 端口 | 用途 |
|---|---|
| **8000** | ★ Chroma HTTP/REST 服务——Python `HttpClient`、Java、Spring AI、curl 都连这个 |

**4) 停止 / 清理**：

```bash
docker compose down            # 停容器（./chroma-data 数据卷保留）
docker compose down -v         # 停容器（数据目录仍在磁盘，需手动 rm -rf ./chroma-data 才彻底清）
```

> 💡 **免 Docker 更省**：只想本地跑通概念，连容器都不用——`pip install chromadb` 后 `chromadb.PersistentClient(path="./db")` 直接嵌入式跑。这正是 Chroma "原型首选"的底气。要给别的语言 / 多进程共享，才用上面的服务版。

## 🔧 基础使用

Chroma 主要面向 **Python**（Java 是次要生态），所以基础流程给 Python 客户端，跑一遍完整链路：

```bash
pip install chromadb
```

```python
import chromadb

# 1) 连服务端（对应 Docker 的 8000）；本地嵌入式则用 PersistentClient(path="./db")
client = chromadb.HttpClient(host="localhost", port=8000)

# 2) 建集合（用 cosine 度量；不指定默认 l2）
coll = client.create_collection(
    name="demo_docs",
    metadata={"hnsw:space": "cosine"},
)

# 3) 插入：documents/embeddings/metadatas/ids 四个并行列表，按下标对应
#    真实场景 embeddings 来自你的 embedding 模型（维度要和查询一致）
coll.add(
    ids=["1", "2", "3"],
    documents=["Java 教程", "Python 教程", "向量数据库入门"],
    embeddings=[[0.1, 0.2, 0.3, 0.4],
                [0.2, 0.1, 0.4, 0.3],
                [0.9, 0.8, 0.1, 0.2]],
    metadatas=[{"lang": "java",   "year": 2024},
               {"lang": "python", "year": 2023},
               {"lang": "python", "year": 2024}],
)

# 4) 相似检索 Top-2 + where 元数据过滤（只在 year==2024 的里面找）
res = coll.query(
    query_embeddings=[[0.1, 0.2, 0.3, 0.35]],
    n_results=2,
    where={"year": 2024},                     # 元数据过滤
    # where_document={"$contains": "教程"},    # 也可按文档内容包含过滤
)
print(res["ids"], res["documents"], res["distances"])
```

> 关键点：**建集合定度量 → add 四个并行列表 → query 给向量取 Top-K，可叠 `where` 过滤**。如果 `add` 时只传 `documents` 不传 `embeddings`，Chroma 会用内置 embedding function 自动算向量——demo 极省事，但生产建议用你自己的模型统一维度。

**REST API**（不用 Python 时，如 curl / Java 直连）：Chroma 所有能力都有对应 HTTP 接口，例如：

```bash
# 心跳
curl http://localhost:8000/api/v1/heartbeat
# 列集合
curl http://localhost:8000/api/v1/collections
```

> ⚠️ REST 路径随大版本会变（`/api/v1/...` → `/api/v2/...`），以你所用镜像版本的官方文档为准；实际项目建议用官方 SDK 而非手拼 URL。

## 🌱 Java / Spring AI 集成

虽然 Chroma 主战场是 Python，但 Spring AI 提供了 `ChromaVectorStore`，Java 侧也能把它当 RAG 向量库直接用：

```xml
<!-- Spring AI 1.1.x：Chroma 向量库 starter（版本由 Spring AI BOM 托管，无需写 version） -->
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-vector-store-chroma</artifactId>
</dependency>
```

```yaml
# application.yml（属性名以你的 Spring AI 版本官方文档为准）
spring:
  ai:
    vectorstore:
      chroma:
        client:
          base-url: http://localhost:8000   # ★ 指向 Docker 起的 Chroma 服务
        collection-name: SpringAiCollection  # 集合名
        initialize-schema: true              # 首次自动建集合
```

```java
// 注入即用：add 会自动调 EmbeddingModel 把文档转向量再存；similaritySearch 自动向量化查询
@Autowired VectorStore vectorStore;

// 入库
vectorStore.add(List.of(
    new Document("Chroma 是轻量原型向量库", Map.of("source", "doc1")),
    new Document("Spring AI 让 Java 调大模型很简单", Map.of("source", "doc2"))
));

// 语义检索 Top-3（可带元数据过滤）
List<Document> hits = vectorStore.similaritySearch(
    SearchRequest.builder().query("向量库是什么").topK(3).build());
```

> 和 Milvus/pgvector 教程里一样：业务代码用的都是 Spring AI 统一的 `VectorStore` 接口，**换底层向量库只改依赖和 yml，`add`/`similaritySearch` 调用几乎不变**——这就是"面向接口编程"的红利，原型期用 Chroma 跑通，生产再换 Milvus 也不用改业务逻辑。框架 RAG 代码见 [`../../ai-learning/spring-ai-learning`](../../ai-learning/spring-ai-learning)。

## 🎯 适用场景 / 选型

**选 Chroma**：学习向量检索 / 写 demo / 本地开发 / 小项目（几千~几十万条量级）、团队以 Python 为主、想**零运维最快跑通 RAG**。它是"上手成本最低"的那个。

**别选 Chroma**：数据量大（百万级以上）、高并发、要复杂索引调优 / 分布式扩展 / 强一致的生产系统——换 **Milvus**（海量、专业）、**pgvector**（已有 PostgreSQL、量不大、要事务）、**Qdrant**（高性能过滤检索、Rust 生态）。

| 场景 | 推荐 | 理由 |
|---|---|---|
| 学习 / 原型 / 小项目 | **Chroma** | 最省事、零运维、Python 原生 |
| 海量向量 / 生产规模 | Milvus | 十亿级、索引全、云原生 |
| 已有 PostgreSQL / 要事务 | pgvector | 复用一套库，SQL + 向量一起 |
| 高性能元数据过滤检索 | Qdrant | 过滤检索强、单机高性能 |

> 选型原则：**原型阶段别过度设计**，Chroma 把概念和链路跑通；等真有规模 / 上生产压力时再迁移到专业库。迁移成本因为 Spring AI 接口统一而很低。

## ❓ 高频面试题

**Q：Chroma 的定位是什么？和 Milvus / pgvector 比该怎么选？**
A：Chroma 是**极轻量、开箱即用、Python 友好的原型级向量库**，定位就是"**学习 / 本地开发 / demo 最快上手**"。它一行 `pip install chromadb` 就能内嵌运行，无需任何外部依赖和运维。选型上：**原型 / 小规模 → Chroma**（省事）；**海量 / 生产 → Milvus**（十亿级、云原生、索引全）；**已有 PostgreSQL、量不大、要事务一致性 → pgvector**（复用一套系统）；**要高性能元数据过滤检索 → Qdrant**。一句话：Chroma 赢在"启动成本"，输在"规模上限"。

**Q：为什么 Chroma 适合原型但不适合大规模生产？**
A：**适合原型**是因为零运维、API 极简（就 `create_collection/add/query`）、可嵌入进程、Python 原生，几分钟出 demo。**不适合大规模生产**是因为：① 它单机架构为主，没有 Milvus 那种存算分离、多节点水平扩展的云原生设计，**数据量和并发有上限**；② 索引 / 度量调优能力有限（主要就 HNSW），不像 Milvus 有 IVF/PQ/DiskANN/GPU 一整套；③ 高可用、分片、强一致、权限等生产特性弱；④ 版本迭代快、API 不够稳定。所以业界常见做法是**原型用 Chroma、生产迁 Milvus/pgvector**。

**Q：Chroma 的 in-memory 模式和 client-server 模式有什么区别？分别什么时候用？**
A：**in-memory / 嵌入式**（`chromadb.Client()` 内存版，或 `PersistentClient(path)` 本地持久化版）——Chroma 跑在**你的应用进程内**，无独立服务：`Client()` 数据在内存里、进程退出即失，适合跑脚本 / 单测；`PersistentClient` 落磁盘目录、重启还在，适合本地单进程开发。**client-server**（Docker / `chroma run` 起服务端，客户端用 `HttpClient(host,port)` 连）——Chroma 是**独立服务**，支持**多进程 / 多语言（如 Java）共享同一份数据**，是要对接后端服务或团队协作时用的模式。简单说：**自己一个 Python 脚本玩 → 嵌入式；要多方共享 / 接 Java 后端 → client-server。**

**Q：向量检索里的相似度和 ANN、HNSW 是什么关系？（通用）**
A：**相似度**是度量两个向量有多像的算法——`cosine`（余弦，看方向）、`ip`（点积）、`l2`（欧氏距离）。精确找 Top-K 要和全库比对，量一大就慢，于是用 **ANN（近似最近邻）**：牺牲一点召回换大幅提速。**HNSW（分层可导航小世界图）** 是最主流的 ANN 索引之一，构建一个多层图、查询时从上层粗定位逐层下沉，查询快、召回高，代价是内存占用大、构建较慢——Chroma 底层用的就是 HNSW。**铁律：建索引和检索用的度量必须一致**（都 cosine，别一个 cosine 一个 l2），否则结果错乱。

**Q：Chroma 里 documents、embeddings、metadatas、ids 是什么关系？query 怎么做过滤？**
A：它们是**按下标一一对应的四个并行列表**——`ids[i]` 唯一标识第 i 条，`documents[i]` 是原文，`embeddings[i]` 是它的向量（不传则 Chroma 用内置 embedding function 自动算），`metadatas[i]` 是它的元数据 dict。**query** 同时支持两种过滤：`where={"year":{"$gte":2020}}` 按**元数据**过滤（支持 `$eq/$gt/$in` 等），`where_document={"$contains":"关键词"}` 按**文档内容**包含过滤；执行时先按过滤条件缩小候选，再在候选里对 `query_embeddings` 做向量 Top-K。这让"只在某来源 / 某时间段的文档里语义检索"成为可能，对 RAG 很关键。

## ⚠️ 踩坑 / 生产建议

- ⚠️ **不适合超大规模 / 高并发**：Chroma 单机架构为主，量到百万级以上或高 QPS 就会吃力——**它是原型工具，别硬扛生产大流量**。有规模压力尽早迁 Milvus / pgvector / Qdrant（Spring AI 接口统一，迁移成本低）。
- ⚠️ **生产要选更专业的库**：高可用、分片、强一致、权限认证、复杂索引调优这些生产刚需，Chroma 支持弱。生产系统别把它当主力向量库。
- ⚠️ **版本 / API 变化较快**：Chroma 迭代快，REST 路径（`/api/v1` → `/api/v2`）、客户端 API、embedding function 默认行为都可能随版本改——**固定镜像版本**、用官方 SDK 而非手拼 URL、升级前看 changelog，别盲目 `latest`。
- ⚠️ **embedding 维度 / 度量一致性（通用铁律）**：同一集合里所有向量维度必须一致，且要与查询向量、embedding 模型输出维度严格相同；**换 embedding 模型要重建集合**。度量（cosine/l2/ip）建集合时定好，检索时保持一致。
- ⚠️ **数据持久化别忘挂卷**：`chromadb.Client()` 内存版进程退出数据即失；Docker 部署一定要挂 `./chroma-data` 数据卷（本目录 compose 已配 `IS_PERSISTENT=TRUE` + volume），否则容器删掉数据全没。
- ✅ **别裸奔公网**：8000 端口默认无强认证，生产 / 联调环境别直接暴露公网，加网络隔离或反向代理鉴权。

---

> 🔗 向量检索原理（相似度/ANN/HNSW）→ [`../../ai-learning/llm-app-learning/12-similarity-ann.md`](../../ai-learning/llm-app-learning/12-similarity-ann.md)；RAG 全流程 → [`../../ai-learning/llm-app-learning/14-rag-overview.md`](../../ai-learning/llm-app-learning/14-rag-overview.md)；选型总表 → [`../README.md`](../README.md)。
