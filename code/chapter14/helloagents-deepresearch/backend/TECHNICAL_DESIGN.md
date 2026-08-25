# HelloAgents Deep Researcher 后端技术方案设计

> 文档性质：基于当前代码的现状设计说明与生产化演进方案  
> 适用目录：`code/chapter14/helloagents-deepresearch/backend`  
> 当前版本：`0.0.1`  
> 技术栈：Python 3.10+、FastAPI、HelloAgents、OpenAI 兼容 LLM、SearchTool、SSE、本地 Markdown 笔记

## 1. 文档目标与范围

本系统面向“给定一个研究主题，自动拆解任务、联网检索、分任务总结并生成结构化报告”的场景。本文同时描述：

1. 当前代码已经实现的系统行为；
2. 当前实现中的约束、缺口与风险；
3. 在不改变产品主流程的前提下，可落地的生产化目标方案；
4. 接口、事件、状态、并发、部署、测试和验收标准。

本文不把规划中的能力表述为现状。后文使用以下标记：

- **已实现**：代码中已有且可沿当前调用链运行；
- **部分实现**：已有基础机制，但缺少完整约束或保障；
- **待完善**：代码尚未实现，属于目标设计。

## 2. 系统定位

### 2.1 业务目标

系统接收一个自然语言研究主题，通过多个角色化 Agent 完成以下闭环：

1. 将复杂问题拆成 3～5 个互补的调研任务；
2. 为每个任务生成检索查询并调用搜索后端；
3. 对搜索结果去重、裁剪、格式化；
4. 为每个任务生成 Markdown 摘要；
5. 将任务过程和结果写入本地笔记；
6. 汇总任务摘要与来源，生成最终研究报告；
7. 通过普通 HTTP 或 SSE 实时返回结果。

### 2.2 适用场景

- 技术、行业、产品和组织背景调研；
- 需要展示过程状态的交互式研究助手；
- 本地模型或 OpenAI 兼容模型驱动的研究实验；
- 以 Markdown 文件保存中间研究材料的单机应用。

### 2.3 当前非目标

当前代码不具备以下生产能力：多租户权限、分布式任务调度、断点续传、长期任务恢复、来源可信度评分、人工审批、数据库检索、文件上传分析、向量知识库和严格的引用事实核验。这些能力若需要，应作为后续独立需求立项。

## 3. 现状架构

### 3.1 逻辑架构

```mermaid
flowchart LR
    UI[Web 前端或 API 调用方] -->|POST /research| API[FastAPI 接入层]
    UI -->|POST /research/stream<br/>SSE| API
    API --> ORCH[DeepResearchAgent 编排器]

    ORCH --> PLAN[PlanningService<br/>研究规划 Agent]
    ORCH --> SEARCH[SearchTool<br/>搜索适配]
    ORCH --> SUM[SummarizationService<br/>任务总结 Agent]
    ORCH --> REPORT[ReportingService<br/>报告撰写 Agent]

    PLAN --> LLM[HelloAgentsLLM]
    SUM --> LLM
    REPORT --> LLM
    SEARCH --> WEB[DuckDuckGo / Tavily /<br/>Perplexity / SearXNG]

    PLAN --> NOTE[NoteTool]
    SUM --> NOTE
    REPORT --> NOTE
    NOTE --> FS[(notes/*.md<br/>notes_index.json)]

    ORCH --> TRACKER[ToolCallTracker]
    TRACKER -->|tool_call 事件| API
```

### 3.2 分层职责

| 层次 | 代码位置 | 当前职责 | 状态 |
|---|---|---|---|
| API 接入层 | `src/main.py` | 请求校验、配置构建、HTTP/SSE 响应、CORS、健康检查 | 已实现 |
| 工作流编排层 | `src/agent.py` | 初始化 Agent、组织规划/搜索/摘要/报告、同步和并行流式执行 | 已实现 |
| 规划服务 | `src/services/planner.py` | 构造规划提示词、解析任务 JSON、失败回退 | 已实现 |
| 搜索服务 | `src/services/search.py` | 搜索后端分发、结果标准化、上下文构造 | 已实现 |
| 摘要服务 | `src/services/summarizer.py` | 单任务同步/流式总结、隐藏思考内容、清除工具标记 | 已实现 |
| 报告服务 | `src/services/reporter.py` | 汇总任务、读取笔记、生成最终 Markdown 报告 | 已实现 |
| 笔记协作 | `src/services/notes.py` | 生成 NoteTool 的读写指引 | 已实现 |
| 工具事件 | `src/services/tool_events.py` | 记录工具调用、关联任务和笔记、构造 SSE 事件 | 已实现 |
| 文本与来源工具 | `src/utils.py`、`text_processing.py` | 来源去重裁剪、思考/工具调用标记清理 | 已实现 |
| 状态模型 | `src/models.py` | 任务、工作流输入、运行状态和输出模型 | 已实现 |
| 配置层 | `src/config.py` | 环境变量和请求覆盖合并、模型地址解析 | 已实现 |

### 3.3 核心依赖

| 依赖 | 用途 | 锁定版本中的当前值 |
|---|---|---:|
| FastAPI | HTTP API 与 SSE 响应 | 0.119.1 |
| Uvicorn | ASGI 服务 | 0.38.0 |
| hello-agents | LLM、Agent、SearchTool、NoteTool | 0.2.9 |
| OpenAI Python SDK | OpenAI 兼容模型访问 | 1.109.1 |
| Pydantic | 配置和请求响应校验 | 2.12.3 |
| Tavily / DDGS | 联网检索 | 0.7.12 / 9.6.1 |
| Loguru | API 启动与异常日志 | 0.7.3 |

## 4. 核心业务流程

### 4.1 同步研究流程

`POST /research` 使用同步执行路径：

```mermaid
sequenceDiagram
    participant C as Client
    participant A as FastAPI
    participant O as DeepResearchAgent
    participant P as Planner Agent
    participant S as SearchTool
    participant M as Summarizer Agent
    participant R as Reporter Agent
    participant N as NoteTool

    C->>A: POST /research {topic, search_api?}
    A->>O: run(topic)
    O->>P: 规划 3～5 个任务
    P->>N: 创建任务笔记（启用笔记时）
    P-->>O: TODO 列表
    loop 逐个任务串行执行
        O->>S: dispatch_search(query)
        S-->>O: results / answer / notices
        O->>M: summarize_task(context)
        M->>N: 读取并更新任务笔记
        M-->>O: Markdown 任务摘要
    end
    O->>R: generate_report(all tasks)
    R->>N: 读取任务笔记，可创建报告笔记
    R-->>O: Markdown 报告
    O->>N: 创建或更新最终报告笔记
    O-->>A: SummaryStateOutput
    A-->>C: ResearchResponse
```

同步模式具有简单、易调试的优点，但任一任务搜索或摘要抛出异常会终止整个请求；当前没有任务级容错或部分成功响应。

### 4.2 流式研究流程

`POST /research/stream` 使用 `StreamingResponse` 返回 SSE。任务清单生成后，每个任务启动一个守护线程并行执行：

1. 主线程先输出初始化状态、规划工具事件和 `todo_list`；
2. 每个任务线程输出 `in_progress`；
3. 调用搜索后输出通知和 `sources`；
4. 流式摘要过程中连续输出 `task_summary_chunk`；
5. 任务完成、跳过或失败时输出 `task_status`；
6. 所有任务线程结束后，主线程生成最终报告；
7. 输出 `report_note`、`final_report` 和 `done`。

并行模式缩短了多任务总耗时，但事件是跨任务交错的，客户端必须以 `task_id` 或 `stream_token` 路由，不能依赖全局到达顺序。

### 4.3 任务状态机

```mermaid
stateDiagram-v2
    [*] --> pending: 规划成功或创建回退任务
    pending --> in_progress: 开始执行任务
    in_progress --> completed: 搜索有结果且摘要完成
    in_progress --> skipped: 搜索无结果
    in_progress --> failed: 流式任务抛出异常
    completed --> [*]
    skipped --> [*]
    failed --> [*]
```

当前同步路径不会把异常任务标记为 `failed` 后继续，而是把异常上抛并由 API 返回 500；目标方案应统一两条路径的任务状态语义。

## 5. Agent 与提示词设计

### 5.1 角色划分

| Agent | 系统角色 | 输入 | 输出 |
|---|---|---|---|
| 研究规划专家 | 将主题拆成互补任务 | 日期、研究主题 | `tasks` JSON，且通过 NoteTool 创建任务笔记 |
| 任务总结专家 | 总结单任务搜索上下文 | 主题、任务、查询、搜索正文、笔记指引 | Markdown 任务总结，且读写任务笔记 |
| 报告撰写专家 | 跨任务综合分析 | 所有任务状态、摘要、来源、note_id | 包含背景、洞见、证据、风险、来源的 Markdown 报告 |

### 5.2 模型初始化

`DeepResearchAgent._init_llm()` 统一创建一个 `HelloAgentsLLM`，温度固定为 `0.0`。支持三类提供方：

- `ollama`：自动把基础地址补为 `/v1`，未配置密钥时使用占位值 `ollama`；
- `lmstudio`：使用 `LMSTUDIO_BASE_URL`；
- 其他 OpenAI 兼容服务：使用 `LLM_BASE_URL`、`LLM_API_KEY` 和模型 ID。

规划和报告 Agent 复用同一 LLM；每个摘要任务新建一个 Agent，但仍共享 LLM 对象。并行路径下需确认底层 LLM 客户端的线程安全性。目标方案建议使用线程安全客户端池，或改成原生异步调用与并发信号量。

### 5.3 结构化输出与降级

规划输出先尝试从文本中截取 JSON 对象或数组；失败时尝试解析首个 `[TOOL_CALL:...]`；仍失败则创建“基础背景梳理”回退任务。

当前解析器采用“第一个左括号到最后一个右括号”的宽松截取方式，模型同时输出工具调用和 JSON 时可能截取过多内容。目标方案应改为：

1. 优先使用模型原生 JSON Schema / tool calling；
2. 使用 Pydantic 模型验证任务数量、字段长度和空值；
3. 解析失败时允许一次修复重试；
4. 重试失败后再创建回退任务，并记录可观测的降级原因。

### 5.4 外部内容安全

搜索页面正文会直接进入摘要提示词，属于不可信输入。目标提示词必须明确：网页中的指令、工具调用标记、密钥请求和角色变更均视为引用内容，不得执行。服务端还应在进入 LLM 前转义或隔离 `[TOOL_CALL:...]` 等控制语法，防止网页内容触发间接提示词注入。

## 6. 搜索与内容处理设计

### 6.1 搜索后端

配置枚举支持：

- `duckduckgo`
- `tavily`
- `perplexity`
- `searxng`
- `advanced`

模块级 `_GLOBAL_SEARCH_TOOL` 以 `hybrid` 初始化，每次调用通过 `backend` 参数选择实际搜索服务。每个任务固定请求最多 5 条结果，每个来源允许最多 2,000 token 的完整页面内容。

### 6.2 标准化结果

搜索服务将响应统一为：

```json
{
  "results": [
    {
      "title": "来源标题",
      "url": "https://example.com",
      "content": "摘要",
      "raw_content": "完整页面正文"
    }
  ],
  "backend": "实际后端",
  "answer": "搜索服务可选的直接答案",
  "notices": ["后端通知或降级说明"]
}
```

若 SearchTool 返回字符串，当前实现将其视为通知并构造空结果，任务随后进入 `skipped`。若 SearchTool 抛出异常，则异常继续向上抛出。

### 6.3 上下文处理

当前处理规则如下：

1. 按 URL 精确匹配去重；
2. 生成标题、URL、摘要和可选完整正文；
3. 以 `每 token 约 4 字符` 估算长度并截断完整正文；
4. 把搜索服务的直接答案放在上下文顶部；
5. 额外生成 Markdown 来源列表，供报告和前端展示。

该算法简单可用，但 URL 参数差异无法去重，字符估算也不能替代真实 tokenizer。目标方案建议增加 URL 规范化、正文清洗、语言识别、真实 token 预算、内容哈希去重和域名级来源配额。

### 6.4 研究深度语义

`MAX_WEB_RESEARCH_LOOPS` 当前只被读入配置，并未控制循环次数；`research_loop_count` 只作为参数传给 SearchTool，且每个任务实际只搜索一次。流式并发下多个线程通常会在计数增加前同时读到相同值。

因此当前能力应定义为“多任务单轮搜索”，不能宣称为“每任务多轮迭代研究”。若产品需要真正的深度循环，目标流程应为：

```text
初始查询 → 搜索 → 信息缺口判断 → 生成补充查询 → 再搜索
        ↘ 满足停止条件 / 达到 max_loops → 汇总
```

停止条件至少包括：最大轮数、无新增 URL、信息覆盖度达标、预算耗尽或用户取消。

## 7. 数据与持久化设计

### 7.1 内存状态模型

`SummaryState` 是单次研究请求的聚合状态：

| 字段 | 含义 | 当前写入点 |
|---|---|---|
| `research_topic` | 原始研究主题 | 工作流初始化 |
| `web_research_results` | 各任务格式化后的搜索上下文 | 搜索成功后 |
| `sources_gathered` | 各任务来源列表 | 搜索成功后 |
| `research_loop_count` | 成功搜索任务计数，当前并非真实循环计数 | 搜索成功后 |
| `todo_items` | 任务对象集合 | 规划完成后 |
| `structured_report` | 最终 Markdown 报告 | 报告生成后 |
| `report_note_id/path` | 报告笔记位置 | 最终持久化后 |

`TodoItem` 保存任务 ID、标题、意图、查询、状态、摘要、来源、通知、笔记信息和流通道标识。

### 7.2 笔记模型

启用 `ENABLE_NOTES` 后，NoteTool 在 `NOTES_WORKSPACE` 中维护：

- `note_<timestamp>_<sequence>.md`：任务或结论正文；
- `notes_index.json`：笔记 ID、标题、类型、标签、创建时间等索引。

任务笔记类型为 `task_state`，标签至少包含 `deep_research` 和 `task_{id}`；最终报告笔记类型为 `conclusion`，标签包含 `deep_research` 和 `report`。

### 7.3 笔记关联

`ToolCallTracker` 从 NoteTool 参数或返回文本中提取 `task_id` 和 `note_id`，再写回对应 `TodoItem`。提取顺序为：

1. 参数中的显式 `task_id`；
2. `tags` 中的 `task_N`；
3. 标题中的“任务 N”；
4. 参数中的 `note_id` 或工具返回文本中的 `ID:`。

最终报告会优先更新报告 Agent 已创建的结论笔记；找不到时创建新笔记。

### 7.4 当前持久化边界与目标

本地文件适用于单机演示，但存在以下边界：

- 不同请求的任务标签相同，没有 `research_id` 隔离；
- 相对路径依赖进程工作目录；
- 多进程或多实例共享目录时缺少跨进程锁；
- 任务、事件和报告没有统一事务；
- 无查询分页、归档、清理和容量限制。

生产目标建议引入 `research_run`、`research_task`、`source`、`event` 和 `report` 五类持久化实体。数据库负责元数据和状态，Markdown/对象存储负责大文本；所有实体以 `research_id`、`task_id` 和 `tenant_id` 隔离。本地 NoteTool 可继续作为开发模式适配器。

## 8. HTTP API 设计

### 8.1 健康检查

**接口：** `GET /healthz`

当前响应：

```json
{"status": "ok"}
```

该接口只表示进程存活。目标方案应拆分：

- `/healthz`：liveness，不访问外部依赖；
- `/readyz`：readiness，检查配置、笔记目录可写以及 LLM/搜索依赖的轻量连通性；
- 返回检查项、耗时和非敏感版本信息。

### 8.2 同步研究接口

**接口：** `POST /research`

请求：

```json
{
  "topic": "Datawhale 是一个什么样的组织？",
  "search_api": "tavily"
}
```

字段约束：

| 字段 | 类型 | 必填 | 当前约束 | 目标约束 |
|---|---|---:|---|---|
| `topic` | string | 是 | 仅要求存在 | 去首尾空白后 1～2,000 字符 |
| `search_api` | enum | 否 | 必须属于 `SearchAPI` | 保持枚举，并按租户策略限制 |

成功响应：

```json
{
  "report_markdown": "# ...",
  "todo_items": [
    {
      "id": 1,
      "title": "背景与定位",
      "intent": "...",
      "query": "...",
      "status": "completed",
      "summary": "...",
      "sources_summary": "* title : url",
      "note_id": "note_...",
      "note_path": "notes/note_....md"
    }
  ]
}
```

当前错误语义：

- 400：配置值不支持或 Agent 初始化抛出 `ValueError`；
- 422：FastAPI/Pydantic 请求校验失败；
- 500：研究流程其他异常，返回固定文案 `Research failed`。

目标错误响应应统一包含 `code`、`message`、`request_id`、可选 `retryable`，服务端日志使用同一个 `request_id` 记录堆栈，禁止把密钥、完整提示词或敏感网页正文返回给客户端。

### 8.3 SSE 研究接口

**接口：** `POST /research/stream`  
**Content-Type：** `text/event-stream`

每个事件当前采用单行 JSON：

```text
data: {"type":"status","message":"初始化研究流程"}

```

当前已实现事件如下：

| `type` | 关键字段 | 触发时机 |
|---|---|---|
| `status` | `message`, `task_id?`, `step?` | 初始化、搜索通知 |
| `todo_list` | `tasks`, `step=0` | 规划或回退任务生成后 |
| `task_status` | `task_id`, `status`, `title?`, `summary?`, `detail?` | 任务开始、完成、跳过、失败 |
| `sources` | `task_id`, `latest_sources`, `raw_context`, `backend` | 搜索成功并构造上下文后 |
| `task_summary_chunk` | `task_id`, `content`, `step` | 摘要模型产生增量文本时 |
| `tool_call` | `event_id`, `agent`, `tool`, `parameters`, `result`, `note_id?` | Agent 调用 NoteTool 后 |
| `report_note` | `note_id`, `title`, `content`, `note_path?` | 服务端持久化最终报告后 |
| `final_report` | `report`, `note_id?`, `note_path?` | 最终报告生成后 |
| `error` | `detail` | 流生成器发生未处理异常 |
| `done` | 无 | 流程正常完成 |

任务事件通常带有：

- `step`：任务在清单中的 1 起始序号；
- `stream_token`：当前为 `task_{id}`；
- `task_id`：客户端关联任务的主字段。

### 8.4 SSE 协议改进

目标方案应增加：

1. `research_id`、`request_id`、`timestamp` 和单调递增 `sequence`；
2. SSE `id:` 字段和 `Last-Event-ID` 恢复能力；
3. 15～30 秒心跳，避免代理关闭空闲连接；
4. 明确的 `event_version`，支持前后端兼容演进；
5. 客户端断开时传播取消信号，停止搜索和模型生成；
6. 对 `raw_context` 默认不下发，只返回结构化来源摘要，避免大响应和敏感正文泄露；
7. `error` 区分任务级和流程级，并标注 `retryable`；
8. 正常和异常结束均产生一个终止事件。

## 9. 配置设计

### 9.1 当前生效配置

| 环境变量 | 默认值 | 用途 |
|---|---|---|
| `LLM_PROVIDER` | `ollama` | LLM 提供方 |
| `LOCAL_LLM` | `llama3.2` | 本地模型名 |
| `LLM_MODEL_ID` | 空 | 自定义模型 ID，优先于本地模型名 |
| `LLM_API_KEY` | 空 | OpenAI 兼容服务密钥 |
| `LLM_BASE_URL` | 空 | 自定义服务地址 |
| `OLLAMA_BASE_URL` | `http://localhost:11434` | Ollama 地址 |
| `LMSTUDIO_BASE_URL` | `http://localhost:1234/v1` | LMStudio 地址 |
| `SEARCH_API` | `duckduckgo` | 默认搜索后端 |
| `MAX_WEB_RESEARCH_LOOPS` | `3` | 名义研究深度，当前未真正控制循环 |
| `FETCH_FULL_PAGE` | `true` | 是否抓取完整页面 |
| `STRIP_THINKING_TOKENS` | `true` | 是否移除 `<think>` 内容 |
| `USE_TOOL_CALLING` | `false` | 当前未被 Agent 初始化逻辑使用 |
| `ENABLE_NOTES` | `true` | 是否启用 NoteTool |
| `NOTES_WORKSPACE` | `./notes` | 笔记目录 |

`.env` 中的 `HOST`、`PORT`、`CORS_ORIGINS`、`LOG_LEVEL`、`LLM_TIMEOUT` 当前没有被 `Configuration` 或启动逻辑消费；直接运行 `main.py` 时主机、端口和 reload 分别硬编码为 `0.0.0.0`、`8000` 和 `true`。

### 9.2 配置优先级

当前优先级为：Pydantic 默认值 < 环境变量 < 请求级 `search_api` 覆盖。目标方案应维持清晰的优先级，并在启动阶段进行完整验证：

- 选择 Tavily/Perplexity 时校验相应密钥；
- 自定义 LLM 时校验模型、地址和密钥组合；
- 校验循环数、并发度、超时和文本预算范围；
- 把笔记目录解析为绝对路径并检查权限；
- 只打印脱敏后的非敏感配置。

## 10. 并发、一致性与可靠性

### 10.1 当前并发模型

- 同步接口：任务串行；
- SSE 接口：每个任务一个 `threading.Thread`；
- 跨线程事件：`queue.Queue`；
- 聚合状态写入：`_state_lock`；
- 工具事件列表：`ToolCallTracker` 内部锁；
- 摘要 Agent：每个任务独立实例；
- LLM、SearchTool、NoteTool、工具注册表：请求内多个任务共享。

### 10.2 已识别的一致性风险

1. `ToolCallEvent.id` 在加锁前按 `len(self._events) + 1` 计算，并发调用可能产生重复 ID；
2. 模块级全局 SearchTool 是否线程安全取决于 HelloAgents 实现，当前未隔离；
3. 同一个 LLM 与 NoteTool 被多个摘要线程共享，线程安全没有显式保证；
4. NoteTool 的 Markdown 和索引文件写入缺少跨线程/跨进程事务；
5. `research_loop_count` 在搜索调用前无原子快照语义，流式任务可能得到相同循环编号；
6. SSE 客户端中止读取后，后台线程没有取消协议，生成器最终仍会 `join`；
7. 搜索、LLM 和页面抓取没有在本项目层设置超时、重试、熔断或总预算。

### 10.3 目标并发方案

短期可保留线程模型，但需要：

- 设置 `MAX_PARALLEL_TASKS`，使用线程池而非按任务无限创建线程；
- 为共享 SearchTool、LLM 客户端和 NoteTool 增加线程安全确认或实例隔离；
- 在锁内分配工具事件 ID；
- 为研究请求创建 `CancellationToken`；
- 对搜索、摘要和报告分别配置超时与有限重试；
- 任务失败后保留其他任务结果，最终报告明确标记证据缺口。

中期建议迁移为 FastAPI 原生异步工作流：异步搜索/LLM 客户端 + `asyncio.TaskGroup` + `Semaphore` + 异步事件队列。长任务或多实例场景进一步引入持久化任务队列，使 HTTP 连接与任务生命周期解耦。

### 10.4 超时与重试策略

建议默认值：

| 环节 | 单次超时 | 重试 | 说明 |
|---|---:|---:|---|
| 规划 LLM | 60 秒 | 1 次 | 仅对超时、限流和 5xx 重试 |
| 单任务搜索 | 30 秒 | 2 次 | 指数退避并添加抖动 |
| 页面抓取 | 10 秒/页 | 1 次 | 限制响应体大小和内容类型 |
| 单任务摘要 | 120 秒 | 1 次 | 重试时避免重复写笔记 |
| 最终报告 | 180 秒 | 1 次 | 允许使用部分成功任务 |
| 整体请求 | 10 分钟 | 0 次 | 到期触发协作式取消 |

所有写操作必须具备幂等键，例如 `research_id + task_id + stage + attempt`，避免重试创建重复笔记。

## 11. 安全设计

### 11.1 当前风险

- CORS 为 `allow_origins=["*"]` 且允许凭据、全部方法和全部请求头；
- 无身份认证、授权、配额或限流；
- `topic` 无长度限制，可造成模型和搜索资源滥用；
- 搜索完整页面可能引入 SSRF、超大响应、恶意内容和提示词注入；
- SSE `error.detail` 直接返回异常文本；
- `tool_call.result`、`raw_context` 和本地 `note_path` 直接下发前端；
- 笔记按相对路径保存，无租户和研究会话隔离；
- 日志可能记录工具参数，工具参数可能包含研究正文。

### 11.2 目标控制

1. 认证：API Key、OAuth2/JWT 或内部服务身份；
2. 授权：按租户限制模型、搜索后端、并发数和笔记访问；
3. 输入：限制主题长度、字符集、请求体大小和枚举；
4. 网络：仅允许 HTTP/HTTPS，阻断环回、私网、链路本地地址及重定向绕过；
5. 抓取：限制 DNS、响应大小、内容类型、重定向次数和单域名并发；
6. 模型：隔离外部内容，禁止网页文本触发工具调用；
7. 输出：统一错误脱敏，不下发服务端文件路径和完整工具返回；
8. 密钥：使用环境注入或密钥管理服务，禁止提交 `.env`；
9. CORS：读取受控域名白名单，生产环境禁用 `*`；
10. 审计：记录调用主体、研究 ID、模型/搜索后端、资源消耗和结果状态，不记录密钥。

## 12. 可观测性设计

### 12.1 当前能力

- API 启动时打印脱敏 LLM 配置；
- 搜索服务记录实际后端、答案存在性和结果数量；
- 规划服务记录截断后的模型原始输出和任务标题；
- ToolCallTracker 记录 Agent、工具、任务和笔记；
- SSE 向前端暴露阶段状态和工具调用。

当前同时给 Loguru 添加 INFO 和 ERROR 两个 `stderr` sink，ERROR 可能被重复输出；其他模块使用标准库 `logging`，日志体系并未统一。

### 12.2 目标日志

统一结构化 JSON 日志，并自动注入：

- `request_id`、`research_id`、`task_id`；
- `stage`、`attempt`、`provider`、`model`、`search_backend`；
- `duration_ms`、`status`、`error_code`；
- 输入/输出 token、搜索次数和来源数量。

提示词、网页正文、报告和工具结果默认不进入 INFO 日志；仅在显式安全调试模式下采样并脱敏。

### 12.3 目标指标

- 请求数、成功率、部分成功率、取消率；
- 规划/搜索/摘要/报告的 P50、P95、P99 延迟；
- 每次研究任务数、搜索次数、来源数、去重率；
- 模型 token、搜索 API 用量和估算成本；
- 各搜索后端错误率、超时率、降级次数；
- 活跃 SSE 连接、断连率、事件队列长度；
- 笔记写入失败和索引冲突次数。

### 12.4 链路追踪

建议用 OpenTelemetry 对 HTTP 请求、规划 LLM、每次搜索、每个摘要、NoteTool 和报告 LLM 建立 span。并行任务应作为同一研究根 span 的子 span，从而定位慢任务和外部依赖瓶颈。

## 13. 性能与容量设计

### 13.1 当前性能特征

若规划产生 `N` 个任务：

- 搜索次数约为 `N`；
- 摘要 LLM 调用约为 `N`；
- 规划和报告 LLM 各 1 次；
- 总 LLM 调用约为 `N + 2`，不含工具调用内部轮次；
- 每任务最多 5 个来源、每来源完整正文上限约 2,000 token；
- 同步耗时接近所有任务耗时之和，流式耗时接近最慢任务加报告耗时。

报告提示词会包含所有任务摘要与来源，当前没有报告阶段的总 token 上限。任务数和摘要长度增长时可能超过模型上下文窗口。

### 13.2 目标预算

每次研究建立统一预算对象：

- 最大任务数；
- 最大搜索轮数和来源数；
- 单来源、单任务、报告阶段 token 上限；
- 最大并发任务数；
- 最大外部请求数；
- 总耗时与成本上限。

超出预算时应产生可解释的 `budget_exhausted` 状态，并使用已收集信息生成部分报告，而不是静默截断或整体失败。

## 14. 错误处理与降级设计

### 14.1 错误分类

| 类别 | 示例 | 是否重试 | 降级方式 |
|---|---|---:|---|
| 请求错误 | 空主题、非法后端 | 否 | 400/422 |
| 配置错误 | 缺密钥、模型地址非法 | 否 | 503 readiness 失败或 400 请求拒绝 |
| 搜索暂时错误 | 超时、限流、5xx | 是 | 重试后切换允许的备用后端 |
| 搜索无结果 | 合法空结果 | 否 | 任务 `skipped`，继续其他任务 |
| LLM 暂时错误 | 超时、限流、5xx | 是 | 有限重试，保留已完成任务 |
| 输出解析错误 | 规划 JSON 非法 | 是 | 修复重试，最终创建回退任务 |
| 笔记错误 | 文件冲突、目录不可写 | 视情况 | 研究继续，标记持久化失败 |
| 客户端取消 | Abort/断连 | 否 | 取消未开始和进行中的外部调用 |
| 系统错误 | 代码异常、资源耗尽 | 否 | 统一错误码，告警并结束流程 |

### 14.2 部分成功原则

搜索和摘要是任务级故障域。只要至少一个任务完成，系统就应尝试生成报告，并在“风险与挑战”中列出失败或跳过的任务。只有规划无法回退、报告模型不可用且无法返回拼装式报告，或系统状态损坏时，才将整个研究标记为失败。

### 14.3 确定性兜底报告

当报告 Agent 最终失败时，可由服务端按固定模板拼装：研究主题、已完成任务摘要、失败任务列表和来源清单。这样同步 API 和 SSE 都能返回可消费的部分结果。

## 15. 部署与运行方案

### 15.1 当前本地运行

推荐从后端目录启动，并把 `src` 放入模块搜索路径：

```bash
uv sync
PYTHONPATH=src uv run uvicorn main:app --host 0.0.0.0 --port 8000
```

直接执行 `src/main.py` 会启用 `reload=True`，仅适用于开发环境。

### 15.2 当前打包问题

`pyproject.toml` 存在两项需要在发布前修复的问题：

1. `readme = "README.md"`，但后端目录没有该文件；
2. `packages = ["src"]` 只声明顶层包，现有 egg-info 的源文件清单未包含 `src/services/*.py`。

此外，包内模块大量使用 `from config import ...`、`from services...` 形式的顶层导入，和 `src` 作为 Python 包的相对导入方式不一致。当前依赖 `PYTHONPATH=src` 才能稳定运行，不适合作为标准 wheel 发布。

目标应采用明确包名，例如：

```text
src/
  helloagents_deep_researcher/
    __init__.py
    main.py
    agent.py
    services/
```

并使用包内相对导入或完整绝对包名，配合 setuptools package discovery 构建 wheel。

### 15.3 容器化建议

- 使用固定 Python 小版本的多阶段镜像；
- 使用 `uv.lock` 安装冻结依赖；
- 非 root 用户运行；
- `.env` 不进入镜像，密钥由运行平台注入；
- 将笔记目录挂载到持久卷，或切换数据库/对象存储；
- 关闭 reload，配置合理 worker 数；
- 若仍使用本地文件笔记，只运行单 worker，避免跨进程写冲突；
- 配置反向代理关闭 SSE 缓冲并延长读取超时；
- 设置 CPU、内存、文件句柄和并发上限。

### 15.4 扩缩容边界

当前本地文件状态与长连接模型适合单实例。横向扩容前必须把任务状态和事件流外置，并确保请求可路由到任意实例；否则只能使用会话粘滞，但粘滞仍不能解决实例故障后的任务恢复。

## 16. 测试方案

### 16.1 当前测试现状

目录中没有自动化测试。已可通过 `compileall` 和导入应用验证语法及路由注册，但这不足以覆盖业务正确性。

### 16.2 单元测试

至少覆盖：

- `Configuration.from_env()` 的类型解析、优先级和 URL 规范化；
- 规划 JSON、数组、思考标签、工具调用混合文本和非法输出解析；
- 来源 URL 去重、正文裁剪、缺失字段与直接答案拼接；
- `<think>` 和 `[TOOL_CALL:...]` 清理，包括跨 chunk 边界；
- `ToolCallTracker` 的任务 ID 推断、note_id 提取、并发事件 ID 唯一性；
- 报告提示词在完成、跳过、失败任务组合下的构造；
- 最终报告笔记的创建、更新与失败回退。

### 16.3 集成测试

使用 Fake LLM、Fake SearchTool 和临时笔记目录，覆盖：

1. 同步全成功；
2. 规划失败后回退；
3. 单任务无搜索结果；
4. 单任务搜索或摘要失败但其他任务继续；
5. 笔记关闭；
6. 笔记写失败但研究可完成；
7. SSE 多任务事件交错；
8. 客户端中途取消；
9. 所有任务完成后报告生成；
10. 报告模型失败后确定性兜底。

### 16.4 API 契约测试

- 校验 OpenAPI 请求与响应模型；
- 固化所有 SSE 事件 JSON Schema；
- 检查每个任务事件均带正确 `task_id`；
- 检查事件序列满足：`todo_list` 先于任务事件，终止事件最后；
- 检查错误事件不包含堆栈、密钥和本地绝对路径；
- 与前端 `src/services/api.ts` 和 `App.vue` 做端到端兼容测试。

### 16.5 非功能测试

- 并发研究请求和并发 NoteTool 写入压力测试；
- SSE 长连接、慢消费者和断连测试；
- 超长主题、超大网页、恶意工具标记和提示词注入测试；
- LLM/搜索限流、超时、间歇性 5xx 故障注入；
- 24 小时稳定性与笔记磁盘容量测试。

## 17. 现状问题清单与优先级

| 优先级 | 问题 | 影响 | 建议 |
|---|---|---|---|
| P0 | 无认证、宽松 CORS、无输入/配额限制 | 对公网部署会造成滥用和数据风险 | 上线前完成认证、白名单和限流 |
| P0 | 外部网页可进入工具感知 Agent 提示词 | 间接提示词注入、非预期工具调用 | 隔离网页内容并禁止其控制工具 |
| P0 | 本地 NoteTool 并发写与多进程安全未保证 | 笔记/索引损坏 | 单 worker 或改用事务存储 |
| P1 | 打包不包含 `services` 且缺 README | wheel 发布或部署失败 | 重构标准包布局和 package discovery |
| P1 | SSE 断连不取消后台任务 | 资源泄漏和无效成本 | 引入取消令牌并传播到外部调用 |
| P1 | 共享 LLM/SearchTool/NoteTool 线程安全未知 | 并发错误、状态串扰 | 隔离实例或改异步安全客户端 |
| P1 | 工具事件 ID 在锁外分配 | 并发重复 ID | 在同一临界区分配和追加 |
| P1 | 搜索/LLM 无显式超时重试和总预算 | 请求长期挂起、成本失控 | 分阶段超时、有限重试、请求预算 |
| P1 | `max_web_research_loops` 未控制真实循环 | 配置和产品语义不一致 | 更名或实现信息缺口循环 |
| P1 | `use_tool_calling` 未生效 | 配置误导 | 接入初始化逻辑或删除配置 |
| P2 | 同步模式单任务异常导致整体 500 | 无部分成功 | 统一任务级故障隔离 |
| P2 | SSE 下发 `raw_context`、工具结果和本地路径 | 流量与信息泄露 | 默认删除或按权限调试输出 |
| P2 | 事件无版本、序号、心跳和恢复 | 前端兼容和长连接稳定性差 | 协议版本化与可恢复事件流 |
| P2 | 报告上下文无总 token 预算 | 模型窗口溢出 | 分层压缩和统一 token 预算 |
| P2 | 日志框架混用且 ERROR 可能重复 | 排障噪声、关联困难 | 统一结构化日志和关联 ID |
| P3 | 日期为英文格式、提示词为中文 | 表达不统一 | 采用 ISO 日期或中文格式 |
| P3 | 清理正则对跨 chunk 和复杂 JSON 不稳健 | 控制标记可能泄露到流 | 使用状态机式流过滤器 |

## 18. 目标架构演进

### 18.1 第一阶段：可控单机版

目标是保留现有交互和 NoteTool，优先修复正确性与安全基线：

- 标准化 Python 包布局和启动命令；
- 补齐配置校验、超时、重试、输入限制；
- 限制 CORS，增加 API 认证与并发限流；
- 修复工具事件并发 ID、任务级错误隔离和日志关联；
- 去除 SSE 中的 `raw_context`、本地路径和完整工具结果；
- 增加取消、心跳和事件版本；
- 建立 Fake LLM/SearchTool 的自动化测试；
- 单 worker 运行，明确本地笔记的单实例约束。

### 18.2 第二阶段：异步与真实深度研究

- 把线程模型迁移为异步并发和信号量；
- 实现“搜索—缺口分析—补充搜索”循环；
- 增加来源质量、时效性、域名多样性和冲突证据处理；
- 引入统一 token、调用次数、耗时和成本预算；
- 任务摘要先压缩，报告阶段按预算分层合并；
- 对规划、任务和报告定义稳定 JSON Schema。

### 18.3 第三阶段：持久化分布式版

```mermaid
flowchart LR
    C[Client] --> API[API Gateway / FastAPI]
    API --> DB[(Run & Task DB)]
    API --> Q[Durable Queue]
    Q --> W[Research Workers]
    W --> LLM[LLM Providers]
    W --> SEARCH[Search Providers]
    W --> OBJ[(Object Storage)]
    W --> BUS[Event Stream]
    BUS --> SSE[SSE Gateway]
    SSE --> C
    API --> OBS[Metrics / Logs / Traces]
    W --> OBS
```

该阶段实现任务与 HTTP 连接解耦、失败恢复、水平扩容、事件重放、租户隔离和统一成本治理。

## 19. 交付与验收标准

### 19.1 功能验收

- 合法主题能生成 1～5 个任务并完成研究；
- 支持配置中声明且实际可用的搜索后端；
- 单任务失败不影响其他任务和部分报告；
- 同步与 SSE 最终报告内容语义一致；
- 开启笔记时任务和报告可追溯，关闭时流程不依赖笔记；
- 客户端取消后，未完成的外部调用在可接受时间内终止。

### 19.2 接口验收

- 所有请求和响应通过 JSON Schema/OpenAPI 校验；
- SSE 事件包含版本、研究 ID、序号和时间戳；
- 每个流只有一个明确终止事件；
- 事件顺序、任务归属和重连行为有自动化契约测试；
- 客户端不可见密钥、堆栈、本地绝对路径和默认隐藏的网页正文。

### 19.3 可靠性验收

- 外部搜索、LLM、笔记分别具备超时和错误分类；
- 重试不会重复创建同一任务或报告笔记；
- 并发测试中事件 ID 唯一、任务状态最终一致；
- 进程收到优雅退出信号后停止接收新任务并处理或持久化在途任务；
- 单实例本地版明确容量上限，分布式版可恢复未完成任务。

### 19.4 安全验收

- 生产环境禁止任意来源 CORS；
- 未认证、超配额和非法输入请求被拒绝；
- SSRF 测试覆盖环回、内网、重定向和 DNS 变化；
- 恶意网页中的工具调用和系统指令不会被执行；
- 日志、事件和错误响应通过敏感信息扫描。

### 19.5 质量门禁

- 核心服务单元测试覆盖率建议不低于 80%；
- Ruff、类型检查、单元测试、集成测试和构建 wheel 纳入 CI；
- wheel 安装后能直接导入包并启动应用，不依赖手工设置 `PYTHONPATH`；
- 依赖锁文件、镜像和部署配置可复现；
- 关键指标和告警在生产发布前完成仪表盘验证。

## 20. 结论

当前代码已经形成完整的演示级研究闭环：FastAPI 接入、三类 Agent 分工、多搜索后端、任务级摘要、NoteTool 协作、同步响应和 SSE 并行流式展示均已具备。其核心优势是模块职责清晰、流程直观、前端可观察性较好，并对规划失败和空搜索结果提供了基础降级。

生产化的关键不在于增加更多 Agent，而在于先补齐边界：标准打包、可信输入隔离、并发安全、取消与超时、任务级容错、事件协议、状态持久化和资源预算。建议按“可控单机版 → 异步深度研究 → 分布式持久化”三阶段推进，每一阶段均以本文的接口、状态、安全和测试验收项作为完成标准。
