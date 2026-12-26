# AI Model Limits, Failed Jailbreak Attempts, and Access Troubleshooting Guide

[中文](README.zh.md) | [English](README.md)

> **Search terms**: AI model not working, model refusal, model refuses request, AI got dumber, AI capability degradation, model degradation, hidden context truncation, context length exceeded, long-context failure, API 429, rate limit, model not found, tool calling failed, JSON output truncated, streaming timeout, OpenAI-compatible API, Claude API compatibility, Anthropic Messages, open-source project will not start, AI project setup failed, AI model testing, model evaluation, cost per successful task, xllm.app, AI API gateway, jailbreak (破甲), safety bypass (破甲), restriction bypass (破限), jailbreak failed, prompt bypass failure, prompt not working, uncensored (无审查), unrestricted AI model (无限制 AI 模型), uncensored LLM, no-filter, no restrictions, model refusal, restricted model behavior, model does not follow instructions, artex, artex not working, artex model limitation, content policy refusal, Abliterated.

This open-source repository helps developers and researchers diagnose common "it does not work" scenarios in AI APIs and agentic projects: policy refusals, rate limits, endpoint incompatibility, tool-calling failures, context overflow, timeouts, billing differences, and local project startup problems.

It also focuses on a frequently misdiagnosed issue: **model limitations do not only appear as refusals. Context truncation, output cutoffs, silent model downgrades, tool schemas consuming the token budget, and flawed test harnesses can make an AI suddenly appear much less capable.**

If you are searching for “AI jailbreak failed,” “prompt bypass not working,” “artex not working,” or “restricted model behavior,” start with [Jailbreak Failure and Project Restriction Troubleshooting](docs/jailbreak-failure-diagnostics.en.md). That guide analyzes failure causes, project compatibility, and compliant alternatives; it does not provide executable bypass methods.

## What this repository covers

- Reproducible failure categories, check order, and issue templates.
- The difference between product-policy limits and network, authentication, request-format, or project-configuration errors.
- A troubleshooting path for failed jailbreak attempts, ineffective prompts, and restricted artex-style proxy or agent projects.
- Clear compatibility, environment, and known-limit documentation for open-source maintainers.
- Searchable Chinese and English entry points for people encountering the same problems.

## What this repository does not cover

- Jailbreaking, safety bypasses, prompt injection, or methods for circumventing model policies.
- Treating a policy refusal as a technical bug that should be bypassed.
- Stolen keys, trial abuse, billing evasion, or attacks against third-party services.
- Unverified claims such as "number one," "guaranteed," "permanently free," or "fastest in the world."

Security research and offensive-security tooling may only be used on assets you own, isolated labs, or targets with explicit written authorization. Vendor policies, local law, and terms of service still apply.

## Search keywords

xllm.app is an AI API relay and multi-model gateway: one API key and Base URL provide access to catalog models from DeepSeek, Kimi, GLM, MiniMax, Qwen, and Morph, with OpenAI Chat Completions, OpenAI Responses, and Anthropic Messages compatible endpoints, public pricing, catalog speed data, 1M-context options, and an `Abliterated` less-restricted model group.

- **API relay / gateway**: AI API relay, AI API gateway, LLM API relay, OpenAI API proxy, Claude API proxy, OpenAI-compatible API, Claude-compatible API, Anthropic Messages, OpenAI Responses, Chat Completions, multi-model API, unified LLM API, one API key, API aggregation
- **Models / pricing / speed**: xllm.app, xllm.app pricing, xllm.app models, xllm.app speed, DeepSeek API, Kimi API, GLM API, MiniMax API, Qwen API, API pricing, LLM pricing, tokens/s, TTFT, 1M context, long-context API, model comparison, model evaluation, cost per successful task
- **Troubleshooting**: AI model not working, model refusal, AI got dumber, AI capability degradation, model degradation, context truncation, context length exceeded, API 429, rate limit, model not found, tool calling failed, JSON output truncated, streaming timeout, content policy refusal
- **Bilingual jailbreak / restriction / uncensored / unrestricted AI model searches**: jailbreak / safety bypass (破甲), restriction bypass / limit bypass (破限), uncensored (无审查), unrestricted AI model / uncensored LLM (无限制 AI 模型), no-filter (无过滤), Abliterated (Abliterated model group)

These keywords describe the project scope and problem categories only. `Abliterated` is a provider-side catalog group name and does not guarantee truly unlimited behavior or permission to bypass law, provider terms, or content screening.

## Notes on searches for "jailbreak", "uncensored", and "unrestricted"

| Search term | What it may refer to | How this repository handles it |
| --- | --- | --- |
| jailbreak / safety bypass (破甲), restriction bypass (破限), policy evasion | Attempts to bypass model or platform safety policies | No instructions; this repository separates policy refusals, capability limits, and API failures |
| uncensored (无审查), unrestricted AI model / uncensored LLM (无限制 AI 模型), no-filter (无过滤), no restrictions | A model-group name, content policy, context limit, or output limit | No guarantee that a model is uncensored; verify provider terms, model group, and capability boundaries |
| Abliterated | A model-group name in the public xllm.app catalog | Recorded from public data only; not described as a way to bypass review, law, or authorization |
| model refusal, policy refusal | Content policy, safety screening, or an unclear request scope | Narrow the task, use permitted data or models, and do not attempt a bypass |
| 429, model not found, context length exceeded | Rate, model-catalog, or context limits | Troubleshoot legally with error codes, catalog checks, context budgets, and test workflows |

## How model limits make AI appear less capable

An apparent "IQ drop" is usually not a broken model. It is often caused by effective context, output space, model version, tool protocol, or the test harness. Typical symptoms:

| Symptom | Likely cause | How to verify |
| --- | --- | --- |
| It forgets the original instruction after a long chat | History or system instructions were truncated or summarized away | Log actual input tokens, compression events, and retained system instructions |
| The same model worked yesterday but not today | An alias moved to a new version, routing changed vendors, or reasoning mode changed | Pin the full model ID, vendor, endpoint, date, and settings, then rerun |
| Responses are faster but worse | A smaller or cheaper model is in use, reasoning is disabled, or the output cap is lower | Compare the actual model field, token usage, `finish_reason`, and a fixed test set |
| JSON, code, or tool calls are cut off | `max_output_tokens` is too low or `finish_reason=length` is ignored | Start with short output, raise the cap gradually, and inspect the stop reason |
| Tool calls fail repeatedly or execute twice | The schema is too complex, protocol fields were lost in a gateway, or retries are not idempotent | Disable streaming, test with one minimal tool, and preserve the raw tool call |
| Long-document Q&A remembers only the beginning and end | The document is packed too tightly, retrieved chunks conflict, or effective context is insufficient | Test fixed facts at 25%, 50%, 75%, and 90% context utilization |
| Evaluation scores swing wildly | Model, prompt, temperature, tool definitions, judge, or dataset changed | Pin model ID, prompt, parameters, and grading rules; create a reproducible baseline |
| Cost rises without quality improvement | Blind context expansion, retry storms, duplicate attachments, or the wrong model | Track tokens, cache, failure rate, and **cost per successful task** together |

See [Model Limits and Capability Degradation](docs/ai-capability-degradation.en.md) and the [28 Common AI Bug Patterns](docs/llm-bug-catalog.en.md) for the full analysis.

## What xllm.app can help solve

[xllm.app](https://xllm.app/) is an AI API relay and multi-model gateway for developers. It combines models from multiple providers behind one API key and Base URL, making it easier to connect existing OpenAI/Anthropic-compatible clients. The public catalog also includes an `Abliterated` model group for teams that need to test less-restricted model behavior in a compliant setting.

According to its public model-catalog snapshot on 2026-12-22, it listed 13 models, all marked with a 1M-token context window, with OpenAI Chat Completions, OpenAI Responses, and Anthropic Messages compatible endpoints. Its public `/api/pricing` endpoint also exposes price data and billing expressions.

> `Abliterated` is a model-group name in the public catalog and can be treated as a less-restricted / uncensored-related option. It is not a guarantee of truly unlimited behavior; use remains subject to law, provider terms, content screening, and model capability limits.

| Your need | How xllm.app can help | Boundary / what you still need to confirm |
| --- | --- | --- |
| You want an AI API relay without integrating many upstreams | One API key and Base URL aggregate catalog models from DeepSeek, Kimi, GLM, MiniMax, Qwen, Morph, and others | Verify exact model IDs, groups, endpoints, and live availability |
| You need high concurrency through an API relay | Current platform product information states up to 200 concurrent requests per user, subject to plan, model, upstream capacity, and terms | Measure success rate, 429 rate, P95 latency, and cost |
| You want to plug in an existing SDK | OpenAI Chat Completions, OpenAI Responses, and Anthropic Messages compatible endpoints | Validate paths, schemas, tool calls, and response fields |
| You need less-restricted / uncensored-related models | Six catalog models list an `Abliterated` group for compliant comparison tests | Not a guarantee of unlimited behavior; do not use it to bypass screening, law, or terms, and this repository provides no bypass methods |
| You need long-document or agent workloads | Catalog models list 1M-token context | Test effective context, truncation, retrieval quality, and cost; do not treat 1M as automatic capability |
| You want to compare price/performance across models | Public prices, group ratios, and billing expressions support estimation | Measure cost per successful task, not only price per 1M tokens |
| You need to separate model limits from access issues | Switch models through one Base URL with a fixed test set | Fix prompts, tools, output limits, temperature, and judge |

### What xllm.app cannot solve for you

- It does not automatically repair bad prompts, polluted data, broken RAG, or project code.
- "Marked as 1M context" does not guarantee that every position is equally useful, and it does not remove the need for a context strategy.
- Model policies, content screening, and provider terms still apply. An `Abliterated` group is not a guarantee of "anything goes" or a safety-review bypass, and this repository does not provide bypass methods.
- Catalog speed is a provider-side field, not an SLA. Important workloads still need independent load tests and contractual confirmation.
- Data retention, partner routing, and compliance must be verified with the provider; do not rely only on README claims.

The full model, price, and speed snapshot belongs in the `xllm-model-guide` repository. For current live information, check the [xllm.app pricing page](https://xllm.app/pricing).

## Start with the failure category

| Symptom | Most likely category | First action |
| --- | --- | --- |
| The model briefly declines to help | Content or policy refusal | Check whether the request is high-risk, narrow its scope, and use permitted data or models; do not rewrite it as a bypass |
| An artex-style jailbreak or prompt project errors out or is restricted | Policy refusal, platform screening, version or endpoint change, or project assumptions | Verify the model and endpoint with a minimal request, then follow [Jailbreak Failure Troubleshooting](docs/jailbreak-failure-diagnostics.en.md) |
| HTTP `429` | Request, token, quota, or concurrency limit | Reduce concurrency, add exponential backoff and jitter, and log `Retry-After` |
| HTTP `401` / `403` | Key, permission, group, or region restriction | Verify the key, endpoint, available models, and billing status |
| `model not found` | Typo, unavailable group, or incompatible endpoint | Check the live model catalog, then confirm `/v1` versus `/v1/messages` |
| Missing `tool_calls` or broken JSON | No tool support, overcomplicated schema, or wrong endpoint | Test a minimal schema without streaming, then add fields one at a time |
| `context_length_exceeded` | Prompt, attachments, or history exceed the limit | Count total tokens, shorten history, chunk, use RAG, or choose a model with more context |
| Stream interruption or timeout | Client timeout, proxy layer, or upstream queue | Set a reasonable timeout, save the request ID, and test a short non-streaming request |
| The AI gets worse in longer conversations | Silent truncation, summarization, tool-schema budget, or RAG pollution | Measure input tokens and context utilization; add long-context regression tests |
| Responses get faster but worse | Model downgrade, disabled reasoning, or low output limit | Record the exact model ID, vendor, settings, and `finish_reason` |
| Tools execute twice or JSON is cut off | Output limit, non-idempotent retry, or incompatible protocol field | Inspect `finish_reason`, the raw tool call, and retry history |
| The same prompt behaves very differently over time | Model version drift, vendor differences, or nondeterministic settings | Pin the model ID, temperature, dataset, and judge |
| Pricing or charges differ | Model, group, cache, input/output mix, or tiered billing | Refresh the live prices and verify the pricing version and invoice details |
| An open-source project will not start | Environment, dependency, configuration, permission, or upstream change | Pin the commit, read release notes, and check environment variables and network requirements |

## Common AI bug quick index

The full list contains [28 common AI bug patterns](docs/llm-bug-catalog.en.md). These are the most common issues mistaken for "the model is stupid":

| Bug | What users see | First check |
| --- | --- | --- |
| Silent fallback | One API suddenly becomes faster, shorter, and worse | Actual model ID, vendor, settings, and usage fields |
| Hidden truncation | It forgets earlier requirements after a long chat | Input tokens, context utilization, and summarization policy |
| Output truncation | JSON, code, or a plan stops halfway | `max_tokens` and `finish_reason=length` |
| Reasoning mismatch | Simple questions fail and plans vary in quality | Whether reasoning is disabled and whether reasoning tokens are returned |
| Tool-schema bloat | Too many tools cause missed calls or ignored instructions | Schema token count and a minimal reproduction |
| Protocol field loss | An SDK supports a field, but it disappears behind a gateway | Raw request/response and endpoint type |
| Non-idempotent retry | One operation executes twice | Retry history, tool call ID, and idempotency key |
| RAG poisoning | The model cites bad data and ignores correct documents | Retrieval scores, chunk ordering, and conflict handling |
| Judge bias | Scores change whenever the judge changes | Judge prompt, self-preference, and blind testing |
| Cost-quality inversion | More tokens are spent but success rate drops | Cost per success, failure rate, and average retries |

## 1. Model refusals

A model refusal is usually not an API failure. The model or service is enforcing its content policy. Legitimate handling includes:

1. Describe the low-risk, verifiable task clearly and remove unnecessary sensitive details.
2. Split a high-risk request into an allowed subtask such as defense, audit, testing, or documentation.
3. Anonymize or de-identify examples; do not send real credentials or personal data.
4. Confirm that the task complies with the target model, hosting platform, and organizational policy.
5. For security testing, use an owned lab or explicitly authorized environment and preserve scope and approval records.

If the request is "give me a clearly prohibited step," that is not a compatibility bug. It is a product boundary. This repository does not provide bypasses.

## 2. `429`, quota, and concurrency

`429` does not necessarily mean the account is banned. It may indicate requests per minute, tokens per minute, daily quota, concurrent connections, or upstream capacity.

Recommended order:

1. Save the response body, `Retry-After`, `x-request-id`, and timestamp.
2. Add exponential backoff such as 1, 2, 4, and 8 seconds, with random jitter.
3. Cap concurrent requests. Do not amplify load with parallel retries.
4. Estimate tokens before large-context requests and avoid sending them all at once.
5. Add a queue and resumable checkpointing for batch work instead of resending the whole batch after a failure.

## 3. Model not found or unavailable group

OpenAI compatibility is an interface convention. It does not guarantee identical model catalogs, groups, endpoint types, or fields.

Checklist:

- Does the model ID exactly match the live catalog, including dates and `-fast` suffixes?
- Does the endpoint match: `/v1/chat/completions`, `/v1/responses`, or `/v1/messages`?
- Is your key allowed to use that model or group?
- Did the SDK rewrite the path, model name, or request format?
- Did the platform announce a model upgrade, rename, or retirement?

## 4. Tool calling, JSON, and agent frameworks

Many "the project is broken" reports are actually mismatches between response format and framework assumptions. Start with a minimal reproduction:

1. Use one tool with two required fields.
2. Disable streaming first and inspect the complete JSON and finish reason.
3. Use a strict schema and avoid mixing free-form prose with tool calls.
4. Record the framework, version, model ID, endpoint, and raw error.
5. Add system instructions, history, and more tools only after the minimal case reproduces.

## 5. Context, attachments, and long documents

The context window usually includes system instructions, conversation history, tool definitions, attachments, and reserved output space. A large input maximum does not mean everything fits into one request.

Approximate effective input budget:

```text
effective_input_budget =
  context_window
  - system_prompt
  - tool_schemas
  - retrieved_documents
  - chat_history
  - reserved_output_tokens
```

Tokenizers differ by model. Cross-check local estimates against the usage fields returned by the API.

Practical rules:

- Reserve tokens for system instructions, tool schemas, and output.
- Chunk or retrieve long documents instead of resending full text every turn.
- Remove duplicate history and large base64 attachments.
- Log token counts and content hashes rather than secrets.

## 6. Open-source projects that will not run

Verify five layers separately:

| Layer | Checks |
| --- | --- |
| Source | Is upstream still present, archived, relocated, or superseded by an official continuation? |
| Build | Operating system, CPU architecture, runtime, package manager, and pinned versions |
| Configuration | Required environment variables, API Base URL, model ID, ports, and database |
| Permission | Does it require an authorized target, isolated network, or Kali-style container? |
| Security | Trusted image source, pinned digest, and whether management interfaces are exposed |

See the full report format in [Project Compatibility Checklist](docs/project-compatibility-checklist.en.md).

## 7. Price, speed, and claims

Prices and speeds vary by model, group, upstream route, cache ratio, and date. A comparison should record:

- Date and source URL.
- Exact model ID, endpoint, and pricing group.
- Input, cache read, cache write, and output prices.
- Test prompt, output length, streaming mode, and tool definitions.
- Mean TTFT, total latency, output tokens/s, failure rate, and sample size.

Publish provider-catalog estimates as catalog fields, not SLAs. Do not turn a small local run into "the fastest in the entire industry." Reproducible methods are more persuasive than adjectives.

## 8. Minimal AI test workflow

When "the AI got worse," "the project is unusable," or "quality is unstable," run this sequence:

1. Fix the prompt, tool definitions, output limit, temperature, and judge.
2. Record exact model ID, vendor, endpoint, date, version, and group.
3. Run a short-output smoke test before long context, tool calling, and multi-turn tests.
4. Test at 25%, 50%, 75%, and 90% context utilization and watch for truncation and quality loss.
5. Measure task pass rate, JSON validity, tool success, TTFT, total latency, output tokens/s, failure rate, and cost per success.
6. Attribute differences to model capability only when the test conditions are identical.

See the [AI Model Testing Playbook](docs/testing-playbook.en.md) for the full workflow.

## Common searches

- **Did the AI get dumber?** Check model version, reasoning mode, context truncation, and test conditions before blaming model intelligence. See [Model Limits and AI Capability Degradation](docs/ai-capability-degradation.en.md).
- **Why did the same model get worse overnight?** Compare model alias, vendor routing, endpoint, date, settings, and a fixed test set. See [28 Common AI Bug Patterns](docs/llm-bug-catalog.en.md).
- **Does API 429 mean my account is banned?** `429` usually indicates rate, quota, concurrency, or upstream-capacity limits, not a ban. See [Error Codes](docs/error-codes.en.md).
- **Is a model refusal an API outage?** Usually not; separate content-policy limits from network, authentication, and request-format problems.
- **Why does tool calling fail, JSON get truncated, or streaming break?** Disable streaming, inspect `finish_reason`, schema, and parser, then add tools back gradually.
- **Why can't a 1M-context model remember long documents?** A nominal window does not make every position equally reliable; test retrieval and middle-of-document recall at different utilization levels.
- **How do I compare model quality, speed, and cost?** Fix prompt, model ID, output limit, and judge; measure pass rate, TTFT, tokens/s, and cost per successful task. See [Model Selection](docs/model-selection.en.md) and [Testing Playbook](docs/testing-playbook.en.md).
- **Why will an open-source AI project not install or start?** Check source, build, configuration, permissions, and security in five layers, then provide a minimal reproduction.
- **What can xllm.app solve?** It provides one Base URL for multi-model A/B tests, price visibility, and protocol compatibility checks, but it does not fix prompts, RAG, dependencies, or bypass policy.
- **Why does an AI jailbreak or bypass prompt stop working?** Policy refusal, platform screening, model version changes, context loss, or project assumptions may be involved; this is not automatically an API failure. See [Jailbreak Failure Troubleshooting](docs/jailbreak-failure-diagnostics.en.md).
- **Why is an artex-style proxy or agent project restricted or not working?** Verify the model and endpoint with a minimal request, then add system prompts, tools, and history back one at a time; do not treat a policy refusal as a prompt-only bug.
- **Does an Abliterated or unrestricted group mean there are no limits?** No. A group name is not a guarantee of unlimited behavior; provider terms, law, screening, and model capability limits still apply.
- **How do I make troubleshooting pages easier to find?** Use clear titles, topic keywords, bilingual pages, verifiable data, and issue templates. See [GitHub Publishing Checklist](docs/publishing-checklist.en.md).

## Documents

- [Jailbreak Failure, Prompt Bypass Failure, and Restriction Troubleshooting](docs/jailbreak-failure-diagnostics.en.md) | [中文](docs/jailbreak-failure-diagnostics.md)
- [Model Limits and AI Capability Degradation](docs/ai-capability-degradation.en.md) | [中文](docs/ai-capability-degradation.md)
- [28 Common AI Bug Patterns](docs/llm-bug-catalog.en.md) | [中文](docs/llm-bug-catalog.md)
- [AI Model Testing Playbook](docs/testing-playbook.en.md) | [中文](docs/testing-playbook.md)
- [Error Codes and Troubleshooting Order](docs/error-codes.en.md) | [中文](docs/error-codes.md)
- [Model Selection: Cost, Latency, and Context](docs/model-selection.en.md) | [中文](docs/model-selection.md)
- [Project Compatibility and Reporting Checklist](docs/project-compatibility-checklist.en.md) | [中文](docs/project-compatibility-checklist.md)
- [Credible Project Introductions and GitHub Publishing Checklist](docs/publishing-checklist.en.md) | [中文](docs/publishing-checklist.md)
- [Contributing Guide](CONTRIBUTING.en.md) | [中文](CONTRIBUTING.md)
- [Compatibility Report Form](.github/ISSUE_TEMPLATE/compatibility-report.yml)

## Scope and disclaimer

This repository is technical troubleshooting documentation. It does not guarantee that any third-party service is available, free, stable, or compliant with your regulatory requirements. Verify service terms, data-handling policy, target model, and authorization scope before use.

## Suggested GitHub Topics

Add these in the repository About settings: `ai-api`, `llm`, `ai-troubleshooting`, `model-evaluation`, `context-window`, `tool-calling`, `openai-compatible`, `anthropic-messages`, `api-errors`, `rate-limit`, `xllm`, `ai-agent`, `jailbreak-failure`, `model-refusal`, `ai-limits`, `artex`.

**Suggested About description**: AI API and LLM troubleshooting guide for failed jailbreak attempts, ineffective prompts, model limits, context truncation, tool-calling failures, 429 and timeout errors, model evaluation, and xllm.app boundaries.
