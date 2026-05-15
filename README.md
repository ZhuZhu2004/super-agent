# Super Agent Origin

基于 Spring Boot 3.5.6 和 Spring AI 1.1.0 的智能对话助手系统，集成阿里云百炼 DashScope AI 能力。

## 项目简介

Super Agent Origin 是一个企业级智能对话助手，支持 RAG（检索增强生成）、文档管理、向量检索、关键词检索、知识图谱等功能。系统基于 ReAct 架构，能够智能调用工具完成复杂任务。

## 技术栈

- **后端框架**: Spring Boot 3.5.6
- **AI 框架**: Spring AI 1.1.0 + Alibaba Cloud AI 1.1.2.0
- **JDK 版本**: Java 17
- **数据库**: MySQL、PostgreSQL (PGVector)
- **搜索引擎**: Elasticsearch
- **向量数据库**: PGVector、Milvus
- **消息队列**: Apache Kafka
- **缓存**: Redis
- **对象存储**: MinIO
- **知识图谱**: Neo4j
- **搜索工具**: Tavily API

## 项目结构

```
super-agent-origin/
├── super-agent-business/                    # 业务模块
│   └── super-agent-business-chat/          # 对话业务模块
├── super-agent-common/                      # 公共模块
│   ├── super-agent-common-frame/           # 框架公共模块
│   └── super-agent-common-web/             # Web公共模块
├── super-agent-id-generator-framework/     # ID生成框架
├── super-agent-redisson-framework/         # Redisson分布式锁框架
├── vue/                                    # 前端Vue项目
├── sql/                                    # 数据库脚本
│   ├── Mysql/                             # MySQL脚本
│   └── PostgresSql/                       # PostgreSQL脚本
└── docker-compose.yml                      # Docker部署配置
```

## 核心功能

### 1. 智能对话
- 基于 ReAct 架构的智能对话助手
- 支持多轮对话和上下文理解
- 推荐追问问题生成

### 2. RAG 检索增强生成
- 问题改写与子问题拆分
- 多通道检索（向量 + 关键词）
- 重排序精排
- 父子块文档结构

### 3. 文档管理
- 文档上传与解析（支持多种格式）
- 智能分块（递归分块、语义分块、LLM分块）
- 向量化索引构建
- 知识路由管理

### 4. 多源检索
- **向量检索**: 基于 PGVector/Milvus 的语义相似度检索
- **关键词检索**: 基于 Elasticsearch 的 BM25 检索
- **知识图谱**: 基于 Neo4j 的结构化查询

### 5. 联网搜索
- 集成 Tavily API 实现实时联网搜索
- 支持新闻、金融等多种搜索主题

## 快速开始

### 环境要求

- JDK 17+
- Maven 3.8+
- MySQL 8.0+
- PostgreSQL 14+ (需安装 PGVector 扩展)
- Redis 6.0+
- Elasticsearch 7.0+
- Kafka 2.8+
- MinIO
- Neo4j 4.0+

### 1. 克隆项目

```bash
git clone https://gitee.com/shining-stars-l/super-ai.git
cd super-agent-origin
```

### 2. 数据库初始化

```bash
# MySQL
mysql -u root -p < sql/Mysql/create_database_mysql.sql
mysql -u root -p < sql/Mysql/create_table_mysql.sql

# PostgreSQL
psql -U postgres < sql/PostgresSql/create_database_postgres_sql.sql
psql -U postgres < sql/PostgresSql/create_table_postgres_sql.sql
```

### 3. 配置环境变量

```bash
export ALI_BAI_LIAN_API_KEY=your_dashscope_api_key
export TAVILY_API_KEY=your_tavily_api_key
export RERANK_API_KEY=your_rerank_api_key  # 可选
export ELASTICSEARCH_PASSWORD=your_elasticsearch_password
export NEO4J_PASSWORD=your_neo4j_password
```

### 4. 编译运行

```bash
# 编译整个项目
mvn clean install -DskipTests

# 运行对话服务
cd super-agent-business/super-agent-business-chat
mvn spring-boot:run
```

### 5. Docker 部署 (可选)

启动 Milvus 向量数据库：

```bash
docker-compose up -d
```

## 配置说明

主要配置文件位于 `super-agent-business/super-agent-business-chat/src/main/resources/application.yaml`

### AI 模型配置

```yaml
spring:
  ai:
    openai:
      base-url: https://dashscope.aliyuncs.com/compatible-mode/
      api-key: ${ALI_BAI_LIAN_API_KEY}
      chat:
        options:
          model: qwen-plus-latest
          temperature: 0.5
          maxTokens: 5000
```

### RAG 配置

```yaml
app:
  chat:
    rag:
      enabled: true
      rewrite-enabled: true
      vector-top-k: 8
      keyword-top-k: 8
      final-top-k: 5
```

### 工具配置

```yaml
app:
  tavily:
    enabled: true
    api-key: ${TAVILY_API_KEY}
    search-depth: advanced
    max-results: 5
```

## API 端点

服务启动后访问: `http://localhost:9082`

- 健康检查: `http://localhost:9082/actuator/health`
- Prometheus 指标: `http://localhost:9082/actuator/prometheus`

## 开发指南

### 代码规范

- 使用 Lombok 简化代码
- 遵循 Spring Boot 最佳实践
- 使用 MyBatis Plus 进行数据库操作

### 日志配置

```yaml
logging:
  level:
    org.springframework.ai: DEBUG
    com.alibaba.cloud.ai: DEBUG
    org.javaup.ai.chatagent: INFO
    org.javaup.ai.manage: INFO
```
