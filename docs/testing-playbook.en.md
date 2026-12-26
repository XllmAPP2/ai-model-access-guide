# AI Model Testing Playbook

[中文](testing-playbook.md) | [English](testing-playbook.en.md)

> **Search keywords**: AI model testing, LLM evaluation, model comparison test, A/B testing, context testing, long-context testing, tool-calling test, JSON validity rate, TTFT, P50, P95, tokens/s, cost per successful task, sample size, regression testing, fixed test set, model performance testing, benchmark.

Use this playbook to determine whether an AI model really became worse, compare models, validate context limits, and estimate cost. The goal is to separate model capability from access settings and test-harness artifacts.

## Before testing

Fix these variables:

- Date, timezone, region, and client environment.
- Vendor, full model ID, endpoint, and group.
- System prompt, tool schema, output limit, and temperature.
- Streaming, reasoning, and cache settings.
- Grading rules, pass threshold, and dataset version.
- SDK, proxy, and framework versions.

Change one variable at a time. Do not swap model, prompt, and judge together.

## Six-stage workflow

### 1. Smoke test

Use one to three short prompts to verify:

- The key and endpoint work.
- The response shape is correct.
- `usage` and `finish_reason` are readable.
- Streaming and non-streaming behavior agree.

### 2. Capability regression

Prepare a fixed question set covering at least:

- Instruction following.
- Facts and citations.
- Code modification.
- Structured output.
- Multi-step planning.
- Appropriate refusal or escalation on high-risk workflows.

### 3. Context utilization tests

Test the same key facts at 25%, 50%, 75%, and 90% context utilization. Record:

- Whether system instructions still apply.
- Whether facts at the beginning, middle, and end remain retrievable.
- Whether tool schemas remain complete.
- Whether answers begin to ignore citations or contradict themselves.

### 4. Tool-calling tests

Start with one tool and two required fields, then add complexity:

- JSON validity rate.
- Argument type accuracy.
- Multi-step task completion.
- Duplicate calls and side effects.
- Step limits and stop conditions.

### 5. Reliability tests

Rerun fixed questions at different times and record:

- Success rate and failure type.
- `429`, timeout, and `5xx` rates.
- Average retry count.
- Result distribution for identical input.

### 6. Cost tests

Track separately:

- Input, cache read, cache write, and output tokens.
- Cost per request.
- Cost per successful task.
- Extra cost caused by failures and retries.

## Required metrics

| Metric | Definition |
| --- | --- |
| Task pass rate | Success rate on the fixed dataset |
| JSON valid rate | First-pass structured-output parse rate |
| Tool success rate | Completed tool calls without duplicate side effects |
| Context hit rate | Retrieval rate for key facts by position and utilization |
| TTFT | Time to first token |
| Total latency | Time to finish the full response |
| Output tokens/s | Independently measured speed, separate from catalog fields |
| Failure rate | Failed requests divided by all requests |
| Cost per success | Total cost divided by successful tasks |
| P50 / P95 | Typical and tail experience, not only the mean |

## Fair model comparison

1. Use the same question set and judge for every model.
2. Run the baseline first, then schedule candidate models together.
3. Write model ID, parameters, and output limits into the result record.
4. Preserve raw outputs and failure cases.
5. Randomize question order to reduce cache and time bias.
6. Collect enough samples to support the conclusion, then publish P50, P95, and intervals.

## Using xllm.app for A/B tests

With xllm.app, you can compare catalog models through the same Base URL and harness:

1. Read the current models and full IDs from the [xllm.app pricing page](https://xllm.app/pricing).
2. Fix prompt, schema, output limit, and judge.
3. Run the same dataset across models in sequence.
4. Include failed requests, retries, and truncation in the result.
5. Choose by task success rate and cost per success, not catalog speed or price per 1M tokens alone.

A 1M-token context is a test envelope, not a quality guarantee. Verify platform policy, data routing, and retention terms separately.
