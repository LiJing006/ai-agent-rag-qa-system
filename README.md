# ai-agent-rag-qa-system  
 Python + FastAPI 为后端、以 LangChain + 向量数据库为核心、结合 Coze / Agent 工作流的企业知识库问答系统
# 企业级 AI Agent 知识库问答系统完成方案

> 1. 项目定位

本项目面向企业内部知识库问答场景，使用 Python 构建一套基于 RAG（Retrieval-Augmented Generation，检索增强生成）和 Agent 工作流的智能问答系统。

系统支持将企业文档上传到知识库，自动完成文档解析、文本切分、Embedding 向量化、向量数据库存储、语义检索、Prompt 组装与大模型问答生成。

项目重点不是“简单调用大模型 API”，而是体现完整的 AI 应用工程能力：

- Python 后端接口开发能力
- RAG 检索增强生成链路理解
- LangChain 工程化使用能力
- Coze / Agent 工作流设计能力
- 向量数据库与知识库管理能力
- Prompt 调优与问答效果优化能力
- 项目部署、README、接口文档和 GitHub 展示能力

---

## 2. 推荐架构

推荐架构：

```text
前端 / API 调试工具 / Coze 工作流
        ↓
FastAPI 后端服务
        ↓
RAG 服务层 / Agent 服务层
        ↓
LangChain / Embedding / Retriever
        ↓
FAISS 或 Chroma 向量库
        ↓
MySQL / SQLite 元数据存储
```

---

## 3. 技术栈规划

### 3.1 后端技术

| 模块 | 技术 |
|---|---|
| 主语言 | Python 3.10+ / Python 3.11 |
| Web 框架 | FastAPI |
| 接口服务 | Uvicorn |
| 参数校验 | Pydantic |
| 配置管理 | python-dotenv / pydantic-settings |
| 日志 | logging / loguru |
| 数据库 | MySQL 或 SQLite |
| ORM | SQLAlchemy / SQLModel |
| 文件处理 | pypdf、python-docx、markdown |
| 测试 | pytest |

### 3.2 AI 与 RAG 技术

| 模块 | 技术 |
|---|---|
| RAG 框架 | LangChain |
| 智能体编排 | Coze / LangChain Agent |
| 文档切分 | RecursiveCharacterTextSplitter |
| Embedding | bge-small-zh / bge-base-zh / OpenAI-compatible Embedding |
| 向量数据库 | FAISS / Chroma |
| 检索方式 | Top-K 语义检索 |
| Prompt 优化 | Prompt Template |
| 大模型接口 | OpenAI-compatible API / 通义千问 / DeepSeek / Kimi 等兼容接口 |

### 3.3 工程化技术

| 模块 | 技术 |
|---|---|
| 版本管理 | Git + GitHub |
| 容器化 | Docker |
| 接口文档 | FastAPI Swagger |
| 部署 | Linux + Docker / 本地演示 |
| 项目说明 | README.md + docs |
| 环境配置 | .env.example |

---

## 4. 项目最终效果

完成后项目应具备以下能力：

1. 用户可以上传 PDF、Word、Markdown、TXT 文档。
2. 系统自动解析文档内容。
3. 系统自动切分文本 chunk。
4. 系统调用 Embedding 模型生成向量。
5. 系统将向量数据存入 FAISS 或 Chroma。
6. 用户提问后，系统根据问题进行语义检索。
7. 系统从知识库中召回相关片段。
8. 系统将召回内容注入 Prompt。
9. 大模型根据上下文生成答案。
10. 返回答案、引用片段、来源文档、相似度分数。
11. 支持 Agent 工作流形式的问题处理。
12. 支持 API 调用，方便前端或 Coze 接入。
13. GitHub 中有完整 README、项目截图、接口示例和启动方式。

---

## 5. 项目核心功能模块

### 5.1 用户与基础接口模块

最低可不做完整用户系统，但需要保留清晰接口结构。

建议实现：

- 健康检查接口
- 知识库列表接口
- 文档上传接口
- 文档查询接口
- RAG 问答接口
- Agent 问答接口

接口示例：

```text
GET  /api/v1/health
POST /api/v1/documents/upload
GET  /api/v1/documents
POST /api/v1/chat/rag
POST /api/v1/agent/run
GET  /api/v1/knowledge-bases
```

---

### 5.2 文档解析模块

支持格式：

- PDF
- Word
- Markdown
- TXT

主要流程：

```text
上传文件
  ↓
保存到本地 storage 目录
  ↓
识别文件类型
  ↓
调用对应解析器
  ↓
提取纯文本内容
  ↓
写入 document 元数据表
```

建议类设计：

```text
DocumentParser
├── PdfParser
├── WordParser
├── MarkdownParser
└── TxtParser
```

---

### 5.3 文本切分模块

文本切分是 RAG 效果的关键点。

建议参数：

```text
chunk_size: 500 - 800
chunk_overlap: 80 - 150
top_k: 3 - 5
```

切分策略：

- 按段落优先
- 避免把标题和正文完全分开
- 避免 chunk 太短导致上下文不足
- 避免 chunk 太长导致检索不精准

简历和面试中可以这样表达：

> 通过调整 chunk size、chunk overlap 与 Top-K 参数，优化知识库召回效果，降低回答无关和上下文缺失问题。

---

### 5.4 向量化与向量库模块

推荐先使用 Chroma，容易保存和调试；如果想突出本地性能，可以使用 FAISS。

向量化流程：

```text
文本 chunk
  ↓
Embedding 模型
  ↓
向量表示
  ↓
写入向量数据库
  ↓
保存 chunk 与 document 的关联关系
```

向量库中建议保存：

- chunk_id
- document_id
- knowledge_base_id
- chunk_text
- source_file
- page_number
- vector
- created_at

---

### 5.5 RAG 问答模块

RAG 主流程：

```text
用户问题
  ↓
问题向量化
  ↓
向量库 Top-K 检索
  ↓
召回相关 chunk
  ↓
构造 Prompt
  ↓
调用大模型
  ↓
返回答案 + 引用来源
```

Prompt 模板建议：

```text
你是一个企业知识库问答助手。
请只根据【参考资料】回答用户问题。
如果参考资料中没有答案，请明确说明“当前知识库中没有找到相关依据”，不要编造内容。

【参考资料】
{context}

【用户问题】
{question}

【回答要求】
1. 回答要准确、简洁、结构清晰。
2. 如果涉及多个步骤，请分点说明。
3. 保留关键术语。
4. 不要输出与参考资料无关的内容。
```

---

### 5.6 Agent 工作流模块

Agent 不要写得太玄，要突出“任务拆解”和“工具调用”。

建议设计为：

```text
用户问题
  ↓
Intent Analyzer：判断问题类型
  ↓
Retriever Tool：知识库检索
  ↓
Answer Generator：答案生成
  ↓
Formatter：结构化输出
```

可以封装以下工具：

| 工具名 | 作用 |
|---|---|
| retrieve_knowledge | 从知识库检索相关片段 |
| summarize_context | 总结召回内容 |
| format_answer | 格式化答案 |
| fallback_answer | 无检索结果时拒答 |

Coze 工作流设计：

```text
开始节点
  ↓
用户问题输入
  ↓
知识库检索节点
  ↓
大模型总结节点
  ↓
结果格式化节点
  ↓
输出节点
```

简历中可以写：

> 基于 Coze 设计 Agent 工作流，将问题理解、知识库检索、信息总结和结果输出拆分为可配置步骤，提升复杂问题处理能力。

---

## 6. 推荐项目目录结构

```text
ai-agent-rag-qa-system/
├── README.md
├── .env.example
├── requirements.txt
├── docker-compose.yml
├── docs/
│   ├── 项目完成方案.md
│   ├── 接口文档.md
│   ├── RAG流程说明.md
│   └── 面试讲解稿.md
├── app/
│   ├── main.py
│   ├── core/
│   │   ├── config.py
│   │   ├── logger.py
│   │   └── exceptions.py
│   ├── api/
│   │   └── v1/
│   │       ├── health.py
│   │       ├── documents.py
│   │       ├── chat.py
│   │       └── agent.py
│   ├── schemas/
│   │   ├── document_schema.py
│   │   ├── chat_schema.py
│   │   └── response_schema.py
│   ├── models/
│   │   ├── document.py
│   │   ├── chunk.py
│   │   └── chat_message.py
│   ├── repositories/
│   │   ├── document_repository.py
│   │   └── chat_repository.py
│   ├── services/
│   │   ├── document_service.py
│   │   ├── embedding_service.py
│   │   ├── vector_store_service.py
│   │   ├── rag_service.py
│   │   └── agent_service.py
│   ├── parsers/
│   │   ├── base_parser.py
│   │   ├── pdf_parser.py
│   │   ├── word_parser.py
│   │   ├── markdown_parser.py
│   │   └── txt_parser.py
│   ├── prompts/
│   │   └── rag_prompt.py
│   └── utils/
│       ├── file_utils.py
│       └── text_utils.py
├── storage/
│   ├── uploads/
│   └── vector_db/
├── tests/
│   ├── test_document_parser.py
│   ├── test_rag_service.py
│   └── test_api.py
└── scripts/
    ├── init_db.py
    └── load_demo_docs.py
```

---

## 7. 数据库设计

### 7.1 document 表

| 字段 | 类型 | 说明 |
|---|---|---|
| id | int | 主键 |
| filename | varchar | 文件名 |
| file_type | varchar | 文件类型 |
| file_path | varchar | 文件路径 |
| knowledge_base_id | int | 所属知识库 |
| status | varchar | 解析状态 |
| created_at | datetime | 创建时间 |

### 7.2 document_chunk 表

| 字段 | 类型 | 说明 |
|---|---|---|
| id | int | 主键 |
| document_id | int | 文档 ID |
| chunk_index | int | 分块序号 |
| content | text | 分块内容 |
| vector_id | varchar | 向量库 ID |
| page_number | int | 页码 |
| created_at | datetime | 创建时间 |

### 7.3 chat_message 表

| 字段 | 类型 | 说明 |
|---|---|---|
| id | int | 主键 |
| session_id | varchar | 会话 ID |
| question | text | 用户问题 |
| answer | text | 模型回答 |
| references | json | 引用来源 |
| created_at | datetime | 创建时间 |

---

## 8. API 设计示例

### 8.1 文档上传

```http
POST /api/v1/documents/upload
Content-Type: multipart/form-data
```

请求参数：

```text
file: 上传文件
knowledge_base_id: 知识库 ID
```

响应示例：

```json
{
  "code": 200,
  "message": "文档上传并解析成功",
  "data": {
    "document_id": 1,
    "filename": "企业培训手册.pdf",
    "chunk_count": 36
  }
}
```

---

### 8.2 RAG 问答

```http
POST /api/v1/chat/rag
Content-Type: application/json
```

请求示例：

```json
{
  "question": "新员工入职需要完成哪些流程？",
  "knowledge_base_id": 1,
  "top_k": 5
}
```

响应示例：

```json
{
  "code": 200,
  "message": "success",
  "data": {
    "answer": "根据知识库资料，新员工入职需要完成资料提交、合同签署、账号开通、培训学习等流程。",
    "references": [
      {
        "document": "企业培训手册.pdf",
        "chunk": "新员工入职流程包括……",
        "score": 0.86
      }
    ]
  }
}
```

---

## 9. 开发阶段计划

### 阶段一：项目初始化

目标：搭好项目骨架，保证 FastAPI 可以启动。

任务：

- 创建 GitHub 仓库
- 初始化 FastAPI 项目
- 配置 requirements.txt
- 配置 .env.example
- 配置日志模块
- 编写 health check 接口
- 编写 README 初稿

验收标准：

- 本地执行 `uvicorn app.main:app --reload` 可以启动
- 浏览器打开 `/docs` 能看到 Swagger 页面
- `/api/v1/health` 返回 success

---

### 阶段二：文档上传与解析

目标：支持上传文档并解析为纯文本。

任务：

- 实现文件上传接口
- 实现 PDF 解析
- 实现 Word 解析
- 实现 TXT / Markdown 解析
- 保存文件元数据
- 解析失败返回清晰错误信息

验收标准：

- 上传 PDF 后可以提取文本
- 上传 Word 后可以提取文本
- 文档解析结果可以保存到数据库
- 解析异常不会导致服务崩溃

---

### 阶段三：文本切分与向量入库

目标：完成 RAG 的知识库构建部分。

任务：

- 使用 LangChain Text Splitter 切分文本
- 接入 Embedding 模型
- 接入 FAISS 或 Chroma
- 保存 chunk 与文档的映射关系
- 编写向量入库服务

验收标准：

- 文档上传后自动生成多个 chunk
- chunk 可以被向量化
- 向量数据可以持久化保存
- 可以根据问题检索出相关 chunk

---

### 阶段四：RAG 问答接口

目标：完成可用的知识库问答功能。

任务：

- 实现用户问题向量化
- 实现 Top-K 检索
- 编写 RAG Prompt 模板
- 调用大模型生成答案
- 返回答案和引用来源

验收标准：

- 用户提问后能返回基于文档的答案
- 返回结果中包含引用片段
- 无相关内容时能够拒答，不胡编
- 同一问题多次测试结果基本稳定

---

### 阶段五：Agent 工作流

目标：实现基础 Agent 化处理能力。

任务：

- 定义知识库检索工具 retrieve_knowledge
- 定义答案总结工具 summarize_context
- 定义格式化输出工具 format_answer
- 使用 LangChain Agent 或 Coze 工作流编排
- 编写 Agent 问答接口

验收标准：

- Agent 可以完成“检索 - 总结 - 输出”的多步骤流程
- Coze 工作流可以调用后端接口
- 复杂问题回答比单轮 RAG 更清晰

---

### 阶段六：测试与优化

目标：让项目达到 GitHub 展示和面试演示标准。

任务：

- 准备 3 - 5 份演示文档
- 准备 20 个测试问题
- 测试命中率、回答准确率、拒答能力
- 调整 chunk_size、overlap、top_k
- 优化 Prompt
- 补充异常处理和日志

验收标准：

- README 中有完整启动流程
- 项目有截图或演示 GIF
- 常见问题能回答准确
- 无依据问题能明确拒答
- 面试时可以现场演示

---

### 阶段七：GitHub 完成度包装

目标：让项目看起来像一个完整工程，而不是课堂 Demo。

任务：

- 完善 README.md
- 增加 docs 文档
- 增加 .env.example
- 增加接口示例
- 增加项目架构图
- 增加 Demo 截图
- 增加测试数据说明
- 增加部署说明

GitHub 首页建议包含：

```text
项目简介
技术栈
核心功能
系统架构图
RAG 流程图
项目目录结构
快速启动
接口示例
演示截图
常见问题
后续优化方向
```

---

## 10. README 推荐结构

```markdown
# 企业级 AI Agent 知识库问答系统

## 项目简介

## 技术栈

## 核心功能

## 系统架构

## RAG 工作流程

## 项目目录

## 快速启动

## 环境变量配置

## API 接口示例

## 演示截图

## 测试问题示例

## 项目亮点

## 后续优化方向
```

---

## 11. 项目亮点设计

为了让项目更适合写进简历，需要突出以下亮点：

### 11.1 工程闭环

不是只写脚本，而是完整后端服务：

```text
FastAPI 接口
数据库
文档解析
向量库
RAG 服务
Agent 工作流
日志
测试
部署
```

### 11.2 RAG 原理理解

必须能解释：

- 为什么需要文档切分
- chunk size 为什么影响效果
- Embedding 是什么
- 向量检索和关键词检索有什么区别
- Top-K 召回是什么
- 为什么要返回引用来源
- 如何降低大模型幻觉

### 11.3 Agent 能力

重点不是“智能体很智能”，而是：

- 任务拆解
- 工具调用
- 流程编排
- 输出格式控制
- 失败兜底

### 11.4 可部署能力

体现为：

- FastAPI Swagger
- Dockerfile
- docker-compose.yml
- .env.example
- README 启动说明

---

## 12. 推荐测试数据

可以准备以下演示文档：

1. 企业员工手册
2. 学校规章制度
3. 产品说明书
4. 招生咨询 FAQ
5. 培训课程资料

建议不要使用敏感真实企业资料，可以自己编写或使用公开示例文档。

测试问题示例：

```text
1. 新员工入职需要准备哪些材料？
2. 请总结员工请假流程。
3. 产品售后流程是什么？
4. 如果文档中没有这个内容，系统会怎么回答？
5. 请用三点总结培训手册的核心内容。
```

---

## 13. 面试讲解思路

面试官问“你这个项目怎么做的？”可以按这个顺序讲：

```text
第一，我做的是一个企业知识库问答系统，核心是 RAG。
第二，用户上传文档后，系统会解析文档，并用 LangChain 做文本切分。
第三，切分后的文本会通过 Embedding 模型转成向量，存进 Chroma 或 FAISS。
第四，用户提问时，系统会先做语义检索，召回最相关的 Top-K 文档片段。
第五，我把召回内容和用户问题一起组装进 Prompt，再调用大模型生成答案。
第六，为了减少模型幻觉，我要求模型只基于参考资料回答，并返回引用来源。
第七，我还用 Coze / Agent 工作流把问题理解、知识库检索、答案总结拆成多个步骤，提高复杂问题处理能力。
```

---

## 14. 面试高频问题与回答要点

### 14.1 什么是 RAG？

RAG 是检索增强生成，核心思路是先从知识库中检索相关资料，再把资料作为上下文交给大模型生成答案。这样可以让模型回答私有知识，并减少幻觉。

### 14.2 为什么要切分 chunk？

因为文档太长，不能直接放进 Prompt；而且向量检索是以文本片段为单位进行的。chunk 太短会丢上下文，chunk 太长会影响检索精度，所以需要调 chunk size 和 overlap。

### 14.3 Embedding 是什么？

Embedding 是把文本转换成向量表示，使语义相近的文本在向量空间中距离更近。这样用户的问题可以和知识库文本做相似度计算。

### 14.4 FAISS 和 Chroma 有什么区别？

FAISS 更偏向高性能本地向量检索；Chroma 更适合快速开发，带有较方便的持久化和元数据管理能力。项目初期可以用 Chroma，后续可替换 FAISS 或 Milvus。

### 14.5 怎么降低大模型幻觉？

可以从四个方面做：

1. Prompt 中限制模型只基于参考资料回答。
2. 返回引用来源，让答案可追溯。
3. 设置无结果拒答逻辑。
4. 优化检索质量，提高召回内容相关性。

---

## 15. 简历对应写法

项目名称：

> 企业级 AI Agent 知识库问答系统

技术栈：

> Python、FastAPI、LangChain、Coze、RAG、Embedding、FAISS/Chroma、MySQL

简历描述：

```text
面向企业内部文档检索与智能问答场景，搭建基于 RAG 的知识库问答流程，覆盖文档解析、文本切分、向量化入库、语义检索与大模型生成。
```

职责描述：

```text
1. 使用 LangChain 组织 Document Loader、Text Splitter、Embedding 与 Retriever 链路，支持 Top-K 召回，并围绕 chunk size、overlap 与 Prompt 模板优化回答相关性。
2. 使用 FAISS / Chroma 构建本地向量库，支持 PDF、Word、Markdown 等资料统一入库，返回答案、引用片段与检索来源，降低模型无依据回答的概率。
3. 基于 FastAPI 封装问答接口，设计请求参数、响应结构与异常处理逻辑，便于前端页面或 Coze 工作流调用。
4. 基于 Coze 设计 Agent 工作流，将问题理解、知识库检索、信息总结、结果输出拆分为可配置步骤，提升复杂问题处理能力。
```

---

## 16. 项目完成优先级

### 必须完成

- FastAPI 项目启动
- 文档上传
- PDF / TXT 解析
- 文本切分
- 向量化
- 向量库检索
- RAG 问答接口
- 返回引用来源
- README

### 建议完成

- Word / Markdown 解析
- MySQL 元数据存储
- Coze 工作流调用
- Docker 部署
- 测试问题集
- 演示截图

### 有时间再做

- 用户登录
- 多知识库权限
- Redis 缓存
- Rerank 重排序
- Hybrid Search
- 前端页面
- 流式输出

---

## 17. 可直接给 Codex 的开发提示词

```text
你是一个资深 Python 后端工程师和 AI 应用工程师，请帮我实现一个“企业级 AI Agent 知识库问答系统”。

项目定位：
- Python 开发实习生 / AI 应用开发实习生展示项目
- 技术栈：Python、FastAPI、LangChain、Chroma 或 FAISS、MySQL 或 SQLite、Coze 工作流预留接口
- 核心能力：文档解析、文本切分、Embedding 向量化、向量库检索、RAG 问答、Agent 工作流、引用来源返回

请按照下面结构生成项目：

ai-agent-rag-qa-system/
├── README.md
├── .env.example
├── requirements.txt
├── docker-compose.yml
├── docs/
├── app/
│   ├── main.py
│   ├── core/
│   ├── api/v1/
│   ├── schemas/
│   ├── models/
│   ├── repositories/
│   ├── services/
│   ├── parsers/
│   ├── prompts/
│   └── utils/
├── storage/
├── tests/
└── scripts/

开发要求：
1. FastAPI 项目必须可以启动，提供 /api/v1/health 接口。
2. 实现文档上传接口，支持 PDF、TXT、Markdown，Word 可预留。
3. 实现文档解析、文本切分、Embedding、向量库入库流程。
4. 实现 /api/v1/chat/rag 接口，输入 question 和 knowledge_base_id，返回 answer 和 references。
5. Prompt 必须要求模型只基于参考资料回答，无相关资料时明确拒答。
6. 代码要模块化，不要把所有逻辑写在 main.py。
7. README 必须包含项目简介、技术栈、目录结构、启动方式、接口示例、RAG 流程说明。
8. 增加 .env.example，不要在代码中写死 API Key。
9. 增加基础异常处理和日志。
10. 保证项目适合上传 GitHub，并能作为简历项目展示。
```

---

## 18. 最终验收清单

项目完成前逐项检查：

- [ ] GitHub 仓库已创建
- [ ] README 完整
- [ ] FastAPI 服务可启动
- [ ] Swagger 页面可访问
- [ ] 文档可以上传
- [ ] 文档可以解析
- [ ] 文本可以切分
- [ ] 向量库可以持久化
- [ ] 问题可以检索相关片段
- [ ] RAG 问答接口可用
- [ ] 答案包含引用来源
- [ ] 无依据问题可以拒答
- [ ] Coze / Agent 工作流有说明或截图
- [ ] 有测试文档
- [ ] 有测试问题集
- [ ] 有演示截图
- [ ] 有 .env.example
- [ ] 没有泄露 API Key
- [ ] 简历中的项目描述与 GitHub 项目一致

---

## 19. 项目一句话总结

这是一个以 Python + FastAPI 为后端、以 LangChain + 向量数据库为核心、结合 Coze / Agent 工作流的企业知识库问答系统，能够体现 AI 应用开发、RAG 工程化、接口服务化和项目落地能力。
