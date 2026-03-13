## 项目简介
感谢鱼皮提供的学习教程以及源码
`yu-ai-agent` 是一个基于 **Spring Boot 3** 和 **Spring AI / LangChain4j** 的 AI 智能体应用平台，配合前端 `yu-ai-agent-frontend`（Vue3）实现完整的 Web 交互。

项目内置多个示例智能体及工具，包括：

- **AI 恋爱大师**：基于 RAG（检索增强生成）的情感问答助手，内置恋爱相关知识文档
- **AI 超级智能体（YuManus / ToolCallAgent 等）**：支持多工具调用的通用问答与任务助手
- **工具集合**：终端操作、文件操作、网页爬取、PDF 生成、资源下载等
- **MCP 客户端与扩展服务**：集成 Spring AI MCP Client，并提供 `yu-image-search-mcp-server` 图像搜索 MCP 服务示例

适合用来学习和实践 Spring AI、LangChain4j、RAG、工具调用、MCP 等 AI 应用开发能力。

## 技术栈

- **后端框架**
  - Spring Boot 3 (`spring-boot-starter-web`)
  - Java 21
  - Lombok

- **AI 能力**
  - Spring AI（Ollama、Markdown Document Reader、PGVector Store、MCP Client、Advisors 等）
  - Spring AI Alibaba & `dashscope-sdk-java`（阿里云百炼 / 灵积大模型）
  - LangChain4j DashScope 集成

- **向量存储 & 数据库**
  - PostgreSQL
  - PGVector / `spring-ai-pgvector-store`
  - Spring JDBC

- **工具与基础库**
  - Jsoup（HTML 解析 / 网页爬取）
  - iText（PDF 生成）
  - Hutool 工具库
  - Kryo（会话记忆序列化持久化）

- **接口文档 / 运维**
  - Knife4j OpenAPI 3（接口文档）

- **前端（子项目 `yu-ai-agent-frontend`）**
  - Vue 3 + Vite
  - Vue Router
  - Axios
  - SSE（Server-Sent Events）用于流式对话

- **MCP 子项目 `yu-image-search-mcp-server`**
  - Spring Boot
  - Spring AI MCP Server

## 项目结构（简要）

- `src/main/java/com/yupi/yuaiagent`：后端主工程
  - `agent`：智能体相关（如 `YuManus`、`ToolCallAgent`、`ReActAgent` 等）
  - `tools`：各种工具类（终端、文件、网页爬取、PDF、资源下载、搜索等）
  - `rag`：RAG 相关配置与组件（向量存储、文档加载、查询增强等）
  - `app`：业务应用（如 `LoveApp`）
  - `controller`：对外 REST 接口（如 `AiController`、`HealthController`）
  - `chatmemory`：会话记忆实现
- `src/main/resources`：配置与文档
  - `application*.yml`：环境配置
  - `document/恋爱常见问题和回答-*.md`：恋爱知识文档
  - `mcp-servers.json`：MCP 服务器配置
- `yu-ai-agent-frontend/`：前端项目（AI 恋爱大师 & AI 超级智能体页面）
- `yu-image-search-mcp-server/`：图像搜索 MCP 服务示例

## 环境要求

- JDK 21+
- Maven 3.8+
- PostgreSQL（如使用 PGVector 向量存储）
- Node.js 16+、npm 7+（如需要启动前端 `yu-ai-agent-frontend`）

## 快速开始（后端）

在项目根目录执行：

```bash
mvn spring-boot:run
```

服务默认在 `http://localhost:8123` 启动，前端通过接口（如 `/api/ai/love_app/chat/sse`、`/api/ai/manus/chat`）进行调用。

更多前端使用说明可参考 `yu-ai-agent-frontend/README.md`。
