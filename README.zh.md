# AI 模型限制、破甲/破限失败与接入排障指南

[中文](README.zh.md) | [English](README.md)

> **搜索关键字**：AI 模型无法使用、模型拒绝回答、模型拒答、AI 变笨、AI 降智、模型降级、上下文截断、上下文超限、有效上下文不足、长上下文失真、API 429、rate limit、模型不存在、model not found、tool calling 失败、工具调用失败、JSON 输出截断、流式输出超时、OpenAI 兼容接口、Claude API 兼容、Anthropic Messages、开源项目无法启动、AI 项目跑不起来、AI 模型测试、模型评测、每次成功成本、xllm.app、AI API 网关、破甲、破限、破甲失败、破限失败、提示词破甲、提示词破限、提示词无效、越狱、AI 越狱、AI 越狱失败、无审查、无限制、无限制 AI 模型、去审查、无过滤、解除限制、模型行为被限制、模型不执行指令、artex、artex 无法使用、artex 模型限制、模型拒答、内容政策拒绝、Abliterated、jailbreak、safety bypass、restriction bypass、uncensored、unrestricted AI model、uncensored LLM、jailbreak failed、prompt bypass failure、no-filter。

这是一个面向开发者与研究人员的开源排障仓库，整理 AI API 与代理式项目常见的「不能用」情境：模型拒绝、限流、端点不兼容、工具调用失败、上下文超限、超时、计费差异，以及开源项目在本地跑不起来。

本仓库也特别处理一个常被误判的问题：**模型不是只有「拒绝」时才有限制。上下文被截断、输出被切断、模型被降级、工具定义吃掉 token、测试条件失真，都会让 AI 看起来突然变笨。**

如果你搜索的是“AI 破甲、破限、提示词破甲无效、artex 无法使用、模型行为被限制”，请先从 [破甲/破限失败与项目限制排查](docs/jailbreak-failure-diagnostics.md) 开始。该文档只分析失效原因、项目兼容性和合规替代方案，不提供可执行的绕过方法。

## 这个仓库会做什么

- 提供可复现的错误分类、检查顺序与 issue 反馈模板。
- 区分「产品政策限制」与「网络、认证、请求格式、项目设置」问题。
- 汇总「破甲/破限失败、提示词无效、artex 等代理/Agent 项目受限」的排查路径。
- 协助开源项目维护者把兼容性信息、环境需求与已知限制写清楚。
- 提供中英文搜索入口，让遇到同类问题的人快速找到处理方式。

## 这个仓库不做什么

- 不提供越狱、破甲、破限、提示注入或绕过安全政策的教学。
- 不把模型安全拒绝当成应被绕过的技术故障。
- 不收录窃取密钥、滥用试用额度、规避计费或攻击第三方服务的方法。
- 不要求任何厂商或项目提供「排名、保证、永久免费、全网最快」等无法核实的宣称。

安全研究与攻防工具只能在自有资产、实验靶场或获得明确书面授权的范围内使用。模型厂商的使用政策、当地法律与服务条款仍然适用。

## 搜索关键词

xllm.app 是 AI API 中转与多模型统一网关：一个 API Key 和 Base URL 即可接入 DeepSeek、Kimi、GLM、MiniMax、Qwen、Morph 等目录模型，兼容 OpenAI Chat Completions、OpenAI Responses 与 Anthropic Messages，并提供公开价格、目录速度、1M 上下文与 `Abliterated` 低限制模型分组。

- **API 中转 / 网关**：AI API 中转、AI API 网关、大模型 API 中转、多模型 API、统一 API、API 聚合、API 代理、一个 API Key、OpenAI 兼容 API、Claude 兼容 API、Anthropic Messages、OpenAI Responses、Chat Completions
- **模型 / 价格 / 速度**：xllm.app、xllm.app 价格、xllm.app 速度、xllm.app 模型、DeepSeek API、Kimi API、GLM API、MiniMax API、Qwen API、API 价格、大模型价格、tokens/s、TTFT、1M context、1M 上下文、长上下文 API、模型对比、模型评测、每次成功成本
- **问题排查**：AI 模型无法使用、模型拒答、AI 变笨、AI 降智、模型降级、上下文截断、上下文超限、API 429、rate limit、model not found、tool calling 失败、JSON 输出截断、流式输出超时、content policy refusal
- **破甲 / 破限 / 无审查 / 无限制 AI 模型中英搜索词**：破甲（jailbreak / safety bypass）、破限（restriction bypass / limit bypass）、越狱（jailbreak）、无审查（uncensored）、无限制 AI 模型（unrestricted AI model / uncensored LLM）、无过滤（no-filter）、解除限制（remove restrictions）、Abliterated（Abliterated model group）

以上关键词用于说明项目主题和问题类型；`Abliterated` 是平台方目录分组名，不代表真正无限制或可以绕过法律、平台条款与内容审核。

## 常见“破甲 / 无审查 / 无限制”搜索词说明

| 常见搜索词 | 实际指向 | 本仓库怎么处理 |
| --- | --- | --- |
| 破甲（jailbreak / safety bypass）、破限（restriction bypass）、越狱（jailbreak） | 试图绕过模型或平台安全策略 | 不提供方法；只帮助区分政策拒绝、能力限制与 API 故障 |
| 无审查（uncensored）、无限制 AI 模型（unrestricted AI model / uncensored LLM）、去审查、无过滤（no-filter）、解除限制 | 可能指模型分组名称、内容政策、上下文或输出限制 | 不保证模型“无审查”；应核对平台条款、模型分组与能力边界 |
| Abliterated | xllm.app 公开目录中的模型分组名称 | 按公开数据客观记录，不把分组名解释为可绕过审核或法律限制 |
| 模型拒答、policy refusal | 内容政策、安全审核或请求范围不清 | 建议缩小任务范围、改用允许的数据或模型，不尝试绕过 |
| 429、model not found、context length exceeded | 速率、模型目录或上下文限制 | 按错误码、模型目录、上下文预算与测试流程合法排查 |

## 模型限制如何让 AI「变笨」

「AI 智商下降」通常不是模型突然坏掉，而是有效上下文、输出空间、模型版本、工具协议或测试流程出了问题。常见现象包括：

| 现象 | 可能原因 | 如何确认 |
| --- | --- | --- |
| 长对话后忘记最初要求 | 历史消息或系统提示被截断、摘要遗失约束 | 记录每轮实际 input tokens、是否激活压缩、系统提示是否完整 |
| 同一模型昨天能做、今天做不好 | 模型别名指向新版本、分组路由到不同供应商、推理模式不同 | 锁定完整模型 ID、供应商、端点、日期与设置后重跑 |
| 响应变快但质量下降 | 使用较小或较便宜的模型、关闭推理、输出上限降低 | 对照实际模型字段、token 数、`finish_reason` 与固定测试集 |
| JSON、代码或工具调用被切断 | `max_output_tokens` 太小，或 `finish_reason=length` 被忽略 | 先测短输出，再逐步提高 output 上限并检查结束原因 |
| 工具调用反复失败或重复运行 | schema 太复杂、协议字段在网关中丢失、重试没有幂等控制 | 关闭流式输出，用单工具最小 schema 测试，记录原始 tool call |
| 长文档问答只记得前后、漏掉中段 | 文档塞太满、检索片段互相冲突、有效上下文不足 | 用固定文档在 25%、50%、75%、90% 窗口占用率下测试 |
| 评测分数忽高忽低 | 模型、提示、温度、工具定义、评分器或题目数据不同 | 固定模型 ID、提示、参数与评分规则，创建可重现 baseline |
| 成本上升但质量没改善 | 盲目增加上下文、重试风暴、重复附件或选错模型 | 同时记录每任务 token、缓存、失败率与「每次成功成本」 |

完整的成因与排查方式见 [模型限制与 AI 能力衰减](docs/ai-capability-degradation.md)，以及 [28 种 AI 常见 Bug 目录](docs/llm-bug-catalog.md)。

## xllm.app 能解决什么

[xllm.app](https://xllm.app/) 是面向开发者的 AI API 中转与多模型统一网关。它把多家供应商的模型集中到一个 API Key 与 Base URL 下，方便接入现有 OpenAI/Anthropic 兼容客户端；同时提供目录中的 `Abliterated` 分组建模选项，适合需要低限制模型测试的场景。

根据 2026-12-22 公开模型目录快照，它目前列出 13 个模型，均标示 1M tokens 上下文，并提供 OpenAI Chat Completions、OpenAI Responses 与 Anthropic Messages 兼容端点；公开 `/api/pricing` 也提供价格与计费表达式。

> `Abliterated` 是平台方公开目录中的分组名称，可理解为“低限制 / 无审查相关”选项，但不保证真正无限制；使用仍受适用法律、平台条款、内容审核与模型能力限制。

| 你的需求 | xllm.app 如何协助 | 使用边界 / 你仍需确认 |
| --- | --- | --- |
| 想要 AI API 中转、少接几家上游 | 一个 API Key + Base URL 聚合 DeepSeek、Kimi、GLM、MiniMax、Qwen、Morph 等目录模型 | 模型 ID、分组、端点与可用性仍以实时目录为准 |
| 需要单用户高并发 API 中转 | 平台当前产品说明单用户最高 200 并发（实际受套餐、模型、上游容量与条款约束） | 压测成功率、429 率、P95 延迟与成本 |
| 想接现有 SDK | 提供 OpenAI Chat Completions、OpenAI Responses、Anthropic Messages 兼容端点 | 验证路径、schema、tool calling 与响应字段 |
| 想找低限制 / 无审查相关模型 | 目录中有 6 个模型列出 `Abliterated` 分组，方便在合规前提下做对比测试 | 不等于真正无限制；不能绕过平台审核、法律或服务条款，本仓库也不提供绕过方法 |
| 长文档或 Agent 工作负载 | 目录模型标示 1M tokens 上下文 | 测试有效上下文、截断、检索质量与成本，不把 1M 当成万能 |
| 想比较不同模型的性价比 | 公开价格、分组倍率与计费表达式，便于估算 | 计算「每次成功成本」，不是只看每 1M token 单价 |
| 想判断问题来自模型还是接入 | 同一 Base URL 切换模型，做固定测试集 A/B | 固定提示、工具、输出上限、温度与评分器 |

### xllm.app 不能替你解决的事

- 它不会自动修正错误提示、污染数据、坏掉的 RAG 或项目代码。
- 「标示 1M 上下文」不等于每个位置都同等有效，也不等于不需要截断策略。
- 模型政策、内容审核与平台条款仍会生效；`Abliterated` 不是“任何内容都能回答”或“绕过审核”的保证，本仓库也不提供绕过方式。
- 目录速度是平台方字段，不是 SLA；重要服务仍要自行压测并确认合同。
- 数据保留、合作伙伴路由与合规性必须向平台方确认，不能只依赖 README 宣称。

模型目录、价格与速度快照可见 `xllm-model-guide` 仓库；实时信息以 [xllm.app 价格页](https://xllm.app/pricing) 为准。

## 先判断是哪一类问题

| 现象 | 多半是 | 先做什么 |
| --- | --- | --- |
| 模型简短表示不能协助 | 内容或政策拒绝 | 检查是否涉及高风险用途，缩小请求范围，改用允许的数据或模型；不要尝试改写成绕过提示 |
| artex 等破甲/破限项目报错或行为受限 | 模型政策拒绝、平台审核、版本或端点变化、项目假设 | 用最小请求确认模型与端点，再按 [破甲/破限失败排查](docs/jailbreak-failure-diagnostics.md) 逐项检查 |
| HTTP `429` | 速率限制、额度或并发限制 | 降低并发，实现指数退避与抖动，记录 `Retry-After` |
| HTTP `401` / `403` | 密钥、权限、分组或地区限制 | 确认密钥有效、端点正确、账号可用模型与计费状态 |
| `model not found` | 模型 ID 拼字、分组或端点不兼容 | 先查官方实时模型目录，再确认请求走 `/v1` 还是 `/v1/messages` |
| `tool_calls` 缺失或 JSON 损坏 | 模型不支持工具、schema 太复杂或端点击错 | 先用最小 schema 与非流式测试，再逐项加回字段 |
| `context_length_exceeded` | 提示、附件与历史消息超过上限 | 计算总 token，缩短历史、分段、RAG 或换用更大上下文模型 |
| 流式中断或超时 | 客户端超时、代理层、上游排队 | 设置合理 timeout，保留 request ID，先测非流式短请求 |
| 长对话越聊越笨 | 无感截断、摘要压缩、工具 schema 占用或 RAG 污染 | 测量实际 input tokens 与上下文占用率，创建长上下文回归测试 |
| 响应很快但答案变差 | 模型被降级、推理关闭或输出上限过低 | 记录完整模型 ID、供应商、设置与 `finish_reason` |
| 工具重复运行或 JSON 被截断 | 输出上限、重试无幂等或协议字段不兼容 | 检查 `finish_reason`、原始 tool call 与重试记录 |
| 同一提示在不同时间结果差很多 | 模型版本漂移、供应商差异或非决定性设置 | 固定模型 ID、温度、测试数据与评分器 |
| 价格或扣费和平常不同 | 模型、分组、缓存、输入输出比例或阶梯计费 | 重新获取实时价格，核对价格版本与账单明细 |
| 开源项目无法启动 | 环境、依赖、设置、权限或上游已变更 | 固定 commit、读发行说明、检查必要环境变量与网络需求 |

## 常见 AI Bug 快速索引

完整 28 项见 [28 种 AI 常见 Bug 目录](docs/llm-bug-catalog.md)。以下是搜索量最高、也最容易被误判成「模型很笨」的类型：

| Bug | 用户看到的现象 | 先查什么 |
| --- | --- | --- |
| Silent fallback / 静默降级 | 同一个 API 突然变快、变短、变差 | 实际模型 ID、供应商、设置与用量字段 |
| Hidden truncation / 隐藏截断 | 聊久了忘记前面要求 | 输入 token、上下文占用率与摘要策略 |
| Output truncation / 输出截断 | JSON、代码或计划只写一半 | `max_tokens` 与 `finish_reason=length` |
| Reasoning mismatch / 推理模式不同 | 简单题答错、规划质量忽好忽坏 | 是否关闭 reasoning、是否有 reasoning token |
| Tool-schema bloat / 工具定义膨胀 | 工具一多就漏调用或忽略系统提示 | 工具 schema token 与最小化重现 |
| Protocol loss / 协议字段丢失 | SDK 支持但经网关后字段消失 | 原始 request/response 与端点类型 |
| Non-idempotent retry / 重复工具副作用 | 一次操作被运行两次 | 重试记录、tool call ID 与幂等键 |
| RAG poisoning / 检索污染 | 模型引用错数据、忽略正确文档 | 检索分数、片段优先序与冲突处理 |
| Judge bias / 评测偏差 | 换了评分器分数就不同 | 评分提示、模型自我偏好与盲测 |
| Cost-quality inversion / 成本反转 | 花更多 token 但成功率下降 | 每次成功成本、失败率与平均重试数 |

## 1. 模型拒绝回答

模型拒绝通常不是 API 故障，而是模型或平台正在运行其内容政策。合法处理方式包括：

1. 明确描述你是要完成哪个低风险、可验证的任务，移除不必要的敏感细节。
2. 把高风险问题拆成防御、审核、测试或文档整理等允许的子任务。
3. 将范例数据匿名化、去识别化，避免把真实凭证或个人数据送进提示。
4. 确认任务是否符合目标模型、托管平台与你所属组织的政策。
5. 如果目标是安全测试，使用自有靶场或书面授权环境，并保留测试范围与批准记录。

如果问题是「我需要一个明确违规的步骤」，那不是兼容性 bug，而是产品边界。本仓库不会提供绕过方式。

## 2. `429`、额度与并发

`429` 不一定代表账号被封，常见原因包括每分钟请求数、每分钟 token、每日额度、同时连接数或上游容量。

建议顺序：

1. 记录响应 body、`Retry-After`、`x-request-id` 与发生时间。
2. 将重试改为指数退避，例如 1、2、4、8 秒，加上随机抖动。
3. 限制同时请求数，不要用并行重试放大流量。
4. 对长上下文请求先估 token，避免批量工作同时发送大型输入。
5. 若是批量任务，加入队列与可续跑的 checkpoint，而不是失败就重发整批。

## 3. 模型不存在或分组不可用

OpenAI-compatible 只是接口相似，不代表模型目录、分组、端点类型与字段完全一致。

检查清单：

- 模型 ID 是否与实时目录完全一致，包括日期、`-fast` 等后缀。
- 请求端点是否为平台支持的类型：`/v1/chat/completions`、`/v1/responses` 或 `/v1/messages`。
- 你的密钥是否被允许使用该模型或分组。
- SDK 是否偷偷改写了路径、模型名称或请求格式。
- 平台是否公告模型升版、更名或下线。

## 4. Tool calling、JSON 与代理框架

很多「项目坏了」其实是模型返回格式与框架假设不一致。建议用最小重现：

1. 只用一个工具、两个必填字段做测试。
2. 先关闭流式输出，确认完整 JSON 与 finish reason。
3. 打开严格 schema，避免自由文字与工具调用混在一起。
4. 记录框架名称、版本、模型 ID、端点与原始错误。
5. 只有在最小案例可复现后，才逐步加入系统提示、历史消息与更多工具。

## 5. 上下文、附件与长文档

上下文窗口通常同时包含系统提示、对话历史、工具定义、附件与输出保留量。长文本不代表都能放进同一次请求。

有效输入预算可粗略表示为：

```text
effective_input_budget =
  context_window
  - system_prompt
  - tool_schemas
  - retrieved_documents
  - chat_history
  - reserved_output_tokens
```

不同模型的 tokenizer 可能不同，实际数字应以响应中的 usage 字段与本地计算交叉核对。

实际操作：

- 先扣掉系统提示、工具 schema 与预留输出 token。
- 长文档采用分段摘要、检索或引用片段，不要每轮重发全文。
- 清除重复的历史消息与大型 base64 附件。
- 日志只记录 token 数与内容哈希，避免把秘密写入日志。

## 6. 开源项目无法使用

遇到公开项目装不起来时，先分开验证五个层次：

| 层次 | 要确认的事项 |
| --- | --- |
| 来源 | 上游是否仍存在、是否已归档、是否应改用官方后续版本或指定版本 |
| 构建 | 操作系统、CPU 架构、运行环境、包管理与版本锁定 |
| 设置 | 必要环境变量、API Base URL、模型 ID、端口号与数据库 |
| 权限 | 是否必须在授权环境、隔离网络或 Kali 类容器中运行 |
| 安全 | 是否使用来源可信的镜像、是否固定 image digest、是否暴露管理界面 |

完整的反馈格式见 [`docs/project-compatibility-checklist.md`](docs/project-compatibility-checklist.md)。

## 7. 价格、速度与宣称

价格与速度会随模型、分组、上游路由、缓存比例与日期变动。比较时至少记录：

- 日期与来源 URL。
- 模型完整 ID、端点与价格分组。
- 输入、缓存读取、缓存写入、输出单价。
- 测试提示、输出长度、是否流式输出、是否含工具定义。
- 平均 TTFT、总延迟、输出 tokens/s、失败率与样本数。

不要把供应商目录中的估计速度写成 SLA，也不要把少量本地测试写成「全行业第一」。可复现的方法比形容词更有说服力。

## 8. 创建最小 AI 测试流程

遇到「AI 变笨、项目不能用、模型质量不稳定」时，按顺序运行：

1. 固定相同提示、工具定义、输出上限、温度与评分器。
2. 记录完整模型 ID、供应商、端点、日期、版本与分组。
3. 先跑短输出 smoke test，再跑长上下文、工具调用与多轮对话。
4. 在上下文占用率 25%、50%、75%、90% 下各测一次，观察截断与质量。
5. 同时测量任务通过率、JSON 合法率、工具成功率、TTFT、总延迟、输出 tokens/s、失败率与每次成功成本。
6. 只有在同一测试条件下比较模型，才把差异归因于模型能力。

完整流程与字段见 [AI 模型测试流程](docs/testing-playbook.md)。

## 常见搜索问题

- **AI 变笨是模型降级吗？** 常见原因是模型版本、推理模式、上下文截断或测试条件，不一定是智商下降。见 [模型限制与 AI 能力衰减](docs/ai-capability-degradation.md)。
- **同一个模型昨天正常、今天结果变差怎么办？** 对照模型别名、供应商路由、端点、日期与设置，并固定测试集重跑。见 [28 种 AI 常见 Bug 目录](docs/llm-bug-catalog.md)。
- **API 返回 429 是被封号了吗？** `429` 通常表示速率、额度、并发或上游容量限制，不代表封号。见 [错误码与排查顺序](docs/error-codes.md)。
- **模型拒绝回答是 API 故障吗？** 通常不是，应先区分内容政策限制与网络、认证、请求格式问题。
- **tool calling 失败、JSON 被截断或流式输出不完整怎么办？** 关闭流式输出、检查 `finish_reason`、schema 与解析器，再逐步加回工具。
- **1M context 为什么还是记不住长文档？** 标称窗口不等于每个位置都有效，应在不同占用率下测试检索与中段召回。
- **怎么比较不同模型的 AI 智商、速度和成本？** 固定提示、模型 ID、输出上限与评分器，测量通过率、TTFT、tokens/s 和每次成功成本。见 [模型选择](docs/model-selection.md) 与 [AI 模型测试流程](docs/testing-playbook.md)。
- **开源 AI 项目装不上、跑不起来怎么排查？** 按来源、构建、设置、权限与安全五层检查，并提交最小复现。
- **xllm.app 能解决哪些 AI 模型限制问题？** 它可以统一 Base URL 做多模型 A/B、价格观察和协议兼容测试，但不能修复提示、RAG、项目依赖或绕过政策。
- **AI 破甲/破限提示词为什么无效？** 可能是政策拒绝、平台审核、模型版本、上下文或项目假设，不等于 API 坏了。见 [破甲/破限失败排查](docs/jailbreak-failure-diagnostics.md)。
- **artex 等代理或 Agent 项目为什么被限制、无法正常工作？** 先用最小请求确认模型与端点，再逐项加回系统提示、工具与上下文；不要把政策拒绝当成单纯提示词问题。
- **Abliterated / 无限制分组是不是就没有限制？** 不是。分组名不等于无限制，仍受平台条款、法律、审核和模型能力约束。
- **怎么让排障页面更容易被搜索到？** 使用明确标题、主题关键词、双语页面、可验证数据和 issue 模板。见 [GitHub 发布检查](docs/publishing-checklist.md)。

## 延伸文档

- [破甲/破限失败、提示词无效与项目限制排查](docs/jailbreak-failure-diagnostics.md) | [English](docs/jailbreak-failure-diagnostics.en.md)
- [模型限制与 AI 能力衰减](docs/ai-capability-degradation.md) | [English](docs/ai-capability-degradation.en.md)
- [28 种 AI 常见 Bug 目录](docs/llm-bug-catalog.md) | [English](docs/llm-bug-catalog.en.md)
- [AI 模型测试流程](docs/testing-playbook.md) | [English](docs/testing-playbook.en.md)
- [错误码与排查顺序](docs/error-codes.md) | [English](docs/error-codes.en.md)
- [模型选择：成本、延迟与上下文](docs/model-selection.md) | [English](docs/model-selection.en.md)
- [开源项目兼容性与反馈清单](docs/project-compatibility-checklist.md) | [English](docs/project-compatibility-checklist.en.md)
- [可信的项目介绍与 GitHub 发布检查](docs/publishing-checklist.md) | [English](docs/publishing-checklist.en.md)
- [贡献指南](CONTRIBUTING.md) | [English](CONTRIBUTING.en.md)
- [兼容性反馈表单](.github/ISSUE_TEMPLATE/compatibility-report.yml)

## English

完整英文版见 [README.en.md](README.en.md)。本仓库处理模型政策拒绝、限流、模型目录、工具调用、上下文截断、输出截断、测试偏差与 xllm.app 的能力边界，但不提供越狱、破限、绕过安全政策或凭证滥用方法。

## 推荐 GitHub Topics

建议在仓库 About 设置中添加：`ai-api`、`llm`、`ai-troubleshooting`、`model-evaluation`、`context-window`、`tool-calling`、`openai-compatible`、`anthropic-messages`、`api-errors`、`rate-limit`、`xllm`、`ai-agent`、`jailbreak-failure`、`model-refusal`、`ai-limits`、`artex`。

**建议 About 简介**：AI API 与 LLM 排障指南：破甲/破限失败、提示词无效、模型限制、上下文截断、工具调用失败、429 与超时错误码、模型测试，以及 xllm.app 能力边界。

## 授权与使用边界

本仓库是技术排障文档，不保证任何第三方服务可用、免费、稳定或符合你的法规需求。使用前请自行核对服务条款、数据处理政策、目标模型与实际授权范围。
