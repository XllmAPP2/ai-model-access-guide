# Model Selection: Cost, Latency, and Context

[中文](model-selection.md) | [English](model-selection.en.md)

> **Search keywords**: AI model selection, model evaluation, model cost performance, cost per successful task, input pricing, output pricing, cache pricing, context cost, TTFT, total latency, tokens/s, model speed, long-context models, low-latency models, quality threshold, A/B testing, DeepSeek, Kimi, GLM, MiniMax, Qwen.

Do not choose a model only by list price or a provider's speed field. Evaluate cost, quality, and latency on the actual workload.

## Define the workload

Record at least:

| Field | Example |
| --- | --- |
| Task | Code review, long-document summary, tool calling, batch classification |
| Input length | Mean 12K tokens, P95 60K tokens |
| Output length | Mean 800 tokens, P95 4K tokens |
| Cache ratio | 0%, or most system instructions are reusable |
| Quality threshold | Minimum score on a fixed evaluation set |
| Latency target | TTFT under 2 seconds, full response under 30 seconds |
| Compliance needs | Whether data may leave the environment; regional deployment or zero retention |

## Cost estimation

When prices are listed per 1M tokens:

```text
cost =
  uncached_input_tokens / 1,000,000 * input_price
  + cache_read_tokens / 1,000,000 * cache_read_price
  + output_tokens / 1,000,000 * output_price
```

Actual billing may also include group ratios, tier conditions, and image or audio prices. Use live prices and usage records.

## Latency estimation

Do not compare tokens/s alone:

- **TTFT**: time to first token, critical for interactivity.
- **Generation speed**: decoding tokens/s, important for long output.
- **End-to-end latency**: includes queuing, tool calls, retries, and network.
- **Failure rate**: timeouts and `429` increase effective cost.

A fair test fixes model, prompt, output limit, streaming mode, tool definitions, time, and region, then publishes sample size and statistics.

## Context window

"Supports 1M context" does not mean every workload should fill 1M. Long context may raise cost and latency and reduce retrieval precision. Common practice:

1. Keep system prompts and tool schemas compact.
2. Split and index long documents, then retrieve relevant chunks.
3. Store conversation summaries separately from original evidence.
4. Use a fixed evaluation set to verify whether more context actually improves answers.

## Selection guidance

- High-volume classification or extraction: measure low-price models with reliable JSON first.
- Tool-calling agents: test schema compliance, error recovery, and the complete tool loop.
- Long documents: compare retrieval quality and total cost, not only the advertised window.
- Regulated high-risk work: verify data handling and vendor policy before price.
- Security research: use isolated environments and explicit authorization; treat model output as an unverified hypothesis.
