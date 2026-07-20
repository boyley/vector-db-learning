# 02 · pgvector（PostgreSQL 向量扩展）

> pgvector 是给 **PostgreSQL** 装的一个向量扩展，一条 `CREATE EXTENSION vector;` 就让你的关系库多出向量存储与相似检索能力。**已经在用 PG？向量需求先上它。** 适合已有 PG、中小规模（百万~千万级）、想让向量和业务数据/事务待在一起的团队。重要度 ⭐⭐⭐。

## 🎯 一句话定位

**已经有 PostgreSQL、量不大（百万~千万级）、想省一套系统 → 首选 pgvector。** 它不是独立的向量库，而是 PG 的一个扩展：向量列和你的订单表、用户表在同一个库、同一套事务里，`JOIN`、`WHERE`、事务、备份、权限全部复用 PG 已有的一切，**不用再引入、运维、备份一个新系统**。代价是：到亿级向量、要 GPU/DiskANN/分布式这种专业向量能力时，它撑不住——那时才该上 Milvus。一句话：**"能用 PG 解决就别上专业向量库"，pgvector 就是这条原则的最佳落点。**

## 📖 核心概念 / 架构

pgvector 没有独立进程/组件（不像 Milvus 要 etcd + MinIO），它就是 PG 里的一个扩展，核心只有三件事：**一个新列类型 + 三个距离运算符 + 两种索引**。

**1) 开扩展 + 向量列类型**

```sql
CREATE EXTENSION IF NOT EXISTS vector;   -- 每个数据库开一次，之后才有 vector 类型
-- 之后就能建 vector(N) 列，N = embedding 维度，必须与你的模型输出一致
-- 例：OpenAI text-embedding-3-small = 1536，bge-m3 = 1024
CREATE TABLE docs (embedding vector(1536));
```

**2) 三种距离运算符（★ pgvector 最核心的记忆点）**

| 运算符 | 距离 | 对应含义 | Spring AI / 索引 ops |
|---|---|---|---|
| `<->` | **L2 欧氏距离** | 直线距离，越小越近 | `vector_l2_ops` |
| `<=>` | **cosine 余弦距离** | `1 - 余弦相似度`，越小越相似，**文本 embedding 最常用** | `vector_cosine_ops` |
| `<#>` | **负点积（negative inner product）** | 点积取负，越小越相似（向量已归一化时等价 cosine） | `vector_ip_ops` |

> 记法：`<->` 是"直线"（L2），`<=>` 中间的 `=` 像"角度相等"（cosine），`<#>` 的 `#` 是点积。**建索引用的 ops 必须和查询用的运算符配对**——建 `vector_cosine_ops` 索引，查询就要用 `<=>`，否则索引用不上、退化成全表扫描。

**3) 两种 ANN 索引：HNSW vs IVFFlat（★ 高频对比）**

不建索引时相似检索是**精确但暴力全表扫描**（顺序扫每一行算距离），小表能忍，大表必须建 ANN（近似最近邻）索引。pgvector 提供两种：

| 维度 | **HNSW**（图索引） | **IVFFlat**（倒排+聚类） |
|---|---|---|
| 原理 | 多层邻居图，从上层入口逐层逼近 | 先 k-means 把向量分成 `lists` 个桶，查询只搜最近几个桶 |
| 查询速度/召回 | **更快、召回更高** | 略慢、召回略低 |
| 建索引 | 慢、内存占用大 | **建得快、内存省** |
| 关键参数 | `m`(每层连接数,默认16)、`ef_construction`(构建质量,默认64)；查询侧 `hnsw.ef_search` | `lists`(桶数,建议 `行数/1000`)；查询侧 `ivfflat.probes` |
| 何时用 | **默认首选**，读多、要低延迟高召回 | 数据频繁大批量重建、内存紧张、能接受略低召回 |

> 一句话选型：**大多数场景直接 HNSW**；只有当"数据量大到 HNSW 建索引太慢/太吃内存"或"要频繁全量重建"时才考虑 IVFFlat。注意 IVFFlat **必须在有数据之后再建**（要靠已有数据聚类），空表建的桶质量差。

```
PostgreSQL 数据库 (vectordb)
 └─ 表 docs：id + content(text) + metadata(jsonb) + embedding vector(1536)
      ├─ 普通列/索引：和业务表一样，可 JOIN、WHERE、事务
      ├─ 向量索引：CREATE INDEX ... USING hnsw (embedding vector_cosine_ops)
      └─ 检索：SELECT ... ORDER BY embedding <=> '[查询向量]' LIMIT k
              └─ 可叠加 WHERE metadata->>'source' = 'doc1'  (元数据过滤)
```

## 🐳 Docker 部署

**1) 一键启动**（本目录已备好 [`docker-compose.yml`](docker-compose.yml)，用官方 `pgvector/pgvector:pg16`，PG 16 已预装 pgvector）：

```bash
cd 02-pgvector
docker compose up -d           # 后台起 1 个容器（pgvector，比 Milvus 三件套省太多）
docker compose ps              # 等 pgvector 状态变 healthy（约 5~15 秒）
```

**2) 验证就绪 + 开扩展**：

```bash
# 进容器里的 psql
docker compose exec postgres psql -U postgres -d vectordb

# 在 psql 里：开扩展 + 确认版本
vectordb=# CREATE EXTENSION IF NOT EXISTS vector;
vectordb=# SELECT extversion FROM pg_extension WHERE extname = 'vector';   -- 有版本号即就绪
vectordb=# SELECT '[1,2,3]'::vector;                                        -- 能解析即扩展可用
```

**3) 关键端口 / 连接信息**：

| 项 | 值 |
|---|---|
| **端口** | **5432**（★ PG 标准端口，Java/Spring AI/psql 都连这个） |
| 数据库 | `vectordb` |
| 用户 / 密码 | `postgres` / `postgres`（见 compose 的 `POSTGRES_*` 环境变量） |
| 连接串 | `jdbc:postgresql://localhost:5432/vectordb` |

**4) 可视化工具**：pgvector 就是普通 PG，**任何 PG 客户端都能用**——`psql`、DBeaver、pgAdmin、DataGrip、JetBrains Database 工具都行，向量列会显示成 `[0.1,0.2,...]` 文本。不需要专门的可视化组件（对比 Milvus 要 Attu）。

**5) 停止 / 清理**：

```bash
docker compose down            # 停容器（./volumes/pgdata 数据保留）
docker compose down -v         # 连数据卷一起删
```

## 🔧 基础使用

纯 SQL 跑一遍完整流程（在 `docker compose exec postgres psql -U postgres -d vectordb` 里执行）。这里用 3 维演示，真实场景是 embedding 模型的维度（如 1536）：

```sql
-- 0) 开扩展（每个库一次）
CREATE EXTENSION IF NOT EXISTS vector;

-- 1) 建表：向量列 + 业务/元数据列（和普通表一起，这就是 pgvector 的价值）
CREATE TABLE items (
    id        bigserial PRIMARY KEY,
    content   text,
    category  text,                 -- 元数据列，可直接 WHERE 过滤
    embedding vector(3)             -- ★ 维度必须与 embedding 模型一致
);

-- 2) 插入向量（真实场景向量来自 embedding 模型；这里手写演示）
INSERT INTO items (content, category, embedding) VALUES
  ('Java 教程',   'tech', '[0.1, 0.2, 0.3]'),
  ('Python 教程', 'tech', '[0.2, 0.1, 0.4]'),
  ('午餐菜谱',    'food', '[0.9, 0.8, 0.1]');

-- 3) 建 HNSW 索引（cosine：ops 用 vector_cosine_ops，查询就要用 <=>）
CREATE INDEX ON items USING hnsw (embedding vector_cosine_ops);
-- 备选 IVFFlat（数据多、要省内存时；必须有数据后再建）：
-- CREATE INDEX ON items USING ivfflat (embedding vector_cosine_ops) WITH (lists = 100);

-- 4) 相似检索：给查询向量，取最相似 Top-2（<=> 与索引 ops 配对）
SELECT id, content, embedding <=> '[0.1, 0.2, 0.25]' AS distance
FROM items
ORDER BY embedding <=> '[0.1, 0.2, 0.25]'    -- ★ ORDER BY 距离升序 = 最相似在前
LIMIT 2;

-- 5) 带元数据过滤的检索（RAG 常用：只在某类目里语义检索）
SELECT id, content, embedding <=> '[0.1, 0.2, 0.25]' AS distance
FROM items
WHERE category = 'tech'                        -- 先按元数据过滤，再向量排序
ORDER BY embedding <=> '[0.1, 0.2, 0.25]'
LIMIT 2;
```

> 关键点：**`vector(N)` 列 → 插入 `'[...]'` 字面量 → `USING hnsw (col vector_cosine_ops)` 建索引 → `ORDER BY col <=> '查询向量' LIMIT k` 取 Top-K**。运算符（`<=>`）必须与索引 ops（`vector_cosine_ops`）配对，否则索引失效。想调查询召回：`SET hnsw.ef_search = 100;`（越大越准越慢）。

## 🌱 Java / Spring AI 集成

做 RAG 时不手写 SQL，Spring AI 提供 `PgVectorStore`，把"embedding + 建表建索引 + 存 + 检索"都封装好。

```xml
<!-- Spring AI 1.1.x：pgvector 向量库 starter（版本由 spring-ai-bom 托管，不用写 version） -->
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-vector-store-pgvector</artifactId>
</dependency>
<!-- 还需一个 EmbeddingModel（如 spring-ai-starter-model-openai）把文本转向量 -->
```

```yaml
# application.yml（属性名以你的 Spring AI 版本官方文档为准）
spring:
  datasource:                          # pgvector 就是 PG，配普通数据源即可
    url: jdbc:postgresql://localhost:5432/vectordb
    username: postgres
    password: postgres
  ai:
    vectorstore:
      pgvector:
        index-type: HNSW               # 或 IVFFLAT
        distance-type: COSINE_DISTANCE # 对应 <=> / vector_cosine_ops，与查询一致
        dimensions: 1536               # ★ 必须与 embedding 模型输出维度一致
        initialize-schema: true        # 首次自动建表 + 建向量索引 + 开扩展
        # table-name: vector_store     # 默认表名 vector_store
```

```java
// 注入即用：add 自动调 EmbeddingModel 把文档转向量再 INSERT；search 自动向量化查询
@Autowired VectorStore vectorStore;

// 入库
vectorStore.add(List.of(
    new Document("pgvector 是 PostgreSQL 的向量扩展", Map.of("source", "doc1")),
    new Document("已有 PG 就优先用 pgvector",        Map.of("source", "doc2"))
));

// 语义检索 Top-3（可带元数据过滤，底层翻译成 WHERE + ORDER BY <=>）
List<Document> hits = vectorStore.similaritySearch(
    SearchRequest.builder()
        .query("向量库怎么选")
        .topK(3)
        .filterExpression("source == 'doc1'")   // 元数据过滤
        .build());
```

> 对比框架教程里的 `SimpleVectorStore`（内存版，重启即失）：换成 `PgVectorStore` 后**接口代码几乎不变**，但数据落进 PG、可持久化、能和业务数据一起事务/备份。且和 `MilvusVectorStore` 也是同一套 `VectorStore` 接口——**底层向量库可换，业务 RAG 代码不动**。框架 RAG 代码见 [`../../ai-learning/spring-ai-learning/11-rag-etl`](../../ai-learning/spring-ai-learning)。

## 🎯 适用场景 / 选型

**选 pgvector**：**已经在用 PostgreSQL**、向量规模中小（百万~千万级）、想让向量和业务数据待在同一个库同一套事务里（写业务数据的同时写向量、一起提交/回滚/备份）、团队不想多养一个中间件。这是**最省心、最少运维**的向量方案——不引入新系统，复用 PG 的备份/权限/高可用/监控。

**别选 pgvector（该上 Milvus）**：向量量到**亿级/十亿级**、要**专业向量能力**（DiskANN 磁盘索引省内存、GPU 加速、IVF_PQ 量化压缩、分布式水平扩展、多副本高吞吐）。pgvector 受限于单机 PG 的算力和内存，超大规模下建索引慢、查询延迟涨、吃内存，这时专业向量库（Milvus）才是正解。

| 场景 | 选 pgvector | 选 Milvus |
|---|---|---|
| 已有 PG、量不大、要事务一体 | ✅ 首选 | 过度设计 |
| 亿级向量 / 专业向量能力 / 水平扩展 | ❌ 撑不住 | ✅ |
| 运维成本 | 低（就是 PG） | 高（多组件） |
| 向量+关系数据 JOIN/事务 | ✅ 天然一体 | ❌ 跨系统 |

## ❓ 高频面试题

**Q：pgvector 和专业向量库（Milvus）的本质区别？什么时候选谁？**
A：**pgvector 是 PostgreSQL 的一个扩展**，向量存储/检索寄生在关系库里，复用 PG 的事务、JOIN、备份、权限，不引入新系统；**Milvus 是独立的分布式专业向量库**（存算分离、云原生、多组件）。选型看两个维度：**规模**——pgvector 适合百万~千万级、Milvus 撑十亿级；**能力**——要 DiskANN/GPU/量化/水平扩展这些专业向量能力就得 Milvus，只要普通 ANN 检索且已有 PG 就用 pgvector。原则："能复用已有存储、能用轻量方案就别上分布式向量库"。pgvector 最大优势是**向量和业务数据一体**（同库同事务），Milvus 的向量和你的 MySQL/PG 是两套系统，要靠应用层同步。

**Q：为什么说"已经有 PostgreSQL 就首选 pgvector"？**
A：三个理由。**① 不引入新系统**——装个扩展就行，不用部署/运维/监控/备份一套新的向量库，团队学习成本几乎为零。**② 数据一体、事务一体**——向量列和订单表、用户表在同一个库，写业务数据和写向量能在**同一个事务里一起提交/回滚**，也能直接 `JOIN` 和 `WHERE` 过滤，不用应用层做跨系统双写和最终一致的痛苦对账。**③ 复用 PG 全套能力**——高可用、主从复制、PITR 备份、权限、连接池、监控全部现成。对中小规模，这些"省下来的运维"远比"专业向量库那点性能优势"值钱。只有当规模/能力确实超出 PG 单机时，再迁移到 Milvus 不迟。

**Q：pgvector 的 HNSW 和 IVFFlat 两种索引怎么选？**
A：**HNSW 是图索引**（分层邻居图），**查询更快、召回更高**，但**建索引慢、内存占用大**，关键参数 `m`(默认16)、`ef_construction`(默认64)，查询侧调 `hnsw.ef_search`；**IVFFlat 是倒排+聚类**（k-means 分 `lists` 个桶，查询只搜最近几个桶），**建索引快、内存省**，但查询略慢、召回略低，参数 `lists`(≈行数/1000)、查询侧 `ivfflat.probes`。选择：**默认用 HNSW**（读多、要低延迟高召回的绝大多数场景）；只有当数据量大到 HNSW 建索引太慢/太吃内存、或需要频繁全量重建时才用 IVFFlat。注意 **IVFFlat 必须有数据后再建**（要靠已有数据聚类），空表建质量差；不建索引则是暴力全表扫描（精确但慢）。

**Q：pgvector 的三种距离运算符 `<->` `<=>` `<#>` 分别是什么？怎么和索引配套？**
A：`<->` 是 **L2 欧氏距离**（`vector_l2_ops`）；`<=>` 是 **cosine 余弦距离**（`vector_cosine_ops`），文本 embedding 最常用；`<#>` 是**负点积**（`vector_ip_ops`，向量归一化后等价 cosine）。三个都是"值越小越相似"，所以检索统一 `ORDER BY embedding <运算符> '查询向量' LIMIT k` 升序取 Top-K。**关键铁律：建索引用的 ops 必须和查询用的运算符配对**——建 `vector_cosine_ops` 索引就必须用 `<=>` 查询，用错运算符会导致索引用不上、退化成全表扫描，结果虽对但极慢。度量的选择还要和你的 embedding 模型匹配（多数文本模型用 cosine）。

**Q：pgvector 相似检索能像普通 SQL 一样加 WHERE 过滤吗？和向量索引怎么配合？**
A：能，而且这是 pgvector 相对独立向量库的天然优势——向量列和元数据列在同一张表，直接 `WHERE category='tech' ORDER BY embedding <=> '...' LIMIT k` 就是"先按元数据过滤再向量排序"。要注意**过滤性和索引的配合**：过滤条件很宽松时走向量 ANN 索引没问题；过滤后候选极少时 PG 可能先走普通 B-tree 索引再精算距离。生产上给常过滤的元数据列建普通索引、必要时结合 `partial index` 或分区。这种"结构化过滤 + 向量检索"一条 SQL 搞定、还能 JOIN 业务表，正是 pgvector 在 RAG 里好用的地方。

## ⚠️ 踩坑 / 生产建议

- ⚠️ **`vector(N)` 维度必须与 embedding 模型输出严格一致**（OpenAI `text-embedding-3-small`=1536、`bge-m3`=1024）——插入维度不符直接报错。**换 embedding 模型要改列维度、重建数据和索引**，这是所有向量库的通用铁律。
- ⚠️ **索引 ops 必须和查询运算符配对**：建 `vector_cosine_ops` 就只能用 `<=>` 查询。用错运算符不会报错，但**索引失效退化成全表扫描**（查询变慢），排查性能问题先 `EXPLAIN` 确认走了向量索引。
- ⚠️ **IVFFlat 要在有数据之后建**（依赖已有数据做 k-means 聚类），空表或数据太少时建的桶质量差、召回低；`lists` 太小/太大都影响效果（经验值 `行数/1000`，查询时 `probes` 调大提召回）。
- ⚠️ **HNSW 建索引慢且吃内存**：大表建 HNSW 可能很久且占大量内存，可先调大 `maintenance_work_mem`；`m`/`ef_construction` 越大质量越高但更慢更占内存，按数据规模权衡。
- ⚠️ **大规模性能不如专业向量库**：pgvector 受单机 PG 算力/内存限制，到千万级以上要认真做容量规划（内存、索引大小），**亿级就别硬扛、迁 Milvus**。别为了"少一个系统"把 PG 拖垮。
- ✅ **生产建议**：向量列建议放独立表并配连接池；`initialize-schema: true` 仅开发期方便，生产建议手动管理 DDL；`5432` 别裸奔公网，走内网 + 强密码 + PG 的 RBAC。

---

> 🔗 向量检索原理（相似度/ANN/HNSW/IVF）→ [`../../ai-learning/llm-app-learning/12-similarity-ann.md`](../../ai-learning/llm-app-learning/12-similarity-ann.md)；RAG 全流程 → [`../../ai-learning/llm-app-learning/14-rag-overview.md`](../../ai-learning/llm-app-learning/14-rag-overview.md)；专业向量库对照 → [`../01-milvus/README.md`](../01-milvus/README.md)；选型总表 → [`../README.md`](../README.md)。
