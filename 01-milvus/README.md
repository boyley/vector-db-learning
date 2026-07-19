# 01 · Milvus（专业级向量数据库）

> Milvus 是**云原生、分布式、面向十亿级向量**的开源向量数据库，向量库领域的标杆。适合数据量大、要专业向量能力的生产场景。重要度 ⭐⭐⭐。

## 🎯 一句话定位

**要存海量向量、要高性能相似检索、要生产级可扩展 → 选 Milvus。** 它索引最全（HNSW/IVF/DiskANN）、能撑十亿级、云原生可水平扩展；代价是**组件多、运维重**（单机版都要 etcd + MinIO + Milvus 三件套）。学习/原型别用它，用 Chroma/pgvector 更省事。

## 📖 核心概念 / 架构

**Milvus 的存储分工（为什么单机也要三个容器）：**

| 组件 | 作用 |
|---|---|
| **Milvus (standalone)** | 核心：处理建集合、插入、建索引、检索的计算 |
| **etcd** | 存**元数据**（集合 schema、索引信息、节点状态） |
| **MinIO**（对象存储） | 存**实际的向量数据和索引文件**（Milvus 计算与存储分离，数据落对象存储） |

> 这就是 Milvus"计算存储分离、云原生"的体现——生产集群版还会把 Milvus 拆成 proxy / query node / data node / index node 等多角色独立扩缩容。单机版把它们合成一个进程，但 etcd/MinIO 依赖仍在。

**核心数据模型概念：**

| 概念 | 类比 MySQL | 说明 |
|---|---|---|
| **Collection 集合** | 表 | 一批同结构向量的容器 |
| **Field 字段 / Schema** | 列 | 含**向量字段**（`FloatVector`，要指定 `dim` 维度）+ 标量字段（id/文本/元数据） |
| **Entity 实体** | 行 | 一条记录（一个向量 + 其元数据） |
| **Partition 分区** | 分区 | 集合内再分片，检索时可只搜某分区提速 |
| **Index 索引** | 索引 | 建在向量字段上的 ANN 索引（HNSW/IVF…），**不建索引检索极慢** |
| **Metric Type 度量** | — | 相似度算法：`COSINE` / `IP`(点积) / `L2`(欧氏)，**建索引和检索要一致** |

```
Collection(集合)
 ├─ Schema: id(Int64,主键) + embedding(FloatVector, dim=1536) + text(VarChar) + meta(...)
 ├─ Index on embedding: HNSW, metric=COSINE
 └─ Entities: 一条条 (向量 + 文本 + 元数据)
      检索: 给查询向量 → ANN 索引找 Top-K 最相似 → 可加标量过滤(meta==xxx)
```

## 🐳 Docker 部署

**1) 一键启动**（本目录已备好 [`docker-compose.yml`](docker-compose.yml)，含 etcd + MinIO + Milvus + Attu 可视化）：

```bash
cd 01-milvus
docker compose up -d           # 后台启动 4 个容器
docker compose ps              # 等 milvus-standalone 状态变 healthy（约 30~90 秒）
```

**2) 验证就绪**：

```bash
# 健康检查（返回 OK 即就绪）
curl http://localhost:9091/healthz
# 看日志
docker compose logs -f standalone
```

**3) 关键端口**：

| 端口 | 用途 |
|---|---|
| **19530** | ★ Milvus gRPC 服务——Java/Python SDK、Spring AI 都连这个 |
| 9091 | Milvus 健康/指标 |
| 8000 | **Attu 可视化界面**（浏览器开 http://localhost:8000，Milvus 地址填 `standalone:19530`） |
| 9001 | MinIO 控制台（minioadmin/minioadmin） |

**4) 停止 / 清理**：

```bash
docker compose down            # 停容器（数据卷 ./volumes 保留）
docker compose down -v         # 连数据一起删
```

> 💡 **免部署替代**：只想本地跑通概念，可用 **Milvus Lite**（`pip install pymilvus`，`MilvusClient("./milvus.db")` 直接嵌入式跑，无需 Docker）；但生产/集成还是用上面的服务版。

## 🔧 基础使用

推荐先用 **Attu 界面**（http://localhost:8000）点一遍：建 collection → 看 schema → 建索引 → 导入/检索，直观。下面给 **Java SDK** 代码（Milvus 官方 `milvus-sdk-java`）跑一遍完整流程：

```xml
<!-- pom.xml -->
<dependency>
    <groupId>io.milvus</groupId>
    <artifactId>milvus-sdk-java</artifactId>
    <version>2.5.4</version>
</dependency>
```

```java
import io.milvus.v2.client.*;
import io.milvus.v2.common.*;
import io.milvus.v2.service.collection.request.*;
import io.milvus.v2.service.vector.request.*;
import io.milvus.v2.service.vector.request.data.FloatVec;
import io.milvus.v2.service.vector.response.SearchResp;
import java.util.*;

public class MilvusQuickstart {
    public static void main(String[] args) {
        // 1) 连接 Milvus（gRPC 19530）
        MilvusClientV2 client = new MilvusClientV2(
                ConnectConfig.builder().uri("http://localhost:19530").build());

        String coll = "demo_docs";
        int dim = 4;   // 演示用 4 维；真实用 embedding 模型的维度(如 1536)

        // 2) 建集合（快速模式：自动建 id 主键 + vector 字段）
        client.createCollection(CreateCollectionReq.builder()
                .collectionName(coll)
                .dimension(dim)
                .metricType(IndexParam.MetricType.COSINE)   // ★ 度量：余弦
                .build());

        // 3) 插入向量（真实场景这些向量来自 embedding 模型）
        List<JSONObject> rows = new ArrayList<>();
        rows.add(new JSONObject(Map.of("id", 1L, "vector", List.of(0.1f,0.2f,0.3f,0.4f), "text", "Java 教程")));
        rows.add(new JSONObject(Map.of("id", 2L, "vector", List.of(0.2f,0.1f,0.4f,0.3f), "text", "Python 教程")));
        client.insert(InsertReq.builder().collectionName(coll).data(rows).build());

        // 4) 相似检索：给一个查询向量，找最相似 Top-2
        SearchResp resp = client.search(SearchReq.builder()
                .collectionName(coll)
                .data(Collections.singletonList(new FloatVec(List.of(0.1f,0.2f,0.3f,0.35f))))
                .topK(2)
                .outputFields(List.of("text"))          // 返回元数据
                // .filter("id > 0")                    // 可加标量过滤（元数据过滤）
                .build());
        System.out.println(resp.getSearchResults());   // 打印 Top-2 命中及距离

        client.close();
    }
}
```

> 关键点：**建集合定 `dim` 和 `metricType` → 插入向量 → （快速模式自动建索引）→ search 给查询向量取 Top-K**。生产要显式建 HNSW 索引并调参（`M`、`efConstruction`）。

## 🌱 Java / Spring AI 集成

做 RAG 时不用手写上面的 SDK，Spring AI 提供 `MilvusVectorStore`，把"embedding + 存 + 检索"都封装好：

```xml
<!-- Spring AI 1.1.x：Milvus 向量库 starter -->
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-vector-store-milvus</artifactId>
</dependency>
```

```yaml
# application.yml（属性名以你的 Spring AI 版本官方文档为准）
spring:
  ai:
    vectorstore:
      milvus:
        client:
          host: localhost
          port: 19530
        database-name: default
        collection-name: vector_store
        embedding-dimension: 1536      # ★ 必须与 embedding 模型输出维度一致
        index-type: HNSW               # 或 IVF_FLAT
        metric-type: COSINE            # 与检索一致
        initialize-schema: true        # 首次自动建集合/索引
```

```java
// 注入即用：add 会自动调 EmbeddingModel 把文档转向量再存；search 自动向量化查询
@Autowired VectorStore vectorStore;

// 入库
vectorStore.add(List.of(
    new Document("Milvus 是云原生向量数据库", Map.of("source", "doc1")),
    new Document("Spring AI 让 Java 调大模型很简单", Map.of("source", "doc2"))
));

// 语义检索 Top-3（可带元数据过滤）
List<Document> hits = vectorStore.similaritySearch(
    SearchRequest.builder().query("向量库是什么").topK(3).build());
```

> 对比框架教程里的 `SimpleVectorStore`（内存版，重启即失、扛不了量）：换成 `MilvusVectorStore` 后，**接口代码几乎不变**，但数据持久化、可扩展、能上生产。这正是"面向接口编程"的好处——业务代码不动，底层向量库可换。框架 RAG 代码见 [`../../ai-learning/spring-ai-learning/11-rag-etl`](../../ai-learning/spring-ai-learning)。

## 🎯 适用场景 / 选型

**选 Milvus**：向量数据量大（千万~十亿级）、要专业向量能力（多种索引、DiskANN 磁盘索引、GPU 加速）、要水平扩展的生产系统。

**别选 Milvus**：学习/原型（用 Chroma / Milvus Lite）、已有 PostgreSQL 且量不大（用 pgvector 省一套系统）、只要低延迟小规模（用 Qdrant/Redis）。**Milvus 组件多、运维重，是它最大的"劝退点"**——别为了几万条向量上一套分布式系统。

## ❓ 高频面试题

**Q：Milvus 为什么单机版也要起 etcd 和 MinIO 三个组件？**
A：因为 Milvus 是**存算分离、云原生**架构：**etcd** 存元数据（集合 schema、索引、节点状态），**MinIO**（对象存储）存实际的向量数据和索引文件，**Milvus 进程**只负责计算（建索引、检索）。这样数据落在可扩展的对象存储上、计算节点可无状态水平扩展。代价就是即使单机也得带上 etcd + MinIO。生产集群版还会把计算进一步拆成 proxy / query / data / index node 各自扩缩容。

**Q：Milvus 支持哪些索引？HNSW 和 IVF 怎么选？**
A：Milvus 索引最全：**HNSW**（图索引，查询快、召回高，但内存占用大、构建慢）、**IVF 系列**（IVF_FLAT/IVF_SQ8/IVF_PQ，倒排+聚类分桶，内存友好、可量化压缩，召回略低）、**DiskANN**（把索引放磁盘，省内存扛超大规模）、以及 GPU 索引。选择：**追求查询性能和召回、内存够 → HNSW**；**数据量大、要省内存 → IVF_PQ 或 DiskANN**；两者都要和 `metric_type`（COSINE/IP/L2）配套，且**检索时的度量必须和建索引时一致**。

**Q：Milvus 的相似检索能像 SQL 一样带条件过滤吗？**
A：能，叫**标量过滤 / 混合查询**。集合里除了向量字段还能有标量字段（如 category、time、user_id），检索时用 `filter` 表达式（如 `category == "tech" && year > 2020`）先过滤、再在满足条件的实体里做向量 Top-K。这对 RAG 很关键——比如"只在某部门/某时间段的文档里语义检索"。Milvus 支持**标量字段建索引**加速过滤。

**Q：向量库更新/删除数据 Milvus 怎么处理？和检索一致性？**
A：Milvus 用 id 主键做 upsert/delete，但底层是**追加 + 标记删除 + 后台 compaction** 的方式（类似 LSM 思路），删除不是立即物理删除。且 Milvus 默认**最终一致**——新插入的数据要经过 flush/加载才可被检索到，可通过 `consistency_level`（Strong/Bounded/Eventually）在一致性和性能间权衡。面试能点出"Milvus 是最终一致、insert 后不一定立刻可搜、可调 consistency_level"是加分点。

**Q：什么时候不该用 Milvus？**
A：数据量不大（几万~几十万）、或已有 PostgreSQL/ES/Redis 能复用时，**别引入 Milvus**——它三组件起步、运维成本高，对小规模是过度设计。小规模/原型用 pgvector、Chroma、Qdrant 更合适。选型原则是"能复用已有存储、能用轻量方案就别上分布式向量库"。

## ⚠️ 踩坑 / 生产建议

- ⚠️ **`embedding-dimension` 必须与 embedding 模型输出维度严格一致**（如 OpenAI `text-embedding-3-small` 是 1536）——填错会插入/检索报维度错误。换 embedding 模型要**重建集合**。
- ⚠️ **建索引的 `metric_type` 与检索必须一致**（都用 COSINE，别一个 COSINE 一个 L2），否则相似度结果错乱。
- ⚠️ **不建索引检索会退化成暴力扫描、极慢**——插入后务必建索引（Spring AI `initialize-schema` 会帮建，手写 SDK 要显式建）。
- ⚠️ **insert 后不一定立刻可搜**（最终一致 + 需 flush/load）；测试时若查不到，先确认数据已 flush、集合已 load，或调 `consistency_level`。
- ✅ **生产内存规划**：HNSW 索引常驻内存，向量维度×条数×4 字节 + 索引开销，容量规划别只算原始数据；超大规模考虑 IVF_PQ/DiskANN 省内存。
- ✅ **别裸奔**：19530 生产要加认证（Milvus 支持用户名密码/RBAC）和网络隔离，别直接公网暴露。

---

> 🔗 向量检索原理（相似度/ANN/HNSW）→ [`../../ai-learning/llm-app-learning/12-similarity-ann.md`](../../ai-learning/llm-app-learning/12-similarity-ann.md)；RAG 全流程 → [`../../ai-learning/llm-app-learning/14-rag-overview.md`](../../ai-learning/llm-app-learning/14-rag-overview.md)；选型总表 → [`../README.md`](../README.md)。
