# 06 · Weaviate（模块化向量库）

> Weaviate 是**开源、模块化**的向量数据库，最大特色是**能自带向量化模块（vectorizer）直接把文本转向量**、**混合检索（vector + BM25 关键词）**、以及**GraphQL 查询接口**。适合想少写 embedding 代码、要开箱即用语义 + 关键词混合搜的团队。重要度 ⭐。

## 🎯 一句话定位

**想让向量库"自己会 embedding"、又要向量 + 关键词混合检索、还喜欢 GraphQL → 选 Weaviate。** 它把 `text2vec-*`（OpenAI/Cohere/HuggingFace/本地 transformers/Ollama…）做成可插拔**模块**，配好后你**只丢文本、它自动转向量**（`nearText` 直接按文本语义查）；也支持**BYO 向量**（自己算好向量丢进来，用 `nearVector`）。原生 **hybrid** 把向量相似度和 BM25 关键词分数融合，召回更稳。代价是**模块要配、GraphQL 有学习成本、单机资源占用比 pgvector 重**。纯图省事、量不大 → pgvector/Qdrant 更轻。

## 📖 核心概念 / 架构

**Weaviate 的"模块化"是它区别于其它库的核心：** 向量化不是内置死的，而是一组可插拔模块（vectorizer / reranker / generative 等），在 `docker-compose` 里用 `ENABLE_MODULES` 开、在 Class 上指定用哪个。

| 概念 | 类比 | 说明 |
|---|---|---|
| **Collection / Class** | 表 | 一类对象的容器，带 **Schema**：`properties`（字段）+ `vectorizer`（该 Class 用哪个向量化模块，或 `none` 表示 BYO 自带向量） |
| **Property 属性** | 列 | 标量字段（text/int/boolean/…），可标记是否参与向量化、是否可做 BM25 关键词检索 |
| **Object 对象** | 行 | 一条数据：属性值 + 一个向量（自带模块时自动生成，BYO 时你显式传 `vector`） |
| **Vectorizer 向量化模块** | — | `text2vec-openai` / `text2vec-transformers` / `text2vec-ollama` / `none`(BYO)…；决定"文本→向量"谁来做 |
| **Metric 度量** | — | 距离度量 `cosine`(默认)/`dot`/`l2-squared`；建 Class 时定，**和检索一致** |
| **索引** | 索引 | 向量走 **HNSW**（ANN）；标量属性可建**倒排索引**支持过滤 + BM25 |

**三种查询方式（记住这三把刀）：**

| 查询 | 输入 | 干什么 |
|---|---|---|
| **`nearVector`** | 一个查询**向量** | 纯向量相似检索（BYO 场景：你自己算好查询向量） |
| **`nearText`** | 一段**文本** | 向量化模块把文本转向量再检索（**要配 vectorizer 模块才能用**） |
| **`hybrid`** | 一段**文本** | **混合检索**：向量语义分 + BM25 关键词分按 `alpha` 融合（alpha=1 纯向量，0 纯关键词） |

**接口：** REST（`/v1/...`，建 schema、导入对象、也能查）+ **GraphQL**（`/v1/graphql`，查询主力，字段化选择返回哪些属性 + `_additional{ distance score }`）+ gRPC（50051，新客户端批量导入/查询走它，更快）。

```
Class: Article  (vectorizer=none → BYO 向量; 或 text2vec-openai → 自动向量化)
 ├─ properties: title(text), content(text), category(text)
 ├─ vectorIndex: HNSW, distance=cosine
 └─ objects: {title, content, category} (+ vector)
      检索:
        nearVector(查询向量)  ─┐
        nearText(查询文本)   ─┼─→ HNSW Top-K  (+ where 标量过滤)
        hybrid(文本, alpha) ─┘   ↑ 向量分 ⊕ BM25 关键词分 融合
```

## 🐳 Docker 部署

**1) 一键启动**（本目录 [`docker-compose.yml`](docker-compose.yml)，端口 8080 REST/GraphQL + 50051 gRPC，默认 `vectorizer=none` 走 BYO 向量）：

```bash
cd 06-weaviate
docker compose up -d
docker compose ps
```

**2) 验证就绪**：

```bash
# 就绪探针（就绪返回 HTTP 200，body 空）
curl -f http://localhost:8080/v1/.well-known/ready && echo " READY"
# 活性 / 已启用模块 / 版本
curl http://localhost:8080/v1/.well-known/live
curl http://localhost:8080/v1/meta        # 看 modules、version
```

**3) 关键端口**：

| 端口 | 用途 |
|---|---|
| **8080** | ★ REST + **GraphQL**（`/v1/graphql`）——建 schema、导入、查询都走它 |
| **50051** | ★ **gRPC**——Java/Python 新客户端批量导入/查询走 gRPC，更快，务必一起映射 |

**4) 停止 / 清理**：

```bash
docker compose down       # 停容器（./volumes 数据保留）
docker compose down -v    # 连数据一起删
```

> 💡 **想用 `nearText`（自带向量化）** 就得启用向量化模块：把 `ENABLE_MODULES` 设成 `text2vec-openai`（云，需 API Key）或 `text2vec-transformers`（本地，需再起一个 transformers 推理容器，见 compose 末尾注释）。**默认 `none` 只能 BYO 向量 + `nearVector`**。
> 🖥 **可视化**：Weaviate 无官方桌面 GUI，日常用 REST/GraphQL；云端 [Weaviate Cloud](https://console.weaviate.cloud) 控制台自带 GraphQL 查询器，本地可用 Postman/Insomnia 打 `/v1/graphql`。

## 🔧 基础使用

下面用 **REST/curl** 跑通"建 Class → 导入对象（带向量）→ nearVector / hybrid 检索"，`vectorizer=none`（BYO 向量，配合默认 compose 即可，无需任何模块）。演示用 4 维向量；真实用 embedding 模型维度（如 1536）。

**1) 建 Class（Schema）**：

```bash
curl -X POST http://localhost:8080/v1/schema \
  -H "Content-Type: application/json" \
  -d '{
    "class": "Article",
    "description": "文章库（BYO 向量）",
    "vectorizer": "none",
    "vectorIndexConfig": { "distance": "cosine" },
    "properties": [
      { "name": "title",    "dataType": ["text"] },
      { "name": "content",  "dataType": ["text"] },
      { "name": "category", "dataType": ["text"] }
    ]
  }'
```

**2) 导入对象（`vector` 自带，真实场景来自 embedding 模型）**：

```bash
curl -X POST http://localhost:8080/v1/objects \
  -H "Content-Type: application/json" \
  -d '{
    "class": "Article",
    "properties": { "title": "Java 教程", "content": "Java 面向对象编程", "category": "tech" },
    "vector": [0.1, 0.2, 0.3, 0.4]
  }'

curl -X POST http://localhost:8080/v1/objects \
  -H "Content-Type: application/json" \
  -d '{
    "class": "Article",
    "properties": { "title": "Python 教程", "content": "Python 数据分析", "category": "tech" },
    "vector": [0.2, 0.1, 0.4, 0.3]
  }'
```

> 批量导入用 `POST /v1/batch/objects`（一次多条），生产必用；新客户端走 gRPC(50051) 批量更快。

**3) `nearVector` 向量检索（GraphQL）** —— 给查询向量取 Top-2，返回属性 + 距离：

```bash
curl -X POST http://localhost:8080/v1/graphql \
  -H "Content-Type: application/json" \
  -d '{ "query": "{
    Get {
      Article(
        limit: 2
        nearVector: { vector: [0.1, 0.2, 0.3, 0.35] }
      ) {
        title
        category
        _additional { distance }
      }
    }
  }" }'
```

**带标量过滤**（只在 `category==tech` 里语义检索）——加 `where`：

```graphql
Get {
  Article(
    nearVector: { vector: [0.1,0.2,0.3,0.35] }
    where: { path:["category"], operator: Equal, valueText:"tech" }
    limit: 2
  ) { title _additional { distance } }
}
```

**4) `hybrid` 混合检索（向量 + BM25 关键词）** —— Weaviate 招牌能力，`alpha` 控权重（0.5 各半）；BYO 场景把查询向量也一起给：

```bash
curl -X POST http://localhost:8080/v1/graphql \
  -H "Content-Type: application/json" \
  -d '{ "query": "{
    Get {
      Article(
        hybrid: {
          query: \"Java\"
          alpha: 0.5
          vector: [0.1, 0.2, 0.3, 0.35]
        }
        limit: 2
      ) {
        title
        _additional { score }
      }
    }
  }" }'
```

> 若 Class 配了向量化模块（`text2vec-*`），可省掉 `vector`，直接 `nearText: { concepts:["Java 教程"] }` 或 `hybrid: { query:"Java" }`——Weaviate 自动把文本转向量，这就是"自带 vectorizer 省去自己 embedding"的价值。

## 🌱 Java / Spring AI 集成

做 RAG 时不用手拼 GraphQL，Spring AI 提供 `WeaviateVectorStore`，把"embedding + 存 + 检索"封装成统一 `VectorStore` 接口。

```xml
<!-- Spring AI 1.1.x：Weaviate 向量库 starter（版本由 spring-ai-bom 托管，pom 里不写 version） -->
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-vector-store-weaviate</artifactId>
</dependency>
```

```yaml
# application.yml（属性名以你的 Spring AI 版本官方文档为准）
spring:
  ai:
    vectorstore:
      weaviate:
        scheme: http
        host: localhost:8080          # REST/GraphQL 地址（注意含端口）
        api-key: ""                   # 匿名访问可留空；生产填 API Key
        object-class: SpringAiWeaviate # 对应 Weaviate 的 Class 名
        consistency-level: ONE        # ONE / QUORUM / ALL
        # filter-field 等元数据字段映射按需配置
```

```java
// 注入即用：Spring AI 侧用配置好的 EmbeddingModel 把文本转向量再存/查
// （即由 Spring AI 做 embedding，Weaviate 侧 Class 用 BYO 向量；也可反过来让 Weaviate 模块做向量化）
@Autowired
VectorStore vectorStore;

// 入库：自动 embedding → 存进 Weaviate
vectorStore.add(List.of(
    new Document("Weaviate 是模块化向量数据库", Map.of("source", "doc1")),
    new Document("Weaviate 支持向量 + BM25 混合检索", Map.of("source", "doc2"))
));

// 语义检索 Top-3（可带元数据过滤表达式）
List<Document> hits = vectorStore.similaritySearch(
    SearchRequest.builder().query("混合检索是什么").topK(3).build());
```

> 和 Milvus 那节一样：从内存版 `SimpleVectorStore` 换成 `WeaviateVectorStore`，**业务代码几乎不变**（面向 `VectorStore` 接口编程），底层换库即可持久化 + 可扩展。若走 Weaviate 官方原生玩法（`nearText`/`hybrid`），则用官方 [`weaviate-client` Java SDK](https://github.com/weaviate/java-client) 更能发挥其自带向量化与混合检索特色。框架 RAG 代码见 [`../../ai-learning/spring-ai-learning`](../../ai-learning/spring-ai-learning)。

## 🎯 适用场景 / 选型

**选 Weaviate**：
- 不想自己维护 embedding 流程——**让向量库自带 `text2vec-*` 模块直接把文本转向量**（`nearText`）。
- 要**向量 + 关键词混合检索（hybrid/BM25）**开箱即用，纯向量召回不稳时用它兜底。
- 团队喜欢 **GraphQL**、要模块化拼装（vectorizer + reranker + generative 一条龙做 RAG）。

**别选 Weaviate**：
- 只要简单持久化、量不大、已有 PostgreSQL → **pgvector**（一条扩展搞定，运维最省）。
- 只要纯高性能向量检索、轻量单二进制 → **Qdrant**（也有混合检索但更聚焦向量）。
- 十亿级、要多种索引/存算分离 → **Milvus**。

| 维度 | Weaviate | Milvus | Qdrant | pgvector |
|---|---|---|---|---|
| 自带向量化模块 | ✅ 招牌 | ❌(自己 embedding) | ❌ | ❌ |
| 混合检索(BM25) | ✅ 原生 | 部分/需配 | ✅ | 需配 tsvector |
| 查询接口 | GraphQL+REST+gRPC | gRPC SDK | REST+gRPC | SQL |
| 运维复杂度 | 中（模块要配） | 高（多组件） | 低 | 最低 |

## ❓ 高频面试题

**Q：Weaviate 的"模块化 / 自带向量化模块"是什么意思？和其它向量库比强在哪？**
A：Weaviate 把"文本→向量"的 **vectorizer 做成可插拔模块**（`text2vec-openai`/`text2vec-transformers`/`text2vec-ollama`/`text2vec-cohere`…），在部署时用 `ENABLE_MODULES` 启用、在 Class 的 `vectorizer` 字段指定用哪个。启用后**你只往里丢文本，Weaviate 自动调用模块生成向量并存储**，查询也能直接用 `nearText` 传一段文本按语义搜——**省去自己搭 embedding 流程**。而 Milvus/Qdrant/pgvector 都要你**自己在应用侧算好向量再存**（BYO）。Weaviate 也支持 BYO（`vectorizer: none` + `nearVector`），所以是"两头都行、自带更省事"。除了 vectorizer，reranker、generative（直接生成答案，模块化 RAG）也是模块，这就是"模块化"的含义。

**Q：Weaviate 的 hybrid 混合检索是怎么回事？为什么需要它？**
A：**hybrid = 向量语义检索 + BM25 关键词检索的融合**。纯向量检索擅长"语义相近"但可能漏掉**精确关键词/专有名词/型号**（语义相近但字面不同、或字面相同但被向量拉远）；纯 BM25 擅长精确词但不懂同义/语义。Weaviate 的 `hybrid` 同时算两路分数，用 `alpha` 加权融合（`alpha=1` 纯向量、`alpha=0` 纯关键词、`0.5` 各半），默认用 RRF/相对分数融合排序。RAG 里对含专有名词的查询召回更稳，是 Weaviate 的核心卖点之一。前提是相关 `text` 属性建了倒排/BM25 索引。

**Q：Weaviate 为什么用 GraphQL 做查询？和 REST 什么关系？**
A：Weaviate 同时提供 **REST**（`/v1/*`，建 schema、CRUD 对象、也能简单查）、**GraphQL**（`/v1/graphql`，**查询主力**）和 **gRPC**（50051，批量导入/查询走它更快）。GraphQL 的好处是**字段化按需选择返回哪些属性**、把 `nearVector`/`nearText`/`hybrid`/`where` 过滤/`_additional{ distance score }` 这些能力用一套结构化语法表达，一次查询精确拿到所需字段、少传数据。代价是**有学习成本**（要熟悉 GraphQL 语法与 Weaviate 的 schema）。

**Q：Weaviate vs Milvus / Qdrant，怎么选？**
A：**Weaviate** 强在"自带向量化 + 原生混合检索 + GraphQL + 模块化 RAG（连 reranker/generative）"，适合想少写 embedding、要语义+关键词混合搜的团队；单机资源占用比 pgvector 重，模块要配。**Milvus** 强在**海量（十亿级）、索引最全（HNSW/IVF/DiskANN/GPU）、存算分离**，但组件多运维重、不自带向量化。**Qdrant** 强在**轻量单二进制、Rust 高性能、也有混合检索**，聚焦向量本身、部署最简单。一句话：**要"库自己会 embedding + 混合检索"选 Weaviate；要极致规模选 Milvus；要轻量高性能选 Qdrant；要省事复用 PG 选 pgvector。**

**Q：向量检索的 ANN / HNSW 原理是什么？Weaviate 用哪种？**
A：向量检索本质是**在高维空间找与查询向量最相似的 Top-K**，精确暴力扫描是 O(N) 太慢，故用 **ANN（近似最近邻）** 牺牲一点召回换大幅提速。**HNSW**（Hierarchical Navigable Small World）是主流图索引：构建**多层图**，上层稀疏做"高速公路"快速定位大致区域，下层稠密精搜，查询时从顶层贪心跳到底层，复杂度约 O(log N)。关键参数：`ef`（查询时候选集大小，越大越准越慢）、`efConstruction`/`M`（构建质量与连接数）。**Weaviate 向量索引默认就是 HNSW**，距离度量支持 `cosine`(默认)/`dot`/`l2-squared`，**建索引和检索的度量必须一致**。

## ⚠️ 踩坑 / 生产建议

- ⚠️ **想用 `nearText` 必须先启用向量化模块**：默认 compose `vectorizer=none / ENABLE_MODULES 空` 只能 BYO 向量（`nearVector`）。不配模块直接 `nearText` 会报错。要么在 `application`/Class 侧配 `text2vec-*`，要么老老实实自己 embedding。
- ⚠️ **向量维度必须与 embedding 模型输出一致**（如 1536），且**同一 Class 内所有对象维度必须相同**；换 embedding 模型要**重建 Class**（Weaviate 通用铁律，和 Milvus/pgvector 一样）。
- ⚠️ **距离度量 `distance`（cosine/dot/l2-squared）建 Class 时定死、和检索一致**；混用会导致相似度结果错乱。
- ⚠️ **gRPC 端口 50051 要一起映射**：新版 Java/Python 客户端批量导入/查询默认走 gRPC，只开 8080 会连接失败或退化。
- ⚠️ **hybrid 的 `alpha` 要调**：全 0/1 就退化成单一检索；含专有名词/型号的查询调低 alpha 提高关键词权重，纯语义问答调高。相关 `text` 属性要保证参与倒排/BM25 索引。
- ✅ **资源占用**：HNSW 索引常驻内存 + 若启用本地 `text2vec-transformers` 还要额外推理容器（吃内存/CPU，最好上 GPU）；容量规划别只算原始数据。
- ✅ **别裸奔**：学习用 `AUTHENTICATION_ANONYMOUS_ACCESS_ENABLED=true`，**生产务必关掉匿名、改用 API Key / OIDC 鉴权**并做网络隔离，别公网直接暴露 8080/50051。

---

> 🔗 向量检索原理（相似度/ANN/HNSW）→ [`../../ai-learning/llm-app-learning/12-similarity-ann.md`](../../ai-learning/llm-app-learning/12-similarity-ann.md)；RAG 全流程 → [`../../ai-learning/llm-app-learning/14-rag-overview.md`](../../ai-learning/llm-app-learning/14-rag-overview.md)；选型总表 → [`../README.md`](../README.md)。
