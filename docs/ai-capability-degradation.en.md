# Model Limits and AI Capability Degradation

[中文](ai-capability-degradation.md) | [English](ai-capability-degradation.en.md)

> **Search keywords**: AI got dumber, AI capability degradation, model degradation, quality drop, context truncation, effective context, context compression, context conflict, output truncation, finish_reason=length, reasoning disabled, reasoning tokens, model drift, model routing, lost middle of long documents, AI capability testing.

"The AI got dumber" is a common user description, but it usually does not mean a measurable drop in intelligence. It often describes degraded task performance caused by context, output space, routing, tool protocol, or test conditions.

## Common symptoms

| Symptom | Likely cause | First thing to measure |
| --- | --- | --- |
| It forgets the original instruction | Context truncation, lost summaries, or excessive history | Input tokens per turn and whether system instructions remain |
| Responses become shorter and less useful | Output cap, disabled reasoning, or model downgrade | `max_tokens`, `finish_reason`, and actual model ID |
| Repeated answers or loops | Repeated tool results, stale state, or conflicting context | Tool-call logs, state fields, and deduplication |
| Tool use fails often | Too many schemas, vague arguments, or lost protocol fields | Schema token count and raw request/response |
| Long documents return only fragments | Overpacked context, poor ranking, or ignored middle sections | Context utilization, retrieval scores, and citations |
| Strong one run, weak the next | Vendor differences, model updates, temperature, or judge changes | Full model ID, time, vendor, and test conditions |
| Cost rises while output worsens | Context stuffing, retries, duplicate attachments, or wrong model | Cost per success, failure rate, and retry count |

## 1. Fitting into the context does not guarantee effective use

A request must usually fit:

- System and safety instructions.
- Conversation history.
- Tool definitions and JSON schemas.
- Retrieved documents and attachments.
- Images, audio, or other multimodal inputs.
- Reserved room for the response.

Approximate budget:

```text
effective_input_budget =
  context_window
  - system_prompt
  - tool_schemas
  - retrieved_documents
  - chat_history
  - reserved_output_tokens
```

Near the context limit:

- Early instructions may be removed.
- Middle portions of long documents may be ignored.
- Tool schemas may be truncated, causing bad arguments.
- A summary may keep conclusions while losing constraints.

How to test:

1. Capture input/output tokens and context utilization for every request.
2. Run a fixed dataset at 25%, 50%, 75%, and 90% window utilization.
3. Check whether required evidence was actually present, not only whether the answer sounds fluent.
4. Keep system rules, tool definitions, and key evidence in stable, clear positions.
5. Use staged summaries, retrieval, and checkpoints instead of resending all text every turn.

## 2. Output limits truncate plans, code, and JSON

A small `max_output_tokens` value, or a caller that ignores `finish_reason`, can produce a plausible-looking response that is actually incomplete.

Check:

- Does the response stop in the middle of a sentence, JSON object, or code block?
- Is `finish_reason` equal to `length`, `max_tokens`, or a provider-specific equivalent?
- Are reasoning tokens counted in output or separately while absent from visible text?
- Does a retry resend the same tight limit and truncate in the same place?

Mitigations:

- Reserve enough output room for JSON and tool calls.
- Use structured output and minimal tool schemas.
- Split large plans into verifiable steps.
- Treat truncation as failure; do not pass the partial result into the next stage as complete.

## 3. Silent downgrade and model drift

Reasons a model may "work yesterday but not today":

- An alias now points to a new version.
- An auto group selected a different model or vendor.
- The platform changed the default reasoning mode or context configuration.
- An SDK silently substituted a smaller model or different endpoint.
- Upstream capacity routed traffic to another implementation.

Check:

- Record the complete model ID, not only the brand name.
- Save the model catalog, pricing version, timestamp, and endpoint.
- Log model fields and usage from responses.
- Maintain a regression set and rerun it when the catalog changes.

## 4. Tool calling and agent loops

Agent projects amplify model mistakes:

- Ambiguous tool schemas lead the model to guess arguments.
- Retrying the same tool causes duplicate writes or scans.
- Oversized tool output consumes most of the context.
- Markdown fences or extra prose around JSON break the parser.
- Protocol conversion loses tool call IDs, roles, or reasoning fields.

Recommended actions:

1. Reproduce with one tool and two required fields.
2. Disable streaming and automatic retries first.
3. Add idempotency keys to tool operations.
4. Limit tool output size while preserving summaries and traceable IDs.
5. Verify that each tool call actually advances state instead of repeating the previous step.

## 5. The test harness can create a false "dumber AI" result

These comparisons are unreliable:

- Different prompts, temperatures, or output limits for each model.
- Not resetting state, so the previous task contaminates the next.
- Using the same model as both candidate and judge.
- Declaring a model stronger or weaker after only a few examples.
- Treating a speed field as a capability score.
- Averaging only successful requests and omitting failures.
- Comparing price per 1M tokens without measuring cost per success.

Use fixed data, model IDs, endpoints, tool schemas, output limits, temperature, and judges before running an A/B test.

## 6. The role of xllm.app in diagnosis

As of 2026-12-22, the public xllm.app catalog listed 13 models, all marked with 1M-token context, with OpenAI Chat Completions, OpenAI Responses, and Anthropic Messages endpoints. Its practical value is that it lets you:

- Compare models through one Base URL and one test harness.
- Select long-context or alternative-vendor models from the catalog.
- Track cost and pricing version through a public pricing API.
- Remove SDK and endpoint-format differences as a source of false failures.

It does not automatically increase a model's intrinsic capability, and it cannot guarantee that every position in a 1M context is equally useful. Model policy, data routing, partners, and retention policy still require verification. For live models and prices, check [xllm.app](https://xllm.app/) and the [pricing page](https://xllm.app/pricing).

## 7. Seven-step triage order

1. Save the raw request and response with secrets removed.
2. Record exact model ID, vendor, endpoint, time, and settings.
3. Inspect `finish_reason` and token usage.
4. Reproduce with a minimal prompt, then add context, tools, and history one step at a time.
5. Run long-context tests at fixed utilization levels.
6. Compare models with the same test set; do not edit prompts during comparison.
7. Attribute a quality drop to the model only under reproducible conditions.
