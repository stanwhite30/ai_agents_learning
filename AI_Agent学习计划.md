# AI Agent 学习与求职路线图

适合背景：已有 C++ / Python 编程基础，每个工作日 1-2 小时学习。

更新时间：2026-05-25

## 目标定位

建议你的第一目标不是“训练大模型研究员”，而是更容易落地就业的 **AI Agent / GenAI 应用工程师**：

- 用 Python 构建基于 LLM 的应用
- 搭建 RAG、工具调用、工作流、Agent 编排
- 把 Agent 接到数据库、API、文件、企业系统
- 做评测、监控、权限、安全、部署

你的 C++ 背景可以作为加分项：后续可切入高性能推理、模型服务、边缘部署、系统优化，但入门求职先用 Python 打开局面。

## 现在 AI Agent 需要的能力

### 1. LLM 应用基础

必须掌握：

- OpenAI / Anthropic / Gemini / DeepSeek 等模型 API 的调用方式
- Chat Completions / Responses / function calling / structured output
- Prompt 设计：角色、约束、上下文、少样本、输出格式
- Token、上下文窗口、成本、延迟、流式输出
- JSON Schema / Pydantic 约束输出

建议库：

- `openai`
- `anthropic`
- `pydantic`
- `httpx`
- `tenacity`

### 2. RAG 检索增强生成

这是大多数岗位都会问的基础能力。

必须掌握：

- 文档解析、清洗、切分 chunk
- embedding
- 向量检索、BM25、混合检索
- rerank
- 引用来源、避免幻觉
- 多轮问答中的上下文管理

建议库和工具：

- `llama-index`
- `langchain`
- `sentence-transformers`
- `chromadb`
- `qdrant-client`
- `faiss-cpu`
- `pgvector`
- `rank-bm25`

优先顺序：

1. 本地用 Chroma / FAISS 做 demo
2. 稍正式用 Qdrant / PostgreSQL + pgvector
3. 企业项目再考虑 Pinecone / Weaviate / Milvus

### 3. Agent 编排与工具调用

Agent 不是“让模型无限循环”，而是让模型在可控边界内调用工具完成任务。

必须掌握：

- tool/function calling
- planner-executor
- ReAct
- supervisor + worker
- 状态机 / 图式工作流
- human-in-the-loop
- 长任务的暂停、恢复、失败重试

建议库：

- `langgraph`：优先学，适合生产级状态图、持久化、人类审批
- `openai-agents`：适合 OpenAI 生态，工具、handoff、tracing 支持完整
- `crewai`：适合快速理解多角色协作概念
- `autogen`：适合多 Agent 对话和实验
- `pydantic-ai`：适合 Python 类型友好的轻量 Agent

学习优先级：

1. 工具调用
2. LangGraph
3. OpenAI Agents SDK
4. CrewAI / AutoGen 了解即可

### 4. MCP 与工具生态

MCP 正在成为 Agent 连接外部工具的通用协议。

必须掌握：

- MCP server / client 的基本结构
- tools、resources、prompts 的区别
- 如何把文件系统、数据库、浏览器、Git、企业 API 暴露给 Agent
- 工具权限、输入校验、危险操作审批

建议库：

- `mcp`
- `fastmcp`
- `fastapi`

### 5. 后端工程与部署

招聘不会只要 notebook demo，而是要能上线的系统。

必须掌握：

- FastAPI 服务
- REST API / WebSocket / SSE 流式响应
- PostgreSQL / Redis
- Docker
- 基本 Linux
- 异步任务队列
- 日志、异常处理、重试、限流

建议库：

- `fastapi`
- `uvicorn`
- `sqlalchemy`
- `alembic`
- `redis`
- `celery` 或 `rq`
- `docker`

### 6. 评测、观测与质量控制

这是区分“会调 API”和“能做工程”的关键。

必须掌握：

- 构建 golden dataset
- RAG 指标：context precision、context recall、faithfulness、answer relevancy
- Agent 指标：任务完成率、工具调用正确率、成本、延迟、失败原因
- tracing：看清楚每一步发生了什么
- A/B prompt、模型替换、回归测试

建议库和平台：

- `ragas`
- `deepeval`
- `langfuse`
- `arize-phoenix`
- `braintrust`
- OpenAI Agents tracing

### 7. 安全与可靠性

Agent 能调用工具，所以安全会被越来越重视。

必须掌握：

- prompt injection
- tool injection
- 权限最小化
- sandbox
- 人类审批
- 敏感信息脱敏
- 输出校验
- 超时、重试、fallback

### 8. 求职加分项

有余力再学：

- vLLM / TensorRT-LLM / llama.cpp
- LoRA / QLoRA 微调
- ONNX / Triton Inference Server
- 多模态：OCR、图像理解、语音转写
- 云平台：AWS / GCP / Azure

你的 C++ 基础可以在这些方向体现优势。

## 岗位技能画像

### AI Agent / GenAI 应用工程师

核心关键词：

- Python
- FastAPI
- LLM API
- RAG
- LangChain / LangGraph
- LlamaIndex
- Vector DB
- Agent workflow
- Function calling
- Evaluation
- Docker
- Cloud

作品集要求：

- 至少 2 个完整项目
- 有 README、架构图、演示视频或截图
- 有评测结果，不只是“能回答”
- 有部署方式

### RAG 工程师

核心关键词：

- 文档解析
- embedding
- chunking
- hybrid search
- reranking
- pgvector / Qdrant / Milvus
- RAGAS / DeepEval

作品集要求：

- 一个面向真实资料的知识库问答系统
- 能展示检索命中、引用来源、评测指标

### LLM 后端工程师

核心关键词：

- FastAPI
- PostgreSQL
- Redis
- Celery
- Docker
- streaming
- auth
- monitoring
- cost control

作品集要求：

- 一个可上线的 AI 服务，而不是脚本

## 6 个月学习计划

节奏：每周 5 天，每天 1-2 小时。周末可选复盘或做项目，不强制。

### 第 1 月：LLM API + Prompt + 后端基础

目标：能写一个稳定的 LLM 后端服务。

每周安排：

- 周一：模型 API 调用、流式输出
- 周二：prompt、structured output、Pydantic
- 周三：FastAPI 接口
- 周四：异常、重试、日志、成本统计
- 周五：小项目整合

项目：

- 做一个“命令行 + FastAPI 双入口”的 AI 助手
- 支持流式回答
- 支持 JSON 格式输出
- 支持保存对话历史

验收标准：

- 能解释 token、temperature、top_p、streaming
- 能写出一个 `/chat` API
- 能处理模型返回格式错误

### 第 2 月：RAG 基础

目标：能做一个文档问答系统。

每周安排：

- 周一：PDF / Markdown / 网页解析
- 周二：chunking 策略
- 周三：embedding + Chroma / FAISS
- 周四：检索 + prompt 拼接
- 周五：引用来源 + 简单评测

项目：

- 做一个“本地资料问答助手”
- 输入 PDF / Markdown
- 输出答案 + 引用片段 + 来源文件

验收标准：

- 能解释 chunk size / overlap 的影响
- 能解释向量检索为什么会错
- 能做 20 条问题的测试集

### 第 3 月：高级 RAG

目标：让 RAG 从 demo 变成更像真实项目。

每周安排：

- 周一：BM25
- 周二：混合检索
- 周三：rerank
- 周四：query rewrite / multi-query
- 周五：RAGAS / DeepEval

项目：

- 升级第 2 月项目
- 加入 hybrid search + rerank
- 输出评测报表

验收标准：

- 能比较 naive RAG、hybrid RAG、rerank RAG
- 能说明准确率、延迟、成本之间的取舍

### 第 4 月：Agent 与 LangGraph

目标：能做可控的多步骤 Agent。

每周安排：

- 周一：tool calling
- 周二：ReAct
- 周三：LangGraph state / node / edge
- 周四：human-in-the-loop
- 周五：checkpoint / resume

项目：

- 做一个“研究任务 Agent”
- 能搜索资料、整理结论、生成 Markdown 报告
- 关键步骤需要人工确认

验收标准：

- 能画出 Agent 状态图
- 能解释为什么生产环境更偏向显式 workflow，而不是无限自主循环

### 第 5 月：MCP + 生产化

目标：能把 Agent 接入真实工具。

每周安排：

- 周一：MCP 概念
- 周二：写一个 MCP server
- 周三：接数据库或本地文件工具
- 周四：权限、审批、输入校验
- 周五：Docker 部署

项目：

- 做一个“个人工作区 Agent”
- 能读取指定目录、查询 SQLite/PostgreSQL、生成报告
- 所有写操作必须审批

验收标准：

- 能解释 MCP tools/resources/prompts
- 能说明 Agent 工具权限边界

### 第 6 月：作品集 + 求职准备

目标：整理成能投简历的项目。

每周安排：

- 周一：重构项目结构
- 周二：补 README 和架构图
- 周三：补测试与评测
- 周四：录演示或写案例文章
- 周五：刷面试题和简历优化

最终作品集建议：

1. RAG 知识库问答系统
2. LangGraph 多步骤研究 Agent
3. MCP 工具型个人助手

简历表达模板：

- 构建基于 LangGraph 的多步骤 AI Agent，支持工具调用、人工审批、checkpoint 恢复和 tracing。
- 实现企业文档 RAG 系统，支持文档解析、向量检索、混合检索、rerank 和 RAGAS 评测。
- 使用 FastAPI、PostgreSQL、Redis、Docker 部署 LLM 应用，支持流式响应、异常重试和成本统计。

## 每周固定学习模板

工作日每天 1-2 小时：

- 10 分钟：复习昨天内容
- 40-70 分钟：学习一个小知识点
- 30-40 分钟：写代码
- 10 分钟：记录问题和总结

不要只看视频。每天必须有代码产出，哪怕只有一个小函数。

## 推荐学习顺序

第一优先级：

1. Python 工程化
2. FastAPI
3. LLM API
4. RAG
5. LangGraph
6. 评测与 tracing

第二优先级：

1. MCP
2. Docker
3. PostgreSQL + pgvector
4. Redis
5. 云部署

第三优先级：

1. CrewAI
2. AutoGen
3. 微调
4. 本地模型推理
5. C++ 推理优化

## 面试常见问题

- RAG 为什么会幻觉？怎么降低？
- chunk size 怎么选？
- embedding 模型怎么评估？
- 向量数据库和普通数据库有什么区别？
- LangGraph 和普通 Agent loop 有什么区别？
- 怎么设计 human-in-the-loop？
- 怎么限制 Agent 乱调用工具？
- 怎么做 LLM 应用评测？
- 怎么控制 token 成本和延迟？
- 如果模型返回非法 JSON 怎么办？

## 参考来源

- OpenAI Agents SDK 文档：https://platform.openai.com/docs/guides/agents-sdk/
- OpenAI Agents SDK tracing 文档：https://openai.github.io/openai-agents-python/tracing/
- LangGraph persistence 文档：https://langchain-5e9cc07a.mintlify.app/oss/python/langgraph/persistence
- LangGraph durable execution 文档：https://langchain-5e9cc07a.mintlify.app/oss/python/langgraph/durable-execution
- LlamaIndex 文档：https://docs.llamaindex.ai/
- LlamaIndex Agents 文档：https://docs.llamaindex.ai/en/stable/use_cases/agents/
- Ragas metrics 文档：https://docs.ragas.io/en/v0.2.2/concepts/metrics/available_metrics/
- RAGAS 论文：https://arxiv.org/abs/2309.15217
- 多 Agent 系统研究：https://arxiv.org/abs/2601.07136
