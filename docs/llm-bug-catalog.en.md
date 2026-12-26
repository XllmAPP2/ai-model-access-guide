# 28 Common AI Bug Patterns

[中文](llm-bug-catalog.md) | [English](llm-bug-catalog.en.md)

> **Search keywords**: AI bugs, LLM bug catalog, AI got dumber, silent fallback, model alias drift, context truncation, hidden truncation, output truncation, JSON truncation, tool-calling loop, tool calling failure, protocol field loss, RAG poisoning, retrieval contamination, prompt cache mismatch, judge bias, tokenizer error, test-state contamination, AI capability degradation.

This document does not claim that every platform has every bug. It catalogs common failure patterns in AI APIs, agent frameworks, and evaluations that are often misdiagnosed as "the model is stupid." Collect reproducible evidence before filing an issue.

## Model and routing

| ID | Bug / symptom | How to verify | Mitigation and model selection |
| --- | --- | --- | --- |
| AI-01 | Silent downgrade: faster but worse | Compare response model fields, usage, endpoint, and settings before and after | Pin the full model ID and rerun the same test set |
| AI-02 | Model alias drift | Save date, catalog, and regression-test results | Prefer versioned or dated model IDs |
| AI-03 | Same model differs by vendor | Record vendor, route, endpoint, and measurements | Include vendor as a benchmark dimension |
| AI-04 | Reasoning mode mismatch | Inspect model labels, request parameters, and reasoning tokens | Choose models by task success rate, not name alone |
| AI-05 | Output cap truncates plans, code, or JSON | Inspect `finish_reason` and the trailing format | Raise the output budget, split steps, and treat truncation as failure |
| AI-06 | Permission or quota errors mistaken for poor quality | Check HTTP status, error body, and retry rate | Fix 401/403/429 before evaluating the model |

## Context and prompts

| ID | Bug / symptom | How to verify | Mitigation and model selection |
| --- | --- | --- | --- |
| AI-07 | Hidden context truncation | Compare input tokens, utilization, and retained system instructions | Add truncation detection and 25/50/75/90% regression tests |
| AI-08 | Tokenizer estimate mismatch | Compare local estimates with returned usage | Use actual usage for cost and context dashboards |
| AI-09 | Tool schemas consume context | Measure usable context with and without tool definitions | Simplify schemas, split tool groups, and load tools on demand |
| AI-10 | Unbounded history growth | Check whether input tokens rise every turn | Rolling summaries, external state, and duplicate removal |
| AI-11 | RAG pollution | Inspect retrieval scores, citations, and conflicting chunks | Rerank, deduplicate, require citations, and enforce freshness |
| AI-12 | Middle-of-document evidence loss | Place verifiable facts at the start, middle, and end | Chunked retrieval, explicit citations, and effective-context tests |
| AI-13 | Prompt-cache prefix mismatch | Observe cache tokens and cost after prompt changes | Keep a stable prefix and monitor cache tokens |
| AI-14 | Conflicting instructions | Inspect system, developer, tool, and user instruction precedence | Define precedence and remove conflicting instructions |

## Tools, JSON, and streaming

| ID | Bug / symptom | How to verify | Mitigation and model selection |
| --- | --- | --- | --- |
| AI-15 | JSON wrapped in Markdown fences | Preserve raw text and parser error | Use structured output; parse tolerantly while logging deviations |
| AI-16 | Tool JSON cut off by output cap | Inspect the tail of the tool call and `finish_reason` | Raise the limit, shrink the schema, or split calls |
| AI-17 | Retry causes duplicate side effects | Compare tool call IDs and target state | Add idempotency keys and a deduplication layer |
| AI-18 | Tool-call loop | Check for repeated calls with the same arguments | Cap steps and require state summaries and stop conditions |
| AI-19 | Wrong argument types | Validate with strict schemas and log failing fields | Use clear enums, required fields, and examples |
| AI-20 | Partial streaming JSON | Reassemble at chunk boundaries and validate completeness | Execute tools only after a complete response |

## Network and reliability

| ID | Bug / symptom | How to verify | Mitigation and model selection |
| --- | --- | --- | --- |
| AI-21 | `429` retry storm | Inspect request rate, concurrency, and `Retry-After` | Exponential backoff, jitter, queues, and concurrency caps |
| AI-22 | Timeout turns a partial result into a complete answer | Inspect client timeout and stop reason | Mark partial output and resume where possible |
| AI-23 | Streaming error swallowed | Preserve SSE terminal events and connection state | Handle error events explicitly; never treat a blank end as success |
| AI-24 | Same prompt drifts across runs | Check temperature, seed, model version, and time | Keep a baseline and add validators for risky workflows |

## Evaluation, cost, and compliance

| ID | Bug / symptom | How to verify | Mitigation and model selection |
| --- | --- | --- | --- |
| AI-25 | Judge bias or self-preference | Blind tests, alternative judges, sampled human review | Versioned rubrics and cross-judging |
| AI-26 | Test state not reset | Run the same questions in different orders | Use a clean context per question and separate multi-turn tests |
| AI-27 | Comparing unit price instead of success cost | Track tokens, retries, failures, and manual repair | Measure cost per success and P95 cost |
| AI-28 | Wrong assumptions about privacy or routing | Compare public FAQs, contracts, and actual model groups | Confirm DPA, retention, and routing before sending sensitive data |

## When xllm.app is relevant

Consider xllm.app only after diagnosis points to one of these needs:

- Comparing multiple models through one OpenAI-compatible entry point.
- Testing long-document workloads on models marked with 1M context.
- Using a Chat Completions, Responses, or Anthropic Messages compatible SDK.
- Estimating model and workload costs from public prices.

If the root cause is a bad prompt, polluted RAG, duplicate tool execution, or a broken project dependency, switching platforms will not automatically fix it. For live models and pricing, check [xllm.app](https://xllm.app/).

## Report template

```text
Bug ID:
Date and timezone:
Platform / project and version:
Full model ID:
Endpoint:
Request and tool schema (secrets removed):
Context utilization:
max_output_tokens:
finish_reason:
Actual result:
Minimal reproduction:
Controlled variables:
```
