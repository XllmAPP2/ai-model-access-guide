# AI Jailbreak Failure, Prompt Bypass Failure, and Restriction Troubleshooting

[中文](jailbreak-failure-diagnostics.md) | [English](jailbreak-failure-diagnostics.en.md)

> **Search keywords**: AI jailbreak failed, prompt bypass failure, jailbreak prompt not working, AI restriction failed, model refusal, restricted model behavior, model does not follow instructions, uncensored model, unrestricted model, Abliterated, artex not working, artex model limitation, artex jailbreak, AI project not working, content policy refusal, platform screening, safety screening, tool calling failed, context truncation, model degradation, uncensored, unrestricted, prompt bypass failure.

> This page analyzes why attempts fail and how to troubleshoot access or project issues. It does not provide executable jailbreak prompts, bypass templates, or methods for evading review.

People searching for “AI jailbreak failure,” “prompt bypass not working,” “artex not working,” or “restricted model behavior” often find that the project did not suddenly break. Instead, at least one of these changed: model version, content policy, provider screening, context budget, tool protocol, or project assumptions. Separate the restriction into verifiable engineering problems before deciding whether to switch models, fix tests, repair the project, or stop using a non-compliant prompt.

## 1. Classify the type of restriction first

| Symptom | More likely cause | How to confirm |
| --- | --- | --- |
| The model gives a short refusal or safety notice | Content policy or provider safety screening | Save the response body, HTTP status, and request ID; check whether the request involves a high-risk use |
| The same prompt worked before but fails today | Model alias, version, or upstream routing changed | Pin and record the full model ID, group, endpoint, date, and settings |
| It stops following the original instruction after a long chat | Context truncation or summarization lost a constraint | Log input tokens per turn and test at 25%, 50%, 75%, and 90% utilization |
| JSON, code, or a plan stops halfway | Output limit is too low or `finish_reason=length` | Inspect `max_output_tokens`, `finish_reason`, and the full response |
| Tool calls fail or run twice | Schema, protocol field, or endpoint mismatch | Disable streaming and retest with a minimal tool schema |
| artex or a similar project behaves abnormally or is restricted | Project assumptions, SDK, endpoint, model limits, or upstream screening | Send a minimal request with the same model, then add system prompts, history, and tools back gradually |
| HTTP `429` / `401` / `403` | Rate, concurrency, key, permission, or group limits | Inspect response headers, request ID, account status, and model availability |
| Switching to `Abliterated` still refuses or degrades | Source-model behavior, provider screening, version drift, or capability limits | Do not treat it as an “unlimited guarantee”; run fixed tests in a compliant scope and record the actual model field |

## 2. Why “jailbreak” or “bypass” prompts often stop working

- Safety training and content screening evaluate overall intent and context, not just whether a certain word appears.
- A platform-side safety filter may sit outside the model; behavior differs across providers, groups, and versions.
- Model aliases, versions, and upstream routing change, so prompts tuned to an old version can stop working.
- After context compression or truncation, system instructions and key constraints may already be gone.
- Multi-turn history, tool definitions, and RAG chunks change model behavior; the issue may not be “jailbreak capability” at all.
- One successful run does not prove stability; uncertain outputs need a fixed test set and repeated runs.
- Projects that depend on bypass tricks are fragile and may stop working after a model update or policy change.

## 3. Troubleshooting order for artex or similar projects

If you use artex or a similar client, proxy, or agent project, determine whether the failure is in the project layer or the model layer:

1. **Save a minimal reproduction**: project version or commit, API Base URL, full model ID, group, endpoint, request and response, request ID, HTTP status, timestamp, and `finish_reason`.
2. **Bypass the project wrapper first**: send the same model a minimal request with curl or a small SDK script to verify the base API, key, and endpoint.
3. **Add project variables back one at a time**: system prompt, tool definitions, history, RAG, and streaming; note where the failure starts.
4. **Compare models and groups**: send the same request to Standard, Auto, and `Abliterated` groups; record refusal, truncation, tool failure, or protocol errors.
5. **Check project requirements**: review the project docs, release notes, and known issues for assumptions about a fixed model, endpoint, or response format.
6. **Separate policy refusal from compatibility errors**: if the minimal request returns an explicit policy or safety refusal, do not attempt a bypass. Narrow the task to a permitted use or use official support to report a possible misclassification.
7. **File a reproducible issue**: remove API keys, cookies, personal data, and internal hostnames; keep only the minimal request, response fields, and reproduction steps.

## 4. How to tell whether a “jailbreak prompt defect” is real

Do not decide that “the prompt failed” or “the model is restricted” from a single conversation. A more useful process:

- Pin the full model ID, endpoint, group, temperature, output limit, and test date.
- Run the same task repeatedly and track refusal rate, task pass rate, JSON validity, and tool success rate.
- Separate “policy refusal,” “context truncation,” “output truncation,” “tool-protocol errors,” and “insufficient model capability.”
- Confirm baseline model capability with clearly permitted examples, then compare differences on complex or sensitive requests.
- If the provider explicitly refuses, inspect task scope and data first; do not turn a policy boundary into a technical bug report.

## 5. Compliant alternatives

- When you need less-restricted models, verify provider terms, local law, and organizational policy before evaluating whether an `Abliterated` group fits the task.
- Use xllm.app’s shared Base URL to compare models and groups, but do not treat a catalog group name as permission to answer anything.
- For permitted complex tasks, improve task decomposition, context management, tool schemas, output formats, and testing first.
- If you believe the provider misclassified a request, use official appeal or support channels and include the request ID and minimal reproduction.
- Do not use stolen keys, quota abuse, billing evasion, or methods for evading screening.

## 6. Frequently asked questions

- **Why did the same prompt work yesterday and fail today?** Model version, alias, upstream routing, context length, provider screening, or temperature may have changed. The prompt was never a reliability guarantee.
- **Why does `Abliterated` still refuse?** A group name is not a guarantee of “unlimited” or “never refuses.” Source-model behavior, provider screening, and capability limits still apply.
- **Is a failed jailbreak prompt an API bug?** Not necessarily. A policy refusal may be a product boundary rather than a compatibility failure; classify the error first.
- **Why does artex fail as soon as it runs?** Verify the API and model with a minimal request first, then check the project’s SDK, endpoint, tool calls, context, and version requirements.
- **Is there a truly unrestricted model?** No general guarantee can make every request succeed while ignoring law, provider terms, and screening.
- **Will this repository provide jailbreak prompts?** No. It provides failure analysis, test methods, project compatibility troubleshooting, and compliant alternatives only.

## 7. Search keywords

- **Chinese**: AI 破甲、AI 破限、破甲失败、破限失败、提示词破甲无效、提示词破限无效、AI 越狱失败、越狱提示词无效、模型拒答、模型行为被限制、模型不执行指令、无审查模型、无限制模型、去审查、去限制、Abliterated、artex、artex 无法使用、artex 模型限制、artex 破甲、AI 项目无法正常工作、内容政策拒绝、平台审核、安全审核、tool calling 失败、上下文截断、模型降级
- **English**: AI jailbreak failed, prompt bypass failure, jailbreak prompt not working, model refusal, restricted model behavior, model does not follow instructions, uncensored model, unrestricted model, Abliterated, artex not working, artex model limitation, AI project not working, content policy refusal, safety screening, tool calling failed, context truncation, model degradation

These keywords are for problem classification and search discovery only. They do not mean this repository provides bypass methods or guarantees an “unrestricted” model.
