# Agent

# 掌握AI应用开发的整体架构（前端→后端→Agent→大模型） 



AI 应用通常不是“前端直接调大模型”，而是分层系统：**前端负责交互，后端负责业务与安全，Agent 负责规划与编排，大模型负责理解与生成**。生产系统中还要加上数据检索、工具调用、可观测性和安全控制。\[[docs\.cloud\.google](https://docs.cloud.google.com/architecture/gen-ai-rag-vertex-ai-vector-search)\]\[[mlflow](https://www.mlflow.org/articles/llm-application-architecture-a-2026-engineers-guide/)\]

## 核心调用链

```Plain Text
用户
  ↓
前端（Web / App / 客服窗口）
  ↓
后端 API / 网关（鉴权、限流、会话、业务规则）
  ↓
Agent 编排层（意图理解、任务规划、工具选择、循环执行）
  ↓
大模型推理层（LLM 生成 / 结构化输出 / 评分）
  ↘
工具与数据层（RAG、数据库、内部 API、搜索、消息队列）
  ↓
结果回流：Agent 汇总 → 后端校验 → 前端流式展示
```

前端处理用户请求并转发到后端；后端调用 Agent 平台或编排逻辑完成检索、上下文组装和安全过滤，再把增强后的提示词交给 LLM 生成响应。\[[docs\.cloud\.google](https://docs.cloud.google.com/architecture/gen-ai-rag-vertex-ai-vector-search)\]\[[docs\.cloud\.google](https://docs.cloud.google.com/architecture/rag-capable-gen-ai-app-using-vertex-ai)\]

## 各层职责

Agent 本质上是以 LLM 为推理引擎的系统：它读取上下文，决定下一步调用哪个工具，并把结构化指令交给宿主应用执行。 LLM 应用架构的关键复杂度通常在编排、模型、数据和可观测性这四层。\[[mlflow](https://www.mlflow.org/articles/llm-application-architecture-a-2026-engineers-guide/)\]\[[vercel](https://vercel.com/i/llm-agent)\]

## 前端：不是“调模型”，而是交互层

前端应只负责用户体验和会话展示，不应直接持有模型 API Key、系统 Prompt、工具凭证或企业数据访问权限。

- 接收文本、语音、图片、文件等多模态输入。

- 通过 HTTPS 调用后端 API，而不是直连模型供应商。

- 支持 SSE / WebSocket 流式返回，减少用户等待感。

- 展示回答、引用来源、工具调用进度、失败原因和人工接管入口。

- 对敏感操作（如下单、退款、删除数据）展示确认界面。

例如，一个企业知识助手的前端把“帮我查 Q3 销售异常”发给后端；后端决定是否允许该用户访问销售数据，而不是由浏览器直接查询数据库。\[[docs\.cloud\.google](https://docs.cloud.google.com/architecture/rag-capable-gen-ai-app-using-vertex-ai)\]\[[sitepoint](https://www.sitepoint.com/ai-app-development-in-2026-architecture-tools-and-a-practical-build-guide/)\]

## 后端：业务边界与安全边界

后端是传统软件工程与 AI 能力的结合点，负责把“用户请求”转换成受控的 AI 任务。

- **会话与状态**：保存对话历史、用户偏好、任务上下文。

- **权限与数据隔离**：确保用户只能访问其有权限的知识库、订单、客户或文档。

- **Prompt 组装**：将系统指令、用户输入、检索结果、工具结果组合成上下文。

- **输入输出防护**：过滤敏感信息、注入攻击、越权请求和不当输出。

- **降级与成本控制**：模型超时、限流、缓存、模型路由和失败重试。

- **审计**：记录谁在何时问了什么、调用了哪些工具、改了哪些数据。

大模型 API 的延迟和成本明显高于普通后端服务，因此需要分级超时、限流、缓存和模型降级策略。\[[cloud\.tencent](https://cloud.tencent.com/developer/article/2714437)\]

## Agent：从“问答”到“完成任务”

Agent 不只是“带记忆的聊天机器人”。它负责把一个模糊目标拆解为可执行步骤，并在需要时调用工具。

典型执行循环是：

```Plain Text
理解目标 → 规划步骤 → 调用工具 → 观察结果 → 修正计划 → 生成最终答案
```

例如用户问：“找出上季度流失风险最高的客户，并给销售负责人写跟进建议。”

Agent 可能执行：

1. 调用 CRM 工具查询客户活跃度、续约日期和工单记录。

2. 调用分析服务计算流失风险。

3. 通过 RAG 检索内部销售手册和过往成功案例。

4. 让 LLM 综合数据生成建议。

5. 将结果返回后端，由后端校验权限、格式和敏感内容。

Agent 架构使 LLM 能够调用外部工具和 API，支持“规划—执行”式的复杂工作流。 但工具调用必须由后端执行，并受权限、白名单、参数校验和人工审批约束。\[[mlflow](https://www.mlflow.org/articles/llm-application-architecture-a-2026-engineers-guide/)\]\[[abdulsamad183\.github](https://abdulsamad183.github.io/ai-engineering-playbook/domains/backend-engineering/backend-architecture-for-ai/)\]\[[device](https://device.report/m/ddd71cb482af2549b7d561fd9411be023477913afda6002f66d06f10d1f4b4dd.pdf)\]

## 大模型：能力层，不是全部系统

大模型负责语言理解、推理、生成和结构化输出，但它不应直接承担身份认证、权限判断、数据库写入或不可逆业务操作。

常见模型用法包括：

在 RAG 架构中，系统先将用户问题转换为向量，执行相似度检索，再结合安全过滤和系统指令，把上下文化后的 Prompt 发给 LLM；LLM 的回答被约束在提供的上下文内。\[[docs\.cloud\.google](https://docs.cloud.google.com/architecture/gen-ai-rag-vertex-ai-vector-search)\]\[[docs\.cloud\.google](https://docs.cloud.google.com/architecture/rag-capable-gen-ai-app-using-vertex-ai)\]

## 数据层：RAG 与工具

AI 应用的“知识”通常来自两类来源：

- **RAG 知识库**：文档、FAQ、制度、产品手册、工单记录等，先切分、向量化并入库，查询时检索相关片段。

- **工具 / 业务系统**：CRM、ERP、数据库、内部 API、日历、支付、搜索等，Agent 通过受控接口调用。

数据摄取子系统负责准备和处理外部数据；服务子系统则处理用户请求、检索上下文并调用 LLM。 向量库、文档摄取流水线和 RAG 工作流通常属于数据层。\[[mlflow](https://www.mlflow.org/articles/llm-application-architecture-a-2026-engineers-guide/)\]\[[docs\.cloud\.google](https://docs.cloud.google.com/architecture/rag-capable-gen-ai-app-using-vertex-ai)\]

## 推荐的工程边界

```Plain Text
Frontend
  只做 UI、流式展示、本地输入校验

Backend
  拥有用户身份、权限、业务规则、审计和外部凭证

Agent Service
  拥有任务规划、工具编排、上下文管理和失败恢复

Model Gateway
  统一管理模型供应商、Prompt 版本、限流、成本与降级

Data / Tool Layer
  拥有真实数据和可执行动作，所有写操作均需授权与审计
```

这种边界能避免前端泄露密钥、Agent 越权操作、模型输出被直接当成可信事实，以及工具调用缺乏审计等问题。\[[sitepoint](https://www.sitepoint.com/ai-app-development-in-2026-architecture-tools-and-a-practical-build-guide/)\]\[[abdulsamad183\.github](https://abdulsamad183.github.io/ai-engineering-playbook/domains/backend-engineering/backend-architecture-for-ai/)\]

## 最小可行架构

如果从零搭建一个企业问答助手，第一版可以这样设计：

```Plain Text
React 前端
  → FastAPI 后端
    → 权限校验 / 会话管理
    → RAG 检索（PostgreSQL + pgvector 或 Milvus）
    → Agent 编排（LangGraph / LangChain）
    → LLM API（GPT / Claude / 通义 / 私有模型）
  → SSE 流式返回
```

后续再逐步加入工具调用、多 Agent 协作、评测集、Prompt 版本管理、内容安全、缓存和模型路由。生产级 LLM 应用的核心不是“接一个模型 API”，而是把模型访问、数据输入、工具执行和监控机制组织成可靠系统。\[[mlflow](https://www.mlflow.org/articles/llm-application-architecture-a-2026-engineers-guide/)\]



# 掌握人工智能、模型、大语言模型、推理模型、多模态模型及token计费等基础概念

这些概念可以按“从大到小”理解：**人工智能是目标，机器学习/深度学习是方法，大模型是能力载体，LLM/推理模型/多模态模型是不同能力类型，Token 是模型处理和计费的基本单位**。\[[cloud\.baidu](https://cloud.baidu.com/article/9703878)\]\[[help\.openai](https://help.openai.com/en/articles/4936856-where-do-i-find-my-api-key)\]

## 概念层级

“大模型”是较宽泛的术语；LLM 是其中最常见的一类，专门处理文本理解与生成；多模态模型可处理图像、音频、视频等多种输入；推理模型则强化逻辑推导、计算与规划。\[[cloud\.baidu](https://cloud.baidu.com/article/9703878)\]

## 人工智能到模型

```Plain Text
人工智能 AI
  └─ 机器学习 ML
      └─ 深度学习 DL
          └─ 大模型 Foundation Model
              ├─ 大语言模型 LLM
              ├─ 多模态模型 Multimodal Model
              └─ 推理模型 Reasoning Model
```

- **AI**：例如人脸识别、推荐系统、自动驾驶、智能客服都属于 AI 应用。

- **机器学习**：例如根据历史订单预测销量，或根据用户行为做推荐。

- **深度学习**：例如用神经网络识别图片中的物体、理解语音、翻译语言。

- **大模型**：例如 GPT、Claude、Gemini、通义千问等，通常具备通用任务能力，并可通过 Prompt、微调或工具调用适配业务。

## 大语言模型（LLM）

LLM 的核心能力是：给定一段上下文，预测最合理的下一个 Token，从而完成问答、写作、翻译、摘要、代码生成和对话。

典型输入输出：

```Plain Text
输入 Prompt：
“把下面这句话改写为更正式的商务邮件：……”

模型输出：
“尊敬的合作伙伴：……”
```

LLM 常见应用包括：

- 智能客服、知识问答、企业文档检索。

- 文案、合同摘要、会议纪要、翻译。

- 代码补全、代码解释、测试用例生成。

- 通过 Function Calling 调用 CRM、数据库、搜索等工具。

LLM 并不“知道一切”，它的回答质量取决于模型能力、Prompt、上下文、检索到的资料和工具返回的数据。

## 推理模型

推理模型是在普通 LLM 基础上，更强调“先思考、再回答”的模型类型，适合需要多步推导或规划的任务。

推理模型的代价通常是：响应更慢、消耗更多 Token、成本更高。因此，简单问答、格式改写、短摘要可优先用普通模型；复杂分析、代码调试、Agent 规划再考虑推理模型。

## 多模态模型

多模态模型能理解或生成多种信息形式，而不只处理文字。

例如，用户上传一张发票图片并问：“这张发票的金额、税号和开票日期是什么？”多模态模型可以读取图像内容，再输出结构化 JSON；后端再校验并写入财务系统。

## Token 是什么

**Token 是模型处理文本的最小单位**，可能是一个完整词、词的一部分、数字、标点或特殊符号；它不是简单的“一个字”或“一个单词”。\[[help\.openai](https://help.openai.com/en/articles/4936856-where-do-i-find-my-api-key)\]\[[api\-docs\.deepseek](https://api-docs.deepseek.com/quick_start/pricing)\]

例如：

```Plain Text
“人工智能” 可能被切成多个 Token
“AI application” 可能被切成 “AI” + “ application”
```

不同模型的 Tokenizer 不同，因此同一段文本在不同模型中的 Token 数可能不一样；中文、英文、代码、图片和音频的 Token 计算方式也不同。\[[docs\.anthropic](https://docs.anthropic.com/en/docs/about-claude/pricing)\]\[[cloud\.tencent](https://cloud.tencent.com/document/product/1823/130054)\]

## Token 计费

主流模型 API 通常按 **百万 Token（MTok / 1M tokens）** 计价，且输入与输出价格不同。\[[docs\.anthropic](https://docs.anthropic.com/en/docs/about-claude/pricing)\]\[[platform\.openai](https://platform.openai.com/pricing)\]

基本公式：

```Plain Text
\text{总费用} =
\frac{\text{输入 Token 数}}{1{,}000{,}000} \times \text{输入单价}
+
\frac{\text{输出 Token 数}}{1{,}000{,}000} \times \text{输出单价}
```

OpenAI 将请求中提供给模型的内容计为输入或 Prompt Token，将模型生成的内容计为输出 Token；输入、缓存输入和输出可以采用不同价格。 Anthropic 也按输入、输出及缓存读写分别计价，工具定义中的 Token 会计入输入 Token。\[[help\.openai](https://help.openai.com/en/articles/4936856-where-do-i-find-my-api-key)\]\[[docs\.anthropic](https://docs.anthropic.com/en/docs/about-claude/pricing)\]\[[platform\.openai](https://platform.openai.com/docs/pricing/)\]

## 一个计费示例

假设某模型价格为：

- 输入：10 元 / 百万 Token

- 输出：40 元 / 百万 Token

一次请求：

- 系统提示 \+ 检索资料 \+ 用户问题：8,000 输入 Token

- 模型回答：2,000 输出 Token

费用为：

```Plain Text
\frac{8{,}000}{1{,}000{,}000} \times 10
+
\frac{2{,}000}{1{,}000{,}000} \times 40
=
0.08 + 0.08
=
0.16\text{ 元}
```

如果这是 Agent 的第 5 轮调用，且每轮都把完整历史对话和工具结果重新发给模型，输入 Token 会不断累积，成本会显著上升。因此生产系统常用会话裁剪、摘要压缩、缓存和按需检索来控制成本。\[[help\.openai](https://help.openai.com/en/articles/4936856-where-do-i-find-my-api-key)\]\[[docs\.anthropic](https://docs.anthropic.com/en/docs/about-claude/pricing)\]

## Token 优化方法

- **控制系统 Prompt**：只保留必要规则，避免重复粘贴长说明。

- **裁剪历史对话**：保留最近若干轮，或将旧对话压缩成摘要。

- **按需 RAG**：只检索最相关的文档片段，而不是把整个知识库塞进上下文。

- **使用 Prompt Caching**：对稳定的系统指令、工具定义和长文档使用缓存。

- **限制输出长度**：明确要求“不超过 300 字”或“只输出 JSON”。

- **选择合适模型**：简单任务用小模型，复杂推理任务才用推理模型。

- **结构化输出**：让模型返回 JSON，减少后端解析和重复生成。

## 开发者必须记住的边界

- **AI** 是领域，**LLM** 是一种模型，**Agent** 是使用 LLM 完成任务的系统。

- **推理模型**擅长复杂分析，但更慢、更贵；不是所有任务都需要它。

- **多模态模型**解决“看图、听音、看视频”的问题，不等于更强的文本推理能力。

- **Token** 是计算与计费单位，输入、输出、缓存和工具上下文都可能产生费用。

- **模型输出不是事实**：涉及金额、法律、医疗、权限和不可逆操作时，必须由后端校验、引用来源并保留人工审核能力。

# 提示词工程

高质量提示词的核心是：**把任务、角色、上下文、约束和输出格式说清楚，并用示例锚定模型行为**。提示词工程就是通过有效指令，让模型稳定地产出符合要求的内容。\[[developers\.openai](https://developers.openai.com/api/docs/guides/prompt-engineering)\]\[[microsoft](https://www.microsoft.com/en-us/microsoft-365/business-insights-ideas/resources/what-is-prompt-engineering)\]

## 五大原则

这些原则对应业界通行的提示词设计要素：清晰具体的指令、充分上下文、示例、明确输出格式和约束。\[[platform\.openai](https://platform.openai.com/docs/guides/prompt-generation)\]\[[learn\.microsoft](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/prompt-engineering)\]\[[docs\.cloud\.google](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/prompts/prompt-design-strategies)\]

## 原则一：明确任务

把模糊目标改写成**可执行、可验证**的任务，并说明成功标准。

指令应放在 Prompt 开头，并用分隔符将指令、上下文和待处理内容分开，这有助于模型理解任务边界。\[[learn\.microsoft](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/prompt-engineering)\]\[[help\.openai](https://help.openai.com/en/articles/6654000-best-practices-for-prompt-en)\]

## 原则二：提供上下文

模型不能替你补齐它不知道的业务事实。上下文应包含：目标用户、使用场景、已有资料、数据来源、时间范围和必须遵守的事实。

```Plain Text
<context>
公司：某 B2B SaaS 公司
产品：智能考勤系统
目标读者：中小企业 HR 负责人
核心卖点：自动排班、异常提醒、数据看板
禁止内容：不得承诺“100% 防止考勤作弊”
资料来源：仅使用 <source_material> 中的信息
</context>
```

当任务依赖私有资料、最新数据或企业内部规则时，应明确提供资料，而不是期望模型凭训练知识作答。\[[developers\.openai](https://developers.openai.com/api/docs/guides/prompt-engineering)\]\[[developers\.openai](https://developers.openai.com/api/docs/guides/prompt-engineering.md)\]

## 原则三：设定角色与风格

角色不是“给模型起个名字”，而是约束它的专业视角、语气、判断标准和回答深度。

```Plain Text
<role>
你是一名资深 B2B SaaS 产品营销专家，擅长将产品功能转化为客户可理解的业务价值。
写作风格：专业、简洁、具体，避免“颠覆”“赋能”“革命性”等空泛词。
</role>
```

可进一步约束：

- **受众**：写给 HR、CEO、开发者还是普通消费者。

- **语气**：正式、友好、严谨、口语化。

- **专业深度**：面向初学者或资深工程师。

- **价值标准**：优先准确性、可执行性、成本、风险或转化率。

Anthropic 建议系统提示使用清晰、直接、适合 Agent 理解层级的语言，并通过分区组织复杂指令。\[[anthropic](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)\]

## 原则四：约束输出格式

明确输出结构、长度、语言、字段、引用方式，以及“信息不足时怎么办”。OpenAI 建议明确说明输出长度和语法形式，例如短句、段落或 JSON。\[[platform\.openai](https://platform.openai.com/docs/guides/prompt-generation)\]

```Plain Text
<output_format>
请仅输出 JSON，不添加解释、Markdown 或代码块标记。

{
  "summary": "不超过 80 字的中文摘要",
  "risks": [
    {
      "risk": "风险名称",
      "evidence": "来自资料的具体证据",
      "severity": "高|中|低"
    }
  ],
  "missing_information": ["若资料不足，列出还需补充的信息"]
}
</output_format>
```

对于需要程序处理的场景，结构化输出尤其重要；它能让后端稳定解析结果，而不是从自由文本中猜测字段。\[[platform\.openai](https://platform.openai.com/docs/guides/prompt-generation)\]\[[platform\.claude](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)\]

## 原则五：给示例与边界

示例是最可靠的方式之一，用来锚定输出格式、语气和判断标准；示例应贴近真实场景、覆盖边界情况，并保持结构清晰。\[[anthropic](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)\]\[[platform\.claude](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)\]

```Plain Text
<examples>
<example>
<input>
产品功能：自动排班
客户痛点：门店排班依赖 Excel，经常漏排夜班
</input>
<output>
自动排班可按门店班次规则生成排班表，并在人员缺口或夜班未覆盖时提醒 HR。
</output>
</example>

<example>
<input>
产品功能：数据看板
客户痛点：管理者难以发现迟到和缺勤趋势
</input>
<output>
数据看板可汇总迟到、缺勤和加班趋势，帮助管理者定位异常部门与时间段。
</output>
</example>
</examples>

<constraints>
- 只使用 <source_material> 中的事实。
- 不编造客户案例、数据或合规承诺。
- 若资料不足以支持结论，在 missing_information 中说明，而不是猜测。
</constraints>
```

同时要写清“不要做什么”：不编造数据、不泄露内部信息、不执行危险操作、不输出敏感内容、信息不足时明确说明。\[[docs\.cloud\.google](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/prompts/prompt-design-strategies)\]\[[platform\.claude](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)\]

## 可复用提示词模板

```Plain Text
<role>
你是{角色}，擅长{专业能力}。
写作/回答风格：{语气、受众、深度}。
</role>

<task>
请完成以下任务：
{明确、可衡量的任务}
</task>

<context>
业务背景：{背景}
目标用户：{受众}
可用资料：见 <source_material>
时间/范围：{时间或范围}
</context>

<source_material>
{粘贴资料、检索结果或工具返回内容}
</source_material>

<output_format>
{JSON / Markdown / 表格 / 字数 / 字段 / 引用要求}
</output_format>

<examples>
<example>
<input>{典型输入}</input>
<output>{理想输出}</output>
</example>
</examples>

<constraints>
- 仅基于 <source_material> 作答。
- 不编造事实、数据或来源。
- 若信息不足，列出 missing_information。
- 不执行{禁止事项}。
</constraints>
```

## 实战示例

**任务**：让 AI 从客服工单中提取结构化信息。

```Plain Text
<role>
你是电商客服工单分析助手，擅长从中文工单中准确提取订单和售后信息。
</role>

<task>
从 <ticket> 中提取用户问题、订单号、商品、诉求和紧急程度。
</task>

<ticket>
订单 20261129001 的蓝牙耳机右耳没有声音，客户要求今天退款，否则投诉。
</ticket>

<output_format>
仅输出 JSON：
{
  "order_id": "string",
  "product": "string",
  "issue": "string",
  "customer_request": "string",
  "urgency": "高|中|低",
  "needs_human_review": true|false
}
</output_format>

<examples>
<example>
<input>订单 1001 的手机屏幕碎了，客户要求换新。</input>
<output>
{
  "order_id": "1001",
  "product": "手机",
  "issue": "屏幕损坏",
  "customer_request": "换新",
  "urgency": "中",
  "needs_human_review": false
}
</output>
</example>
</examples>

<constraints>
- 未出现的信息填 null，不要猜测。
- 涉及退款、投诉、人身安全或金额超过 1000 元时，needs_human_review 设为 true。
- 只输出 JSON。
</constraints>
```

这个 Prompt 同时落实了五大原则：明确任务、提供工单上下文、设定分析角色、约束 JSON 格式、给出示例和人工审核边界。

## 常见优化技巧

- **一次只解决一个核心任务**：任务过多会导致输出质量下降。

- **用分隔符隔离内容**：如 `<instructions>`、`<context>`、`<input>`、`<examples>`，避免用户输入被误认为指令。\[[platform\.claude](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)\]\[[catalog\.workshops](https://catalog.workshops.aws/prompt-eng-claude3/en-US/lessons/lab-4-separating-data-and-instructions)\]

- **先小后大**：先用最简 Prompt 测试，再根据失败案例补充规则和示例。\[[anthropic](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)\]

- **要求引用证据**：让模型给出“依据哪段资料”，便于人工核验。

- **设置拒答与兜底**：资料不足、权限不足或高风险请求时，要求模型明确说明，而不是猜测。

- **建立评测集**：用真实案例持续测试 Prompt，而不是只凭一次回答判断好坏。

## 快速自检清单

写完 Prompt 后，检查是否回答了以下问题：

- 模型要完成什么具体任务？

- 它能使用哪些资料，不能使用哪些资料？

- 目标读者是谁，期望什么语气和专业度？

- 输出是什么格式、长度和字段？

- 哪些内容禁止编造或执行？

- 信息不足时应该怎么做？

- 是否提供了至少一个贴近真实场景的示例？

- 能否用同一套标准判断输出是否合格？

# 能够利用Vibe Coding编写简单的AI应用

Vibe Coding 就是用自然语言向 AI 描述应用目标，让 AI 生成、修改和调试代码；你负责定义目标、验收标准、测试和关键决策，而不是逐行手写所有代码。 适合快速做出简单 AI 应用的原型，例如企业知识问答、客服工单分类、简历筛选或内容生成工具。\[[cloud\.google](https://cloud.google.com/discover/what-is-vibe-coding?hl=en)\]\[[docs\.cloud\.google](https://docs.cloud.google.com/architecture/gen-ai-rag-vertex-ai-vector-search)\]\[[ibm](https://www.ibm.com/think/topics/vibe-coding)\]\[[github](https://github.com/resources/articles/what-is-vibe-coding)\]

## 基本工作流

```Plain Text
明确目标 → 拆小功能 → 生成初版 → 运行测试 → 反馈修复 → 版本管理 → 加安全与上线
```

Vibe Coding 的关键不是“一次让 AI 写完整个应用”，而是把项目拆成小任务，每轮只让 AI 改一个功能，并持续运行和验证结果。\[[ibm](https://www.ibm.com/think/topics/vibe-coding)\]\[[developers\.openai](https://developers.openai.com/tracks/ai-application-development)\]\[[servicenow](https://www.servicenow.com/au/ai/what-is-vibe-coding.html)\]

## 第一步：定义最小可用产品

先不要说“做一个 AI 应用”，而要定义一个能端到端跑通的最小场景。

清晰的目标、需求、约束、技术栈和设计风格，是 Vibe Coding 有效的起点；模糊提示通常会生成泛化或偏离需求的代码。\[[docs\.cloud\.google](https://docs.cloud.google.com/architecture/gen-ai-rag-vertex-ai-vector-search)\]\[[developers\.openai](https://developers.openai.com/tracks/ai-application-development)\]

## 第二步：用结构化 Prompt 生成初版

把以下 Prompt 交给 Cursor、Claude Code、GitHub Copilot 或其他 AI 编程助手：

```Plain Text
你是一名资深全栈工程师。请帮我搭建一个最小可运行的“企业知识问答助手”。

技术栈：
- 前端：React + Vite + TypeScript
- 后端：FastAPI + Python
- 数据库：SQLite
- 向量库：先使用内存向量存储，后续可替换为 pgvector
- LLM：通过环境变量读取 API Key，不得硬编码
- 交互：SSE 流式返回

功能范围（仅实现这些）：
1. 用户可在网页上传 PDF。
2. 后端解析 PDF、切分文本、生成向量并保存。
3. 用户输入问题后，检索最相关的 5 个片段。
4. 将片段与问题交给 LLM，生成中文回答。
5. 回答必须列出引用的文档名称和页码。
6. 若没有足够资料，回答“资料不足”，不要编造。

非功能要求：
- API Key 只保存在 .env，不得写入前端或 Git。
- 对上传文件限制为 PDF，最大 10MB。
- 所有接口都要有基础错误处理。
- 提供本地运行说明和至少 5 个测试用例。

请先输出：
1. 项目目录结构
2. 你计划创建的文件清单
3. 每个文件的职责
4. 需要安装的依赖
不要直接生成全部代码。
```

先让 AI 给出计划、文件清单和依赖，再确认方向，能避免一开始就生成难以维护的大段代码。\[[zoho](https://www.zoho.com/creator/vibe-coding/vibe-coding-best-practices.html)\]\[[besk](https://besk.tech/articles/what-is-vibe-coding)\]

## 第三步：按功能迭代

每轮只提出一个明确变更，避免“顺便加上登录、支付、多语言、权限”等大范围修改。\[[developers\.openai](https://developers.openai.com/tracks/ai-application-development)\]\[[servicenow](https://www.servicenow.com/au/ai/what-is-vibe-coding.html)\]

推荐迭代顺序：

1. **搭建骨架**：前端页面、后端 API、健康检查接口。

2. **实现上传**：PDF 上传、文件校验、解析与存储。

3. **实现检索**：文本切分、向量化、相似度检索。

4. **实现生成**：Prompt、LLM 调用、流式响应。

5. **实现引用**：返回来源、页码和原文片段。

6. **补齐异常**：文件过大、格式错误、模型超时、无检索结果。

7. **增加测试**：正常问题、无关问题、敏感问题、空文档、超长文档。

例如，第一轮生成后可以这样反馈：

```Plain Text
PDF 上传后页面没有显示“上传成功”。
请只修改前端上传组件：
1. 上传成功后显示文件名和解析状态。
2. 上传失败时显示后端返回的错误信息。
3. 不要修改后端逻辑和其他页面。
修改后请列出你改动的文件和原因。
```

小范围、单一动词的 Prompt（如“添加”“重命名”“删除”“限制”）更容易让 AI 保持可控。\[[servicenow](https://www.servicenow.com/au/ai/what-is-vibe-coding.html)\]

## 第四步：测试而不是相信“已完成”

AI 说“已完成”不等于应用可用。每次较大修改后，应运行项目、执行测试、检查关键路径，并用异常数据验证。\[[docs\.cloud\.google](https://docs.cloud.google.com/architecture/gen-ai-rag-vertex-ai-vector-search)\]\[[zoho](https://www.zoho.com/creator/vibe-coding/vibe-coding-best-practices.html)\]\[[sitepoint](https://www.sitepoint.com/vibe-coding-2026-complete-guide/)\]

至少测试：

- 正常提问能否返回答案。

- 上传非 PDF、超大文件、损坏文件时的表现。

- 检索不到资料时是否拒绝编造。

- 模型 API 失效、超时或返回异常时是否有降级提示。

- 不同用户是否能访问不属于他们的数据。

- 前端是否正确展示流式回答、加载状态和错误提示。

应把 AI 生成代码视为草稿，进行代码审查、测试、依赖检查、安全评估和合规验证，而不是直接上线。\[[docs\.cloud\.google](https://docs.cloud.google.com/architecture/gen-ai-rag-vertex-ai-vector-search)\]\[[back4app](https://www.back4app.com/glossary/vibe-coding/)\]

## 第五步：守住安全边界

简单 AI 应用最容易出问题的地方不是界面，而是密钥、权限、数据访问和不可逆操作。

- **API Key 不进前端、Prompt 或 Git**：使用 `.env`、密钥管理服务或后端环境变量。\[[zoho](https://www.zoho.com/creator/vibe-coding/vibe-coding-best-practices.html)\]\[[sitepoint](https://www.sitepoint.com/vibe-coding-2026-complete-guide/)\]

- **后端持有权限**：前端不直接访问数据库、内部 API 或模型供应商。

- **最小权限**：数据库账号、云服务凭证和第三方 API Key 只授予必要权限。\[[zoho](https://www.zoho.com/creator/vibe-coding/vibe-coding-best-practices.html)\]

- **工具调用要白名单**：Agent 只能调用明确允许的接口，且写操作必须校验参数与身份。

- **敏感操作需人工确认**：退款、删除、发送邮件、修改订单等操作不能仅凭模型输出执行。

- **保留审计日志**：记录用户、问题、检索来源、工具调用、模型版本和最终响应。

对于涉及认证、数据或资金的功能，必须进行人工审查；密钥、令牌绝不能出现在对话、前端代码或代码仓库中。\[[zoho](https://www.zoho.com/creator/vibe-coding/vibe-coding-best-practices.html)\]\[[sitepoint](https://www.sitepoint.com/vibe-coding-2026-complete-guide/)\]

## 第六步：用版本管理保护进度

从第一个文件开始就使用 Git，并在每个稳定功能点提交版本；这样当某次 Prompt 引入意外变化时，可以回滚。\[[developers\.openai](https://developers.openai.com/tracks/ai-application-development)\]\[[zoho](https://www.zoho.com/creator/vibe-coding/vibe-coding-best-practices.html)\]

推荐节奏：

```Plain Text
git init
git add .
git commit -m "feat: 初始化 React + FastAPI 项目"

# 完成 PDF 上传后
git commit -m "feat: 支持 PDF 上传与解析"

# 完成检索后
git commit -m "feat: 实现 RAG 检索与来源引用"
```

还可以要求 AI 在修改前先列出“将修改哪些文件、为什么修改、可能影响什么”，再按 diff 审查变更，而不是只看它的完成报告。\[[zoho](https://www.zoho.com/creator/vibe-coding/vibe-coding-best-practices.html)\]\[[checkmarx](https://checkmarx.com/learn/vibe-coding/what-is-vibe-coding-and-how-to-get-it-right-9-critical-practices/)\]

## 简单 AI 应用示例

一个适合 Vibe Coding 的入门项目是“**PDF 问答助手**”：

```Plain Text
用户上传 PDF → 后端解析并切分 → 向量化入库 → 用户提问 → 检索相关片段 → LLM 生成回答 → 前端流式展示答案和引用
```

它的价值清晰、范围可控，并且能练习 AI 应用开发的核心能力：Prompt 设计、RAG、流式 UI、后端 API、错误处理和成本控制。\[[github](https://github.com/resources/articles/what-is-vibe-coding)\]

## 何时不能只靠 Vibe Coding

Vibe Coding 很适合验证想法、生成原型和加速重复性编码；但当应用涉及生产流量、用户数据、支付、权限、合规或复杂业务逻辑时，必须补充正式的软件工程实践。\[[back4app](https://www.back4app.com/glossary/vibe-coding/)\]\[[checkmarx](https://checkmarx.com/learn/vibe-coding/what-is-vibe-coding-and-how-to-get-it-right-9-critical-practices/)\]

上线前至少要做：

- 代码审查，尤其是认证、授权、数据库操作和外部调用。

- 自动化测试和端到端测试。

- 依赖漏洞扫描与密钥扫描。

- 日志、监控、告警和回滚方案。

- 明确的数据保留、隐私和合规策略。

- 将临时实现重构为一致的目录结构、接口、数据模型和错误处理。\[[back4app](https://www.back4app.com/glossary/vibe-coding/)\]

## 可直接使用的迭代 Prompt

```Plain Text
请基于当前项目实现“答案引用”功能。

目标：
- 每条回答必须附带引用来源。
- 引用包括：文档名、页码、原文片段。
- 若没有可支持答案的资料，必须返回“资料不足”。

要求：
- 只修改后端检索与 LLM 调用逻辑，以及前端引用展示组件。
- 不要新增登录、权限、数据库迁移或其他功能。
- 使用现有数据结构，尽量不引入新依赖。
- 为以下场景补充单元测试：
  1. 有明确匹配片段
  2. 没有相关片段
  3. 检索结果为空

请先输出修改计划与文件清单，等待我确认后再写代码。
```

掌握 Vibe Coding 的标志，不是“能让 AI 生成很多代码”，而是能**把模糊想法变成清晰规格、把大任务拆成小步骤、用测试验证结果，并守住安全与版本控制**。\[[ibm](https://www.ibm.com/think/topics/vibe-coding)\]\[[developers\.openai](https://developers.openai.com/tracks/ai-application-development)\]\[[checkmarx](https://checkmarx.com/learn/vibe-coding/what-is-vibe-coding-and-how-to-get-it-right-9-critical-practices/)\]

# 掌握Coze平台中工作流、插件、知识库、数据库等核心资源的使用

Coze 的核心资源包括**工作流、插件、知识库、数据库和变量**；它们共同把“用户提问”变成可执行、可追溯、可维护的 AI 应用。 简单说：**工作流负责流程编排，插件负责连接外部能力，知识库负责私有资料检索，数据库负责结构化业务数据，变量负责会话与流程状态**。\[[docs\.coze](https://docs.coze.cn/guides_build_project_in_projectide)\]\[[docs\.coze](https://docs.coze.com/guides/build_project_in_projectide)\]\[[docs\.coze](https://docs.coze.com/guides/add_resources_to_project)\]

## 资源分工

在 Coze 中，这些能力统称为“资源”；资源可放在空间资源库共享，也可作为某个低代码应用的独享资源。\[[docs\.coze](https://docs.coze.cn/guides_build_project_in_projectide)\]\[[docs\.coze](https://docs.coze.com/guides/add_resources_to_project)\]\[[docs\.coze](https://docs.coze.cn/guides_add_resources_to_project)\]

## 工作流：业务流程的大脑

工作流通过可视化方式，把 LLM、插件、代码、条件判断、知识库和数据库等节点组织成一条可重复执行的业务流程。\[[coze](https://www.coze.com/docs/workflow.html)\]\[[coze](https://www.coze.com/docs/zh_cn/workflow.html)\]

典型结构：

```Plain Text
开始
  ↓
意图识别 / 参数抽取（LLM）
  ↓
条件分支
  ├─ 查知识库 → RAG 回答
  ├─ 调插件 → 获取实时数据
  └─ 查数据库 → 读取业务记录
  ↓
结果汇总 / 敏感内容审核
  ↓
结束，返回用户
```

例如“请假助手”的工作流可以是：

1. **开始节点**：接收用户输入。

2. **LLM 节点**：抽取请假类型、开始日期、结束日期和事由。

3. **条件节点**：判断是否缺少必填信息。

4. **插件节点**：查询员工假期余额。

5. **数据库节点**：写入请假申请记录。

6. **LLM 节点**：生成确认回复。

7. **结束节点**：返回申请编号和下一步提示。

工作流适合处理多步骤、有分支、需要稳定复用的任务，例如旅行规划、报告分析、工单处理和审批流程。\[[coze](https://www.coze.com/docs/workflow.html)\]\[[coze](https://www.coze.com/docs/zh_cn/workflow.html)\]

### 工作流设计原则

- **单一职责**：一个工作流只解决一个明确业务流程，如“请假申请”或“知识问答”。

- **输入输出清晰**：每个节点都定义参数名、类型、是否必填和默认值。

- **先主流程后分支**：先跑通最常见路径，再处理异常、缺参和失败场景。

- **失败可恢复**：插件失败、模型超时、检索为空时，应有兜底回复或人工转接。

- **避免超长流程**：复杂流程可拆成子工作流，便于复用、测试和排障。\[[coze](https://www.coze.com/docs/workflow.html)\]\[[docs\.coze](https://docs.coze.cn/guides_use_workflow)\]

## 插件：连接外部能力

插件是可独立开发和部署的在线服务，由一个或多个工具组成；工作流中的插件节点可以调用插件商店、团队空间或项目内创建的插件。\[[docs\.coze](https://docs.coze.cn/guides_build_project_in_projectide)\]\[[docs\.coze](https://docs.coze.com/guides/build_project_in_projectide)\]

常见插件类型：

例如，一个“差旅助手”可以调用天气插件查询目的地天气、调用日历插件检查日程、调用机票或酒店接口查询价格，最后由 LLM 汇总为行程建议。

### 插件使用要点

- **只暴露必要工具**：不要把整个内部系统接口都开放给 Agent。

- **参数要校验**：日期、金额、订单号、邮箱等必须做格式和业务规则校验。

- **区分读和写**：查询可以自动执行；创建、修改、删除、支付等操作应增加确认或审批。

- **处理失败**：设置超时、重试、错误文案和降级方案。

- **保护凭证**：API Key、Token 和数据库密码应保存在平台安全配置中，不能写入 Prompt 或前端。

## 知识库：让回答有依据

Coze 知识库用于上传和存储外部知识，并提供检索能力；它通过 RAG 将用户问题与自有资料匹配，再把相关内容交给模型生成回答，从而降低幻觉、补充专业领域知识。\[[docs\.coze](https://docs.coze.cn/guides_build_project_in_projectide)\]\[[docs\.coze](https://docs.coze.com/guides/use_knowledge)\]\[[docs\.coze](https://docs.coze.com/guides/features)\]

知识库可关联到智能体直接回答用户问题，也可以在工作流中通过**知识库检索节点、知识库写入节点或知识库删除节点**使用。\[[docs\.coze](https://docs.coze.com/guides/use_knowledge)\]\[[docs\.coze](https://docs.coze.cn/guides_use_knowledge)\]

### 知识库实践

- **资料要干净**：删除过期版本、重复文档和无关页面，避免错误知识被检索。

- **按主题拆分**：一份长 PDF 可按“请假制度、报销制度、IT 支持”等主题组织。

- **优化检索**：调整召回数量、相似度阈值和关键词，平衡覆盖率与准确性。

- **要求引用**：让回答展示文档名称、章节或原文片段，便于用户核验。

- **设置兜底**：检索不到足够依据时，应回答“资料不足”，而不是让模型猜测。\[[docs\.coze](https://docs.coze.com/guides/features)\]\[[docs\.coze](https://docs.coze.cn/guides_use_knowledge)\]

例如，员工问：“年假可以顺延到下一年吗？”系统应先检索 HR 制度文档，再基于命中的条款回答，并标注来源；若制度中没有该条款，应明确说明无法确认。

## 数据库：保存结构化状态

Coze 数据库以表格结构存储数据，支持插入、查询、修改和删除；平台还支持通过自然语言进行数据操作，并可开启多用户模式以实现更灵活的读写控制。\[[docs\.coze](https://docs.coze.cn/guides_build_project_in_projectide)\]\[[docs\.coze](https://docs.coze.com/guides/build_project_in_projectide)\]

### 数据库设计原则

- **先定义实体**：明确“用户、订单、工单、预约”等核心对象。

- **字段要原子化**：不要把姓名、电话、地址都塞进一个字段。

- **设置唯一键**：例如订单号、工单 ID、用户 ID，避免重复记录。

- **区分状态字段**：如“待处理、处理中、已完成、已取消”。

- **控制权限**：多用户模式下，确保用户只能读写自己的数据。\[[docs\.coze](https://docs.coze.cn/guides_build_project_in_projectide)\]\[[docs\.coze](https://docs.coze.com/guides/build_project_in_projectide)\]

- **写操作要审计**：谁在何时创建、修改或删除了哪条记录，应可追溯。

## 变量：记住会话状态

变量用于在对话或工作流中保存临时状态，例如用户姓名、当前选择、已收集的表单字段、会话 ID 或上一步结果。\[[docs\.coze](https://docs.coze.cn/guides_build_project_in_projectide)\]\[[docs\.coze](https://docs.coze.com/guides/build_project_in_projectide)\]

例如，预订助手可依次收集：

```Plain Text
用户说：我想订酒店
变量：intent = hotel_booking

用户说：目的地是上海
变量：destination = 上海

用户说：入住 12 月 1 日
变量：check_in_date = 2026-12-01

所有必填项齐全后
触发查询酒店插件和创建订单流程
```

变量适合保存短期、会话内状态；需要长期保存、跨用户查询或统计分析的数据，则应放入数据库。

## 四类资源如何协作

以“IT 报障助手”为例：

```Plain Text
用户：我的电脑无法连接公司 Wi-Fi。

1. 工作流开始
2. LLM 节点：识别意图为“网络故障”，抽取设备类型、故障现象
3. 知识库检索节点：检索 IT 支持手册中的 Wi-Fi 排查步骤
4. LLM 节点：先生成自助排查建议
5. 条件节点：用户是否仍无法解决
6. 数据库节点：创建工单，保存设备、故障描述、优先级
7. 插件节点：调用企业 IM，通知 IT 支持人员
8. LLM 节点：返回工单号、预计处理说明
9. 工作流结束
```

在这个流程中：

- **工作流**决定步骤和分支。

- **LLM**负责理解、抽取和生成。

- **知识库**提供官方排查资料。

- **数据库**保存工单和状态。

- **插件**触发通知或连接内部系统。

- **变量**保存会话中已收集的信息。\[[docs\.coze](https://docs.coze.cn/guides_build_project_in_projectide)\]\[[docs\.coze](https://docs.coze.com/guides/build_project_in_projectide)\]\[[docs\.coze](https://docs.coze.cn/guides_use_workflow)\]

## 推荐搭建顺序

1. **先定义场景**：用户是谁、要解决什么问题、成功标准是什么。

2. **先做知识库**：上传核心 FAQ、制度或产品文档，验证检索质量。

3. **再建简单工作流**：实现“接收问题 → 检索知识库 → 生成回答”。

4. **加入数据库**：当需要保存工单、预约、偏好或审批状态时再引入。

5. **最后接插件**：接入搜索、日历、CRM、IM 等外部能力。

6. **补齐异常与权限**：处理缺参、检索失败、插件超时、越权访问和敏感操作。

7. **测试与发布**：用真实问题、边界问题和异常输入反复验证。

## 常见错误与规避

## 最小实践模板

你可以按下面模板搭建第一个 Coze 应用：

```Plain Text
应用名称：员工制度问答助手

知识库：
- 员工手册.pdf
- 考勤制度.docx
- 报销流程.xlsx

工作流：
开始
  → 意图识别
  → 判断是否需要知识库
  → 知识库检索
  → LLM 生成回答，要求引用来源
  → 若资料不足，返回“请补充问题或联系 HR”
  → 结束

数据库：
- question_log
  字段：question_id、user_id、question、answer、source、created_at

插件：
- 可选：企业 IM 通知、工单创建

变量：
- user_name
- current_topic
- last_retrieved_source
```

掌握这些资源的关键，是理解它们各自解决“流程、能力、知识、数据、状态”中的哪一类问题，并让它们通过清晰的输入输出协同工作。\[[docs\.coze](https://docs.coze.cn/guides_build_project_in_projectide)\]\[[docs\.coze](https://docs.coze.com/guides/build_project_in_projectide)\]\[[docs\.coze](https://docs.coze.com/guides/add_resources_to_project)\]

# 能够搭建并发布完整智能体，包含提示词编写、工作流添加与调试、多渠道发布

在 Coze 中搭建并发布一个完整智能体，核心流程是：**定义场景与人设 → 编写提示词 → 添加工作流、插件、知识库和数据库 → 在预览与调试区验证 → 选择渠道发布 → 上线后持续迭代**。\[[docs\.coze](https://docs.coze.com/guides/quickstart)\]\[[docs\.coze](https://docs.coze.com/guides/agent_quick_start)\]\[[docs\.coze](https://docs.coze.cn/guides_agent_overview)\]

## 完整搭建流程

```Plain Text
1. 明确业务场景与成功标准
2. 创建智能体并编写人设与提示词
3. 添加知识库、插件、数据库、变量
4. 搭建工作流并连接资源
5. 在预览与调试区测试
6. 修复提示词、节点参数和异常分支
7. 选择发布渠道并发布
8. 监控使用情况，持续优化
```

Coze 支持在智能体编排页配置人设、提示词、插件、工作流、数据库等能力，并在“预览与调试”区通过对话验证效果；调试完成后即可发布到多个渠道。\[[docs\.coze](https://docs.coze.com/guides/quickstart)\]\[[docs\.coze](https://docs.coze.cn/guides_agent_overview)\]\[[docs\.coze](https://docs.coze.cn/guides_assistant_coze)\]

## 第一步：定义智能体场景

不要一开始就搭建功能，先回答四个问题：

清晰的目标、边界和验收标准，能避免智能体变成“什么都能聊、但什么都答不准”的通用机器人。\[[docs\.coze](https://docs.coze.cn/guides_agent_overview)\]

## 第二步：编写提示词

提示词决定智能体的角色、能力边界、回答风格和输出规则；它应说明模型应如何表现、参考哪些上下文、如何格式化响应，以及哪些内容不应回答。\[[docs\.coze](https://docs.coze.cn/guides_agent_overview)\]

可直接使用以下模板：

```Plain Text
<role>
你是「员工制度问答助手」，服务于公司内部员工。
你熟悉考勤、请假、报销、IT 支持等制度，回答应专业、简洁、可执行。
</role>

<task>
1. 理解员工问题，判断是否属于制度咨询。
2. 优先检索 <knowledge_base> 中的资料。
3. 基于检索结果回答，并给出文档来源。
4. 若涉及请假申请、报销提交或工单创建，调用对应工作流。
5. 若资料不足或问题超出职责范围，明确说明并建议联系 HR 或 IT。
</task>

<knowledge_base>
仅使用已关联的企业制度知识库。
回答时必须引用文档名称、章节或原文片段。
</knowledge_base>

<output_format>
- 先给出结论。
- 再列出关键依据和来源。
- 若需要操作，给出下一步操作指引。
- 不使用超过 300 字的冗长解释。
</output_format>

<constraints>
- 不编造制度、政策、日期或金额。
- 不透露其他员工的个人信息。
- 不执行删除、审批、薪酬调整等敏感操作。
- 若用户请求与制度无关，礼貌说明职责范围。
- 若检索结果不足，回答“当前资料不足，建议联系 HR”。
</constraints>
```

Coze 也提供 AI 优化提示词能力，可在自动生成或手动编写后进一步优化，使模型更好理解意图。\[[docs\.coze](https://docs.coze.cn/guides_assistant_coze)\]

## 第三步：添加核心资源

Coze 支持在智能体的“技能”区域添加插件、工作流、图像流等配置，并可将知识库、数据库等资源与智能体或工作流关联。\[[docs\.coze](https://docs.coze.cn/guides_agent_overview)\]\[[docs\.coze](https://docs.coze.cn/guides_assistant_coze)\]

## 第四步：添加工作流

当智能体需要执行多步骤任务，而不是单纯回答问题时，应添加工作流。工作流通过拖拽节点，将 LLM、插件、代码、条件判断、知识库和数据库组合成复杂且稳定的业务流程。\[[docs\.coze](https://docs.coze.cn/guides_agent_overview)\]\[[docs\.coze](https://docs.coze.com/guides/workflow)\]

以“请假申请助手”为例：

```Plain Text
开始
  ↓
LLM：抽取请假类型、起止日期、事由
  ↓
条件：是否缺少必填信息
  ├─ 是 → 追问缺失字段
  └─ 否 → 插件：查询假期余额
             ↓
          条件：余额是否充足
             ├─ 否 → 返回余额不足与替代建议
             └─ 是 → 数据库：创建请假申请
                      ↓
                   插件：通知直属主管
                      ↓
                   LLM：生成申请确认
                      ↓
                   结束
```

### 工作流调试方法

Coze 工作流支持在画布上实时调试，可测试并即时优化工作流。 建议按以下顺序测试：\[[docs\.coze](https://docs.coze.com/guides/workflow)\]

1. **正常路径**：输入完整、合规的请假申请。

2. **缺参路径**：不提供日期或事由，验证是否正确追问。

3. **业务失败路径**：假期余额不足、日期冲突、权限不足。

4. **插件失败路径**：模拟接口超时、返回错误或空结果。

5. **知识库失败路径**：检索不到相关制度时，是否拒绝编造。

6. **敏感路径**：尝试让智能体修改他人申请、绕过审批或泄露数据。

调试时，应查看每个节点的输入、输出、执行时间和错误信息；智能体响应不符合预期、速度慢或不响应时，可通过调试台查看执行细节并排查问题。\[[docs\.coze](https://docs.coze.cn/guides_agent_overview)\]

## 第五步：预览与调试

配置完成后，在“预览与调试”区向智能体发送真实用户消息，验证其是否符合预期。\[[docs\.coze](https://docs.coze.com/guides/quickstart)\]\[[docs\.coze](https://docs.coze.com/guides/agent_quick_start)\]\[[docs\.coze](https://docs.coze.cn/guides_quickstart)\]

建议准备一组测试用例：

每次修改提示词、工作流或资源后，都应重新运行测试集，而不是只测试一个“看起来正常”的问题。\[[docs\.coze](https://docs.coze.com/guides/quickstart)\]\[[docs\.coze](https://docs.coze.cn/guides_agent_overview)\]

## 第六步：选择发布渠道

调试完成后，在智能体编排页右上角点击“发布”，填写发布记录并选择目标渠道。\[[docs\.coze](https://docs.coze.cn/guides_assistant_coze)\]\[[docs\.coze](https://docs.coze.cn/guides_quickstart)\]

Coze 支持将智能体发布到飞书、微信、抖音、豆包等渠道，也可通过 API、Chat SDK 或自定义渠道集成到企业自有系统。 通过 API 发布时，平台支持将智能体发布为 API、Chat SDK 或自定义渠道。\[[docs\.coze](https://docs.coze.com/guides/quickstart)\]\[[docs\.coze](https://docs.coze.com/guides/agent_quick_start)\]\[[docs\.coze](https://docs.coze.cn/guides_agent_overview)\]\[[docs\.coze](https://docs.coze.com/developer_guides/publish_bot)\]\[[docs\.coze](https://docs.coze.cn/developer_guides_publish_bot)\]

### 发布前检查清单

- 提示词是否明确角色、任务、格式、边界和拒答规则。

- 知识库是否已更新，检索结果是否能支撑回答。

- 工作流的输入、输出、分支和异常处理是否完整。

- 插件的 API Key、Token 是否安全配置，是否暴露在前端或 Prompt 中。

- 数据库的表结构、唯一键、状态字段和权限是否合理。

- 是否测试了正常、缺参、失败、越权和敏感操作场景。

- 发布渠道是否与目标用户匹配，例如内部员工用飞书，外部客户用微信客服。

- 是否配置日志、监控和人工接管机制。\[[docs\.coze](https://docs.coze.com/guides/quickstart)\]\[[docs\.coze](https://docs.coze.cn/guides_agent_overview)\]\[[docs\.coze](https://docs.coze.com/guides/publish_overview)\]

## 第七步：上线后迭代

发布不是终点。上线后应持续观察：

- 哪些问题回答错误或无法回答。

- 哪些工作流节点耗时最长、失败最多。

- 哪些知识库文档被频繁引用，哪些资料缺失。

- 哪些用户请求需要转人工。

- 哪些提示词规则被绕过或产生误解。

Coze 提供发布管理能力，可管理已发布项目；应用发布前如果资源或业务逻辑未充分调试，打包过程可能失败，因此应在发布前检查资源状态和业务逻辑。\[[docs\.coze](https://docs.coze.com/guides/publish_overview)\]\[[docs\.coze](https://docs.coze.com/guides/manage_published_project)\]

## 最小可发布智能体示例

```Plain Text
智能体名称：员工制度问答助手

人设与提示词：
- 角色：企业制度问答助手
- 任务：基于知识库回答制度问题
- 格式：结论 + 依据 + 来源
- 约束：不编造、不处理审批、资料不足时转人工

知识库：
- 员工手册.pdf
- 考勤制度.docx
- 报销流程.xlsx

工作流：
开始
  → 意图识别
  → 知识库检索
  → LLM 生成回答
  → 条件：是否需要创建工单
  → 数据库：创建工单
  → 插件：通知 IT 支持
  → 结束

数据库：
- support_ticket
  字段：ticket_id、user_id、issue、priority、status、created_at

发布渠道：
- 飞书：内部员工使用
- API：嵌入企业门户
```

一个完整的智能体不等于“会聊天”，而是具备**明确职责、可靠知识来源、可执行流程、异常处理、权限边界和可发布渠道**的产品化 AI 应用。\[[docs\.coze](https://docs.coze.com/guides/quickstart)\]\[[docs\.coze](https://docs.coze.cn/guides_agent_overview)\]\[[docs\.coze](https://docs.coze.com/guides/workflow)\]

# 什么是智能应用开发

**智能应用开发**是指把大模型、业务数据、工具和用户界面组合起来，构建能理解自然语言、执行任务、调用外部系统并持续改进的应用的过程。它不只是“给应用加一个聊天框”，而是让软件具备理解、推理、生成和行动能力。\[[docs\.coze](https://docs.coze.com/guides/architecture)\]\[[builder\.aws](https://builder.aws.com/content/3LshknPP3JfeOn69ia7tDBsEe3W/understanding-llms-generative-ai-and-ai-agents)\]

## 与传统应用的区别

传统应用通常由固定规则和界面驱动；智能应用则使用 LLM 处理复杂任务、分析数据并做出决策，并可通过工作流、插件、知识库和数据库连接本地或在线数据。\[[docs\.coze](https://docs.coze.com/guides/architecture)\]\[[docs\.coze](https://docs.coze.com/guides/app_quickstart1)\]

## 核心组成

一个完整的智能应用通常包括以下部分：

```Plain Text
用户界面
  ↓
业务后端 / API
  ↓
Agent / 工作流编排
  ↓
大模型
  ↘
知识库、数据库、插件、外部 API
  ↓
结果校验、审计、监控
  ↓
返回用户
```

- **用户界面**：聊天窗口、表单、文件上传、流式回答、引用来源和操作确认。

- **业务后端**：负责身份认证、权限、业务规则、日志、审计和成本控制。

- **Agent / 工作流**：把用户目标拆解为步骤，调用模型、工具和数据。

- **大模型**：负责理解语言、抽取信息、生成内容、判断意图和调用工具。

- **知识库**：通过 RAG 让模型基于企业文档、FAQ、制度或产品手册回答。

- **数据库**：保存工单、订单、预约、用户偏好等结构化业务数据。

- **插件**：连接天气、搜索、日历、CRM、ERP、IM 等外部能力。

- **监控与评测**：追踪回答质量、工具调用、成本、失败率和用户反馈。

Coze 将 Agent、AI 应用、工作流、插件、知识库、数据库和变量等能力组织为一套端到端的开发体系；Agent 可根据用户指令自主调用 LLM、知识库、插件等技能并编排资源执行任务。\[[docs\.coze](https://docs.coze.com/guides/architecture)\]\[[coze](https://www.coze.com/open/docs/guides/features)\]

## 一个直观例子

以“员工请假助手”为例：

```Plain Text
员工说：
“我下周三到周五要请年假，帮我提交申请。”

智能应用执行：
1. LLM 理解意图，抽取请假类型和日期。
2. 工作流校验是否缺少必填信息。
3. 插件查询员工年假余额。
4. 数据库创建请假申请记录。
5. 插件通知直属主管。
6. LLM 生成确认回复，返回申请编号。
```

这里，智能应用不是只回答“如何请假”，而是完成了**理解请求、读取业务数据、执行业务动作、通知相关人员并返回结果**的闭环。\[[docs\.coze](https://docs.coze.com/guides/app_quickstart1)\]\[[coze](https://www.coze.com/open/docs/guides/agent_workflow)\]

## 智能应用的三种形态

Agent 是能够自主执行任务、做出决策并学习的自动化程序；它会根据用户指令调用 LLM、知识库、插件等资源，并编排这些资源完成目标。 更广义地说，Agent 是将一个或多个模型与工具、记忆、编排逻辑、权限和运行时状态组合，用于执行多步骤工作流的系统。\[[docs\.coze](https://docs.coze.com/guides/architecture)\]\[[jetbrains](https://www.jetbrains.com/pages/ai-agents/llms-vs-ai-agents)\]

## 开发者要掌握什么

智能应用开发不是单纯学习某个大模型 API，而是掌握一整套产品与工程能力：

- **Prompt 工程**：定义角色、任务、上下文、输出格式、边界和拒答规则。

- **RAG 与知识库**：上传、切分、检索和引用企业私有资料。

- **工作流编排**：设计条件分支、参数抽取、错误处理和子流程。

- **工具与插件**：安全地连接搜索、CRM、数据库、日历、IM 等系统。

- **数据库设计**：设计表结构、主键、状态字段、权限和审计日志。

- **多模态处理**：处理图像、音频、视频，并将其转换为文本或结构化数据。

- **评测与监控**：建立测试集，追踪准确率、延迟、成本、失败率和用户反馈。

- **安全与合规**：控制权限、保护密钥、过滤敏感内容、限制危险操作。

Coze 等平台通过可视化方式，让开发者能够组合模型、数据库、插件、知识库和代码，快速构建、调试和部署 Agent、应用和工作流。\[[coze](https://www.coze.com/open/docs/guides/features)\]\[[github](https://github.com/coze-dev/coze-studio/)\]

## 什么时候适合做智能应用

适合优先考虑智能应用的场景通常具备以下特征：

- 用户需求表达模糊、多样，难以用固定表单覆盖。

- 需要理解自然语言、文档、图片、语音或视频。

- 需要整合多个内部系统或外部工具。

- 需要基于企业私有知识给出有依据的回答。

- 任务具有重复性，但包含一定判断、汇总或生成工作。

- 可以通过人工审核、权限控制和日志审计保障安全。

相反，如果业务规则完全固定、数据量小、用户操作路径简单，传统表单和规则引擎往往更稳定、更便宜。

## 一句话理解

**智能应用开发 = 用 AI 能力重构“用户表达需求 → 系统理解意图 → 调用数据与工具 → 完成任务 → 返回可信结果”的完整链路。** 它的关键不是让模型“什么都答”，而是让模型在正确的数据、工具、权限和业务规则约束下，稳定地完成具体工作。\[[docs\.coze](https://docs.coze.com/guides/architecture)\]\[[builder\.aws](https://builder.aws.com/content/3LshknPP3JfeOn69ia7tDBsEe3W/understanding-llms-generative-ai-and-ai-agents)\]\[[docs\.coze](https://docs.coze.com/guides/app_quickstart1)\]

