# 向量数据库学习合集 · 统一规范（所有 sub-agent 必须遵守）

> 本文件是本工程唯一风格标准。任何 agent 生成内容前先读本文件。
> 定位：**一个向量库一个目录，从 Docker 部署 → 核心概念 → 基础使用 → Java/Spring AI 集成 → 选型与踩坑，全部动手可跑**。

## 一、目录结构（一个向量库一个文件夹）

```
vector-db-learning/
├── README.md                 ← 总览 + 向量库通识 + 选型对比大表 + 各库索引 + 学习路线
├── _CONVENTIONS.md           ← 本文件
├── 01-milvus/
│   ├── README.md             ← 该向量库完整教程（部署/概念/使用/集成/选型/坑）
│   └── docker-compose.yml    ← 一键起容器
├── 02-pgvector/
│   ├── README.md
│   └── docker-compose.yml
└── ...
```

编号 = 推荐学习顺序（由主流/易上手到进阶）。

## 二、每个向量库 README 固定结构

```markdown
# NN · 向量库名（English）

> 一句话定位 + 适合谁 + 重要度（⭐⭐⭐ 主流必学 / ⭐⭐ 常用 / ⭐ 了解）。

## 🎯 一句话定位
（是什么、最适合什么场景、和别的库比强在哪。）

## 📖 核心概念 / 架构
（该库特有的概念：集合/索引/度量/分片等；有架构就配图。讲清 how/why。）

## 🐳 Docker 部署
（docker-compose 一键起 + 关键端口/依赖说明 + 启动验证命令 + 可视化工具。命令真实可跑。）

## 🔧 基础使用
（建集合/schema → 插入向量 → 建索引 → 相似检索 → 元数据过滤。给可运行示例，优先 Java SDK/命令，必要时辅以 Python/CLI。）

## 🌱 Java / Spring AI 集成
（Maven 依赖 + application.yml 配置 + VectorStore 存取代码；接回 RAG。标明 Spring AI 版本。）

## 🎯 适用场景 / 选型
（什么时候选它、什么时候别选；与其它库对比。）

## ❓ 高频面试题
**Q：……？**
A：……（3~5 个该库/向量检索相关的高频面试题，问题加粗，答案系统、到位、点出深度。含通用向量库题与该库特有题。）

## ⚠️ 踩坑 / 生产建议
（3~5 条：部署坑、维度/索引/度量一致性、扩容、成本。）
```

> 面试题要求：**系统作答**（不是一句话带过），覆盖"通用向量检索原理（相似度/ANN/HNSW/IVF）+ 该库特有点（架构/索引/一致性/选型）"。与面试速答库 [`../interview/05-ai`](../interview/05-ai)（`07-vector-embedding`）呼应，这里答得更展开。

## 三、内容语言与质量底线

- 讲解一律**中文**；产品/参数/命令/API 用英文（如 `HNSW`、`COSINE`、`collection`、`docker compose up`）。
- **所有命令、docker-compose、配置必须真实可用**，版本标清楚，能跑（我们不一定跑，但用户照着能跑）。
- Docker 部署优先给 `docker compose`（v2 语法 `docker compose` 而非 `docker-compose`），附启动验证与可视化工具（如 Milvus 的 Attu）。
- 集成以 **Java + Spring AI（1.1.x）/ LangChain4j** 为主线，接回 RAG；深度原理链接 [`../ai-learning/llm-app-learning`](../ai-learning/llm-app-learning)（如 `12-similarity-ann`、`13-vector-database`）。
- 每个向量库聚焦"部署 + 用起来 + 集成 + 选型"，别写成 API 全手册；突出动手与踩坑。
- 涉及"维度必须与 embedding 模型一致、换模型要重建"等通用铁律，各库都要点一句。

## 四、版本基准

- Docker：`docker compose`（Compose V2）。
- Milvus 2.4+/2.5+、pgvector（PostgreSQL 16 + pgvector 扩展）、Qdrant 1.x、Redis Stack 7.x、Chroma 0.5+、Weaviate 1.2x、Elasticsearch 8.x。
- Spring AI：**1.1.x**（`spring-ai-starter-vector-store-*`），属性名以对应版本官方文档为准。
