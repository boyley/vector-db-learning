# 07 · Elasticsearch（搜索 + 向量混合检索）

> Elasticsearch 8.x 在成熟的全文搜索之上原生长出了向量能力（`dense_vector` + kNN）。**已经在用 ES 做搜索/日志 → 直接复用它做向量，不必新引入一套向量库**；它最强的地方是**混合检索（BM25 全文 + 向量语义融合）**，适合"既要关键词精确、又要语义召回"的场景。重要度 ⭐⭐。

## 🎯 一句话定位

**已经有 ES（搜索、ELK 日志、电商搜索）→ 优先用 ES 自带的向量能力，少维护一套系统。** ES 8.x 原生支持 `dense_vector` 字段 + `knn` 检索（底层 HNSW），最大杀手锏是**混合检索最强**——同一个查询里让 **BM25（字面/关键词精确匹配）** 和 **向量（语义相似）** 各自召回一批，再用 **RRF** 融合排序，两种召回互补，比纯向量或纯关键词都更全。

代价：ES 是**搜索引擎不是专业向量库**，超大规模纯向量场景（十亿级、要 DiskANN/GPU/量化压缩）不如 Milvus 专业，且 ES 集群本身**吃内存、运维有门槛**。所以定位很清晰：**要"搜索 + 语义"混合、或已有 ES → 选它；纯向量、海量、极致性能 → 选 Milvus。**

## 📖 核心概念 / 架构

ES 把向量当成 mapping 里的一种**字段类型**，向量检索复用了它整套 index/shard/query 体系，不需要独立系统。

| ES 概念 | 类比 | 说明 |
|---|---|---|
| **Index 索引** | 表 | 一批同结构文档的容器（注意：ES 的 "index" 是"表/库"的意思，别和"向量索引 HNSW"混淆） |
| **Document 文档** | 行 | 一条 JSON 记录（含文本字段 + 向量字段 + 元数据） |
| **Mapping 映射** | schema | 定义每个字段类型，**向量字段用 `dense_vector`** |
| **`dense_vector` 字段** | 向量列 | 存稠密向量，建时定 `dims`（维度）、`index:true`（建 HNSW）、`similarity`（度量） |
| **`text` 字段 + BM25** | 全文列 | 分词倒排索引，默认打分算法 **BM25**（关键词/字面相关性） |
| **kNN 检索** | 向量 Top-K | `knn` 查询：给查询向量找最近邻 Top-K（ANN，底层 HNSW） |
| **Hybrid + RRF** | 混合融合 | 同一请求里 `knn`(语义) + `query`(BM25 字面)，用 **RRF** 融合两路排名 |

**`dense_vector` 三个关键属性（建 mapping 时定）：**

| 属性 | 取值 | 说明 |
|---|---|---|
| **`dims`** | 如 `1536` | ★ 向量维度，**必须与 embedding 模型输出一致**；ES 8.x 上限 **4096** 维 |
| **`index`** | `true` | 建 **HNSW** 索引才能用 kNN（`false` 则只能存不能高效检索） |
| **`similarity`** | `cosine` / `dot_product` / `l2_norm` | 度量算法：**cosine 最常用**（文本 embedding）；`dot_product` 要求向量已归一化、更快；`l2_norm` 欧氏距离 |

```
Index(索引/表)  mapping:
 ├─ title/content : text      → 倒排索引 + BM25 打分（关键词/字面匹配）
 ├─ embedding     : dense_vector(dims=1536, index=true, similarity=cosine) → HNSW（语义匹配）
 └─ category/time : keyword/date  → 元数据过滤(filter)

 检索三种玩法：
   ① 纯全文  : query(match) → BM25 打分 Top-K        （只看字面）
   ② 纯向量  : knn{query_vector} → HNSW 找 Top-K      （只看语义）
   ③ 混合★  : knn + query 各召回一批 → RRF 融合排名   （字面+语义互补，最强）
```

> **RRF（Reciprocal Rank Fusion，倒数排名融合）**：把每一路召回结果按名次算 `1/(k+rank)` 再相加排序（k 默认 60）。它只看**名次不看分数**，天然解决"BM25 分数和向量相似度分数量纲不同、没法直接相加"的难题，是 ES 混合检索的核心。

## 🐳 Docker 部署

**1) 一键启动**（本目录已备好 [`docker-compose.yml`](docker-compose.yml)，单节点 ES 8.15.x + 可选 Kibana，**关闭 security 便于学习**）：

```bash
cd 07-elasticsearch
docker compose up -d           # 后台启动 ES（+ Kibana）
docker compose ps              # 等 es-vector 状态变 healthy（约 20~60 秒）
```

**2) 验证就绪**（关了 security，直接 http 无需账号密码）：

```bash
# 返回一段 JSON，含 "version": { "number": "8.15.x" } 即成功
curl http://localhost:9200

# 看集群健康（status 为 green/yellow 即就绪；单节点副本没分配是 yellow，正常）
curl http://localhost:9200/_cluster/health?pretty
```

**3) 关键端口**：

| 端口 | 用途 |
|---|---|
| **9200** | ★ ES REST/HTTP API——curl、Java client、Spring AI 都连这个 |
| 9300 | 集群节点间通信（单节点用不到） |
| 5601 | **Kibana** 可视化（浏览器开 http://localhost:5601，用左侧 **Dev Tools** 直接敲 kNN 请求最顺手） |

**4) 停止 / 清理**：

```bash
docker compose down            # 停容器（数据卷 ./volumes 保留）
docker compose down -v         # 连数据一起删
```

> ⚠️ **生产别关 security**：`xpack.security.enabled=false` 只为学习省事（免 TLS/账号）。生产必须开安全、配 TLS、加认证，且 9200 别裸奔公网。

## 🔧 基础使用

下面用 **REST**（Kibana Dev Tools 直接粘，或 `curl`）跑一遍完整流程。演示用 3 维向量，真实场景维度来自 embedding 模型（如 1536）。

**1) 创建 index（mapping 含 `dense_vector` + `text`）：**

```bash
curl -X PUT "localhost:9200/docs" -H 'Content-Type: application/json' -d '{
  "mappings": {
    "properties": {
      "content":   { "type": "text" },
      "category":  { "type": "keyword" },
      "embedding": {
        "type": "dense_vector",
        "dims": 3,
        "index": true,
        "similarity": "cosine"
      }
    }
  }
}'
```

**2) 索引文档（带向量；真实向量来自 embedding 模型）：**

```bash
curl -X POST "localhost:9200/docs/_bulk" -H 'Content-Type: application/json' -d '
{"index":{"_id":"1"}}
{"content":"Java 编程教程","category":"tech","embedding":[0.10,0.20,0.30]}
{"index":{"_id":"2"}}
{"content":"Python 数据分析","category":"tech","embedding":[0.20,0.10,0.40]}
{"index":{"_id":"3"}}
{"content":"红烧肉家常做法","category":"food","embedding":[0.90,0.80,0.10]}
'
# _bulk 每行末尾必须有换行；新写入默认 1 秒后可搜（refresh），测试查不到就等一下
```

**3) 纯 kNN 向量检索（给查询向量找 Top-K 语义最近）：**

```bash
curl -X POST "localhost:9200/docs/_search" -H 'Content-Type: application/json' -d '{
  "knn": {
    "field": "embedding",
    "query_vector": [0.12, 0.18, 0.32],
    "k": 2,
    "num_candidates": 50
  },
  "_source": ["content", "category"]
}'
```

> `k` = 最终返回条数；`num_candidates` = 每个分片 HNSW 探索的候选数（越大越准越慢，是 ES kNN 的核心调参，类似 `ef`）。kNN 也能带 `filter` 先按元数据过滤（如 `category=tech`）再找近邻。

**4) 混合检索（kNN 语义 + query BM25 字面 → RRF 融合，ES 的招牌）：**

```bash
# ES 8.15：knn 和 query 各召回一批，用 rank.rrf 融合排名
curl -X POST "localhost:9200/docs/_search" -H 'Content-Type: application/json' -d '{
  "query": {
    "match": { "content": "Java 教程" }
  },
  "knn": {
    "field": "embedding",
    "query_vector": [0.12, 0.18, 0.32],
    "k": 5,
    "num_candidates": 50
  },
  "rank": {
    "rrf": { "rank_window_size": 50, "rank_constant": 60 }
  },
  "_source": ["content"]
}'
```

> 这一个请求里：`match`（BM25）负责"字面命中 Java、教程"，`knn` 负责"语义相近的文档"，`rank.rrf` 把两路结果按名次融合成一个最终排序——**关键词漏掉的语义相关文档、语义漏掉的精确关键词，互相补齐**。这就是 ES 相比纯向量库最能打的点。
>
> 版本提示：RRF 的 API 在 ES 8.x 各小版本有演进（早期 8.8 引入、后续调整为 `retriever` 语法）。**8.15+ 推荐用 `retriever`**（`standard` + `knn` 包在 `rrf` retriever 里），上面的 `rank.rrf` 是兼容写法；具体以你所用版本官方文档为准。

## 🌱 Java / Spring AI 集成

做 RAG 时不用手写上面的 REST，Spring AI 提供 `ElasticsearchVectorStore`，把"embedding + 存 + 检索"封装好，业务代码只跟 `VectorStore` 接口打交道。

```xml
<!-- Spring AI 1.1.x：Elasticsearch 向量库 starter（版本由 spring-ai-bom 托管，不写 version） -->
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-vector-store-elasticsearch</artifactId>
</dependency>
```

```yaml
# application.yml（属性名以你的 Spring AI 版本官方文档为准）
spring:
  elasticsearch:
    uris: http://localhost:9200      # ES 连接（学习版关了 security，无需 username/password）
    # username: elastic              # 生产开了 security 才需要
    # password: your-password
  ai:
    vectorstore:
      elasticsearch:
        index-name: spring-ai-docs   # 向量数据存这个 index
        dimensions: 1536             # ★ 必须与 embedding 模型输出维度一致
        similarity: cosine           # 度量：cosine / dot_product / l2_norm，与检索一致
        initialize-schema: true      # 首次自动建 index + dense_vector mapping
```

```java
// 注入即用：add 会自动调 EmbeddingModel 把文档转向量再存；similaritySearch 自动向量化查询
@Autowired VectorStore vectorStore;

// 入库
vectorStore.add(List.of(
    new Document("Elasticsearch 8.x 原生支持向量与混合检索", Map.of("source", "doc1")),
    new Document("Spring AI 让 Java 接各种向量库很简单",     Map.of("source", "doc2"))
));

// 语义检索 Top-3（可带元数据过滤）
List<Document> hits = vectorStore.similaritySearch(
    SearchRequest.builder().query("ES 能做向量检索吗").topK(3).build());
```

> 和 01-Milvus 那节一样：从内存版 `SimpleVectorStore` 换成 `ElasticsearchVectorStore`，**业务代码几乎不变**——这就是面向 `VectorStore` 接口编程的好处，底层向量库可换。框架 RAG 代码见 [`../../ai-learning/spring-ai-learning/11-rag-etl`](../../ai-learning/spring-ai-learning)。
>
> 注意：Spring AI 的 `ElasticsearchVectorStore` 默认做的是**向量相似检索**；如果要用到 ES 的 **BM25 + 向量 RRF 混合检索**，通常需要用原生 ES Java client 自己写混合查询（`VectorStore` 接口主要暴露纯向量语义检索）。

## 🎯 适用场景 / 选型

**选 Elasticsearch**：
- **已经在用 ES**（电商/站内搜索、ELK 日志分析）——直接加 `dense_vector` 字段复用，不必新引入向量库、少维护一套系统。
- **要混合检索**——既要关键词精确匹配（商品名、错误码、专有名词 BM25 打得准）又要语义召回（同义/近义/换句话说），ES 的 **BM25 + 向量 + RRF** 是全场最强组合。
- 已有成熟的过滤/聚合/高亮/分页等搜索能力，想在其上叠加语义。

**别选 Elasticsearch**：
- **纯向量、海量（十亿级）、要极致性能** → 用 **Milvus**（索引最全 HNSW/IVF/DiskANN、GPU 加速、量化压缩、水平扩展更专业）。
- **只是学习/原型** → Chroma / pgvector 更省事；ES 集群吃内存、运维有门槛。
- **只需要向量、又已有 PostgreSQL** → pgvector 更轻，和业务库一体还有事务。

> **一句话**：**要"搜索 + 语义"混合、或手上已有 ES → Elasticsearch；纯向量专业海量 → Milvus。** 别为了几万条纯向量单独上一套 ES 集群。

## ❓ 高频面试题

**Q：ES 8.x 做向量检索，相比 Milvus 这类专业向量库，优势和劣势各是什么？**
A：**优势**核心是两点：① **复用**——已经在用 ES 做搜索/日志的团队，加个 `dense_vector` 字段就能做向量，不必新引入、运维一套独立向量库；② **混合检索最强**——ES 有成熟的 **BM25 全文检索**，把它和向量 kNN 用 **RRF** 融合，是"关键词精确 + 语义召回"互补的最佳载体，这是纯向量库比不了的。**劣势**：ES 是搜索引擎不是专业向量库，超大规模纯向量场景（十亿级、DiskANN 磁盘索引、GPU 加速、PQ 量化压缩）不如 Milvus 专业；ES 集群本身**吃内存、运维有门槛**；向量是 8.x 才成熟的能力。选型结论：**已有 ES 或要混合检索 → ES；纯向量海量极致性能 → Milvus。**

**Q：ES 里向量字段怎么建？`dense_vector` 有哪些关键参数？**
A：向量在 ES 里是 mapping 的一种字段类型 **`dense_vector`**，三个关键属性：**`dims`**（维度，必须与 embedding 模型输出一致，8.x 上限 4096）、**`index: true`**（建 **HNSW** 索引，不建就只能存不能高效 kNN）、**`similarity`**（度量：`cosine` 最常用于文本 / `dot_product` 要求归一化更快 / `l2_norm` 欧氏）。检索用 **`knn` 查询**，给 `query_vector` 和 `k`，再用 **`num_candidates`** 控制每分片 HNSW 探索的候选数（类似 HNSW 的 `ef`，越大越准越慢）。度量在建索引和检索必须一致——这是所有向量库的通用铁律。

**Q：ES 的混合检索（Hybrid Search）怎么做？RRF 是什么、解决什么问题？**
A：混合检索 = 同一个请求里让 **`query`（BM25 全文，看字面/关键词）** 和 **`knn`（向量，看语义）** 各召回一批，再融合排序。融合用 **RRF（Reciprocal Rank Fusion，倒数排名融合）**：对每一路结果按名次算 `1/(k + rank)`（k 默认 60）再相加，按融合分排最终顺序。RRF 的关键在于**只看名次不看原始分数**——因为 BM25 的分数（可能 0~30）和向量相似度（0~1）**量纲完全不同，直接相加会被大数值一方主导**，RRF 用排名规避了归一化难题。价值：关键词漏掉的语义相关文档、语义漏掉的精确术语，两路互相补齐，召回更全、排序更稳。

**Q：ES 的 "index" 和向量里的 "索引（HNSW）" 是一回事吗？kNN 用的是精确还是近似？**
A：**不是一回事，是 ES 术语的一个坑**。ES 的 **index** 指"一批文档的容器"，相当于关系库的**表/库**；而向量领域说的**索引**指 HNSW/IVF 这类 **ANN 数据结构**。在 ES 里，当 `dense_vector` 设 `index: true` 时，底层为该字段建的是 **HNSW**，`knn` 查询走的是 **ANN 近似最近邻**（用 `num_candidates` 换精度/速度）；ES 也支持**精确暴力 kNN**（`script_score` 用 `cosineSimilarity` 脚本逐条算），但只适合小数据量或强过滤后的场景，大规模必须用 HNSW 的近似 kNN。

**Q：什么时候不该用 ES 做向量？**
A：三种情况别用：① **纯向量、海量、要极致性能**（十亿级、要 DiskANN/GPU/量化）——Milvus 更专业；② **只是学习/原型或数据量很小**——ES 集群吃内存、运维有门槛，用 Chroma/pgvector 更省事；③ **只需要向量且已有 PostgreSQL**——pgvector 和业务库一体、更轻、有事务。ES 做向量的价值前提是"**已经在用 ES**"或"**确实需要 BM25 + 向量的混合检索**"，脱离这两点单为向量上 ES 是过度设计。

## ⚠️ 踩坑 / 生产建议

- ⚠️ **向量能力要 ES 8.x**：`dense_vector` 支持 `index`/`similarity`/kNN 是 **8.x 才成熟**的（7.x 只能存不能高效检索、无 kNN 查询、无 RRF）。用向量务必上 8.x，且 RRF/`retriever` 语法在 8.x 各小版本有演进，**照你所用的确切版本官方文档写**。
- ⚠️ **`dims` 必须与 embedding 模型输出一致，且有上限**：ES 8.x `dense_vector` 维度上限 **4096**；填错维度插入/检索报错。**换 embedding 模型要重建 index**（向量空间不通用，这是所有向量库的铁律）。
- ⚠️ **`similarity` 建索引与检索必须一致**：都用 `cosine` 就别一边 `l2_norm`；用 `dot_product` 时**向量必须先归一化**，否则结果错乱。
- ⚠️ **混合检索要调参**：`num_candidates`（kNN 候选数）小了召回不足、大了变慢；RRF 的 `rank_constant`/`rank_window_size` 影响两路权重与融合质量，需要按数据实测调，不是配上就最优。
- ✅ **资源占用大、内存规划要留够**：ES 是 JVM 应用，HNSW 索引常驻堆外内存，向量维度×条数×4 字节 + 图结构开销都要算；`ES_JAVA_OPTS` 堆别超物理内存一半，给文件系统缓存留空间，别 OOM。
- ✅ **生产别关 security、别裸奔**：学习版 `xpack.security.enabled=false` 只为省事；生产必须开安全认证、配 TLS，9200 不要直接暴露公网。

---

> 🔗 向量检索原理（相似度/ANN/HNSW）→ [`../../ai-learning/llm-app-learning/12-similarity-ann.md`](../../ai-learning/llm-app-learning/12-similarity-ann.md)；RAG 全流程 → [`../../ai-learning/llm-app-learning/14-rag-overview.md`](../../ai-learning/llm-app-learning/14-rag-overview.md)；选型总表 → [`../README.md`](../README.md)。
