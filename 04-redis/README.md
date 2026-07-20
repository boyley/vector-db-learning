# 04 · Redis（RediSearch 向量检索）

> Redis Stack 的 **RediSearch** 模块给 Redis 加上了向量检索能力：**已经在用 Redis 做缓存？直接复用它做向量库**，低延迟、缓存与向量一体，省一套系统。适合量不大、要极致延迟、想少运维的团队。注意：**普通 Redis 不行，必须 Redis Stack / RediSearch 模块**。重要度 ⭐⭐。

## 🎯 一句话定位

**已经有 Redis、向量量不大（几万~几百万）、要低延迟、不想再多养一套向量库 → 用 Redis（RediSearch）做向量检索。** 它把向量索引直接放进内存里的 Redis，检索延迟极低（内存计算），还能和你的缓存、会话、限流共用一个实例；代价是**吃内存**（全量向量+索引常驻内存）、且**必须是 Redis Stack**（或普通 Redis 加载了 RediSearch 模块），裸的 `redis:latest` 没有向量能力。要海量、要专业索引调优 → 上 Milvus。

## 📖 核心概念 / 架构

**为什么普通 Redis 不能做向量？**

Redis 内核只有 String/Hash/List/Set/ZSet 等基础结构，**没有向量索引**。向量检索能力来自可加载的 **RediSearch 模块**（提供二级索引 + 向量 KNN），外加 **RedisJSON**（存 JSON 文档）。**Redis Stack** 就是"Redis 内核 + RediSearch + RedisJSON + 其它模块"的打包发行版，开箱即用——所以本教程用 `redis/redis-stack`，而不是 `redis`。

**核心概念（和别的向量库的对照）：**

| 概念 | 说明 | 类比 Milvus |
|---|---|---|
| **Index 索引** | `FT.CREATE` 建的搜索索引，声明要索引哪些字段（含 VECTOR 字段） | Collection + Index |
| **数据载体** | 向量和元数据存在普通的 **HASH** 或 **JSON** key 里，索引按 key 前缀（`PREFIX`）自动覆盖 | Entity |
| **VECTOR 字段** | 索引里声明的向量列：算法(HNSW/FLAT) + TYPE(FLOAT32) + DIM(维度) + DISTANCE_METRIC(COSINE/L2/IP) | 向量字段 |
| **算法 HNSW / FLAT** | HNSW=图索引，近似(ANN)、快、召回高、吃内存；FLAT=暴力全扫，100% 精确但慢、适合小数据 | HNSW / FLAT |
| **DISTANCE_METRIC** | `COSINE`(余弦) / `L2`(欧氏) / `IP`(内积)，**建索引与检索必须一致** | metric_type |
| **KNN 查询** | `FT.SEARCH` 用 `*=>[KNN k @vec $blob]` 语法找 Top-K 最近邻 | search topK |

```
Redis Stack 实例（一个进程，内存）
 ├─ RediSearch 模块 ── 提供二级索引 + 向量 KNN
 ├─ Index: idx  ON HASH  PREFIX doc:  SCHEMA
 │     text  TEXT
 │     embedding  VECTOR HNSW  TYPE FLOAT32  DIM 1536  DISTANCE_METRIC COSINE
 └─ 数据 key：doc:1 = HASH{ text: "...", embedding: <1536×float32 二进制字节> }
       检索：给查询向量的二进制 blob → KNN 找 Top-K → 可用 @field 前置过滤
```

> 关键点：**向量不是存成数组或字符串，而是存成 FLOAT32 的原始二进制字节串**（little-endian）。DIM×4 字节，一个 1536 维向量就是 6144 字节。索引、写入、查询三处的维度和字节格式必须完全对齐。

## 🐳 Docker 部署

**1) 一键启动**（本目录已备好 [`docker-compose.yml`](docker-compose.yml)，用 `redis/redis-stack` 镜像，自带 RediSearch）：

```bash
cd 04-redis
docker compose up -d           # 后台启动 redis-stack 单容器
docker compose ps              # 看状态，等 healthy
```

**2) 验证就绪**：

```bash
# ping 通即 Redis 起来了
docker exec -it redis-stack redis-cli ping          # 返回 PONG

# ★ 确认 RediSearch 模块已加载（普通 Redis 这里是空的）
docker exec -it redis-stack redis-cli MODULE LIST   # 应看到 name "search" 和 "ReJSON"
```

**3) 关键端口**：

| 端口 | 用途 |
|---|---|
| **6379** | ★ Redis 服务端口——Java/Spring AI、`redis-cli` 都连这个 |
| **8001** | **RedisInsight 可视化界面**（浏览器开 http://localhost:8001，可视化看 key、跑命令、观察索引） |

**4) 停止 / 清理**：

```bash
docker compose down            # 停容器（./data 数据卷保留）
docker compose down -v         # 连数据一起删
```

> 💡 也可直接 `docker run -d -p 6379:6379 -p 8001:8001 redis/redis-stack:latest` 起单容器。生产上若已有 Redis 集群，需确认版本 ≥ 7.2 且加载了 RediSearch 模块（Redis Stack 或 Redis 8+ 自带）。

## 🔧 基础使用

用 `redis-cli` 跑一遍完整流程（进容器：`docker exec -it redis-stack redis-cli`）。向量的二进制 blob 命令行手写很别扭，这里用记法说明，真实项目见下面 Java 段。

**1) 建索引 `FT.CREATE`**（HASH 载体，向量字段用 HNSW）：

```bash
FT.CREATE docs_idx                       \
  ON HASH PREFIX 1 doc:                   \
  SCHEMA                                   \
    text     TEXT                          \
    category TAG                           \
    embedding VECTOR HNSW 6                \
      TYPE FLOAT32 DIM 1536 DISTANCE_METRIC COSINE
# 解读：索引名 docs_idx；覆盖所有 doc: 前缀的 HASH；
#   VECTOR HNSW 6 = 用 HNSW 算法、后跟 6 个（3 对）参数：
#   TYPE FLOAT32 / DIM 1536 / DISTANCE_METRIC COSINE
#   小数据要 100% 精确可把 HNSW 换成 FLAT
```

**2) 写数据 `HSET`**（embedding 存 FLOAT32 二进制字节）：

```bash
# 真实场景 embedding 由 embedding 模型产出，转成 little-endian FLOAT32 字节串再 HSET
HSET doc:1 text "Redis 向量检索教程" category tech embedding "<1536×float32 二进制字节>"
HSET doc:2 text "Milvus 专业向量库"   category tech embedding "<1536×float32 二进制字节>"
```

**3) KNN 相似检索 `FT.SEARCH`**（给查询向量的二进制 blob，找 Top-3）：

```bash
FT.SEARCH docs_idx "*=>[KNN 3 @embedding $q AS score]"  \
  PARAMS 2 q "<查询向量的 float32 二进制字节>"             \
  SORTBY score                                            \
  RETURN 2 text score                                     \
  DIALECT 2
# 语法解读：
#   *=>[KNN 3 @embedding $q]  = 在全部文档(*)上，对 @embedding 字段做 KNN，取 3 个最近邻
#   $q 是查询向量占位符，由 PARAMS 传入（2 = 后面跟 1 个键值对：q + 字节）
#   AS score 把距离命名为 score，再 SORTBY score 升序（距离越小越相似）
#   DIALECT 2 是使用 KNN 语法所必需的查询方言
```

**4) 带元数据过滤的混合检索**（先按标量过滤，再 KNN）：

```bash
# 只在 category=tech 的文档里做向量 Top-3（前置过滤 pre-filter）
FT.SEARCH docs_idx "(@category:{tech})=>[KNN 3 @embedding $q AS score]" \
  PARAMS 2 q "<查询向量字节>" SORTBY score DIALECT 2
```

**Java 里生成向量字节**（关键：float[] → little-endian FLOAT32 byte[]）：

```java
// 把 embedding 模型输出的 float[] 转成 RediSearch 要的二进制 blob
static byte[] toBytes(float[] v) {
    ByteBuffer buf = ByteBuffer.allocate(v.length * 4).order(ByteOrder.LITTLE_ENDIAN);
    for (float f : v) buf.putFloat(f);
    return buf.array();
}
// 用 Jedis：jedis.hset(key.getBytes(), "embedding".getBytes(), toBytes(vec));
// 查询：ftSearch(idx, "*=>[KNN 3 @embedding $q AS score]", params.addParam("q", toBytes(qv)))
```

> 关键点：**FT.CREATE 定 DIM/METRIC/算法 → HSET 存 FLOAT32 字节 → FT.SEARCH 用 `*=>[KNN k @vec $blob]` + PARAMS 传字节 + DIALECT 2**。写入和查询的向量都必须是同维度、同 FLOAT32 字节格式。

## 🌱 Java / Spring AI 集成

做 RAG 时不用手写 Jedis 和字节转换，Spring AI 的 `RedisVectorStore` 把"embedding + 存 HASH + 建索引 + KNN 检索"全封装好：

```xml
<!-- Spring AI 1.1.x：Redis 向量库 starter（版本由 spring-ai-bom 托管，不用写 version） -->
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-vector-store-redis</artifactId>
</dependency>
```

```yaml
# application.yml（属性名以你的 Spring AI 版本官方文档为准）
spring:
  ai:
    vectorstore:
      redis:
        uri: redis://localhost:6379     # ★ 连 Redis Stack；有密码用 redis://:pass@host:6379
        index: spring-ai-index          # RediSearch 索引名（自动 FT.CREATE）
        prefix: "doc:"                   # 数据 key 前缀（HASH），索引按此前缀覆盖
        initialize-schema: true          # 首次自动建索引（含 VECTOR 字段）
        # 维度由 EmbeddingModel 自动推断（须与模型输出一致，如 1536）；距离默认 COSINE
```

```java
// 注入即用：add 自动调 EmbeddingModel 把文档转向量、转字节、HSET 入库；search 自动向量化查询做 KNN
@Autowired VectorStore vectorStore;

// 入库
vectorStore.add(List.of(
    new Document("Redis 用 RediSearch 做向量检索", Map.of("source", "doc1")),
    new Document("已有 Redis 就复用它当向量库", Map.of("source", "doc2"))
));

// 语义检索 Top-3（可带元数据过滤表达式）
List<Document> hits = vectorStore.similaritySearch(
    SearchRequest.builder().query("向量库怎么选").topK(3).build());
```

> 和 Milvus 那篇一样：业务代码就是 `VectorStore.add / similaritySearch` 这套接口，**换库只改依赖和 yml，业务代码几乎不动**。用 Redis 的好处是——你的缓存、会话、RAG 向量可以共用同一个 Redis 实例。框架 RAG 代码见 [`../../ai-learning/spring-ai-learning`](../../ai-learning/spring-ai-learning)。

## 🎯 适用场景 / 选型

**选 Redis（RediSearch）**：**已经在用 Redis**（缓存/会话/队列），向量量不大（几万~几百万）、要极低延迟（内存计算）、想少养一套系统、缓存与向量一体化。典型：中小型 RAG、语义缓存、实时推荐的近线检索。

**别选 Redis 向量**：向量海量（千万~十亿级）、要专业索引调优（DiskANN/IVF_PQ/GPU）、要存算分离和水平扩展 → **上 Milvus**；已有 PostgreSQL 且不想引入内存成本 → **pgvector**。**Redis 向量最大约束是内存**：全量向量+HNSW 索引常驻内存，1536 维百万条约 6GB+，规模一大内存成本吃不消。

> 一句话选型：**"已用 Redis + 量不大 + 要低延迟" → Redis 向量；"专业 + 海量 + 要扩展" → Milvus。**

## ❓ 高频面试题

**Q：普通 Redis 能做向量检索吗？**
A：**不能**。Redis 内核只有 String/Hash/ZSet 等基础结构，没有向量索引和 KNN 能力。向量检索来自可加载的 **RediSearch 模块**（提供二级索引 + 向量字段 + KNN 查询），通常还搭配 RedisJSON。要用向量必须是 **Redis Stack**（Redis 内核 + RediSearch + RedisJSON 的打包发行版）或普通 Redis 显式加载了 RediSearch 模块（Redis 8+ 已内置）。裸的 `redis:latest` 跑 `FT.CREATE` 会直接报未知命令。面试能点出"普通 Redis 不行、要 Stack/RediSearch 模块"是基本盘。

**Q：Redis 做向量库和专业向量库（Milvus）比，优劣在哪？什么时候用它？**
A：**优势**——① 复用已有 Redis，省一套系统和运维；② 内存计算，检索延迟极低；③ 缓存/会话/向量一体，架构简单。**劣势**——① 全量向量+索引常驻内存，**内存成本高、扛不了海量**；② 索引类型少（只 HNSW/FLAT），没有 DiskANN/IVF_PQ/GPU 这些专业优化；③ 无存算分离、水平扩展能力弱于 Milvus。**选型**：已用 Redis、量不大（百万级内）、要低延迟 → Redis 向量最省事；量到千万/十亿级、要专业调优和扩展 → Milvus。原则是"能复用已有存储、量不大就别上分布式向量库"。

**Q：RediSearch 的向量索引 HNSW 和 FLAT 怎么选？**
A：**FLAT** 是暴力全扫（brute-force），对每个查询逐一算距离，**100% 精确（召回率 1.0）但 O(N) 慢**，适合数据量小（几千~几万）或要求绝对精确的场景。**HNSW** 是分层图的近似最近邻（ANN），**查询快（近似 O(log N)）、召回高，但吃内存、构建慢、结果是近似的**，适合数据量大、能接受轻微召回损失的场景。可调 `M`（每节点边数）、`EF_CONSTRUCTION`（建图精度）、`EF_RUNTIME`（查询精度/速度权衡）。经验：**小数据/要精确 → FLAT；数据上规模/要低延迟 → HNSW**。这和 Milvus 里 FLAT vs HNSW/IVF 的取舍是同一套逻辑。

**Q：向量在 RediSearch 里是怎么存的？为什么要转二进制？**
A：向量存在普通 **HASH 或 JSON** key 里，但 VECTOR 字段的值不是数组或字符串，而是 **FLOAT32 的原始二进制字节串（little-endian）**——DIM×4 字节，1536 维就是 6144 字节。这样存是为了紧凑和检索时能直接按内存布局算距离，无需解析。所以 Java 里要把 `float[]` 用 `ByteBuffer`（LITTLE_ENDIAN）转成 `byte[]` 再 HSET，查询向量同样转字节经 `PARAMS` 传入。**写入维度、索引 DIM、查询维度三者必须完全一致**，字节格式也必须对齐，否则报错或结果错乱。

**Q：向量检索能像 SQL 一样带条件过滤吗？RediSearch 怎么做？**
A：能，叫**混合查询 / 前置过滤（pre-filter）**。因为 RediSearch 本身是全文/二级索引引擎，可以在 KNN 前用标量条件过滤：语法是 `(@category:{tech} @year:[2020 2025])=>[KNN k @embedding $q]`——先用 TAG/NUMERIC/TEXT 条件缩小候选集，再在满足条件的文档里做向量 Top-K。这对 RAG 很实用（"只在某部门/某时间的文档里语义检索"）。相比之下这正是"Redis 既是缓存又是搜索引擎"带来的红利。

## ⚠️ 踩坑 / 生产建议

- ⚠️ **必须 Redis Stack / RediSearch 模块**：普通 `redis` 镜像没有 `FT.CREATE`，跑起来报未知命令。用 `redis/redis-stack`，或确认生产 Redis 已加载 search 模块（`MODULE LIST` 里有 `search`）。
- ⚠️ **向量必须是 FLOAT32 二进制字节（little-endian）**：别存成 JSON 数组字符串或用大端序。Java 用 `ByteBuffer.order(LITTLE_ENDIAN).putFloat(...)`；字节数 = DIM×4。
- ⚠️ **维度必须处处一致**：`FT.CREATE` 的 `DIM`、写入向量长度、查询向量长度、embedding 模型输出维度四者严格相等。**换 embedding 模型要重建索引并重灌数据**（维度变了旧索引作废）。
- ⚠️ **建索引与检索的 `DISTANCE_METRIC` 必须一致**（都 COSINE，别一个 COSINE 一个 L2），否则相似度排序错乱。
- ✅ **内存是头号成本**：全量向量 + HNSW 索引常驻内存，DIM×条数×4 字节 + 图索引开销（1536 维百万条 ≈ 6GB+ 原始，加索引更多）。上规模前先做容量规划，配好 `maxmemory` 和淘汰策略，别让向量数据被 LRU 淘汰掉。
- ✅ **别裸奔**：6379 生产要设 `requirepass`/ACL 和网络隔离，别公网直连；开 AOF/RDB 持久化（本 compose 已开），否则重启丢向量。

---

> 🔗 向量检索原理（相似度/ANN/HNSW）→ [`../../ai-learning/llm-app-learning/12-similarity-ann.md`](../../ai-learning/llm-app-learning/12-similarity-ann.md)；RAG 全流程 → [`../../ai-learning/llm-app-learning/14-rag-overview.md`](../../ai-learning/llm-app-learning/14-rag-overview.md)；选型总表 → [`../README.md`](../README.md)；专业向量库对比 → [`../01-milvus/README.md`](../01-milvus/README.md)。
