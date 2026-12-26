# Error Codes and Troubleshooting Order

[中文](error-codes.md) | [English](error-codes.en.md)

> **Search keywords**: AI API error codes, HTTP 401, HTTP 403, HTTP 404, HTTP 408, HTTP 413, HTTP 422, HTTP 429, HTTP 500, HTTP 502, HTTP 503, HTTP 504, invalid_api_key, model not found, context_length_exceeded, rate limit, gateway timeout, account banned, request too large, request ID.

Before troubleshooting, save the raw HTTP status, response body, time, request ID, model ID, and endpoint. Never publish keys, cookies, full prompts, or internal network details.

## Quick reference

| Status | Common cause | Check first | Avoid |
| --- | --- | --- | --- |
| `400` | Invalid JSON, parameters, schema, context, or model name | Reproduce with the smallest request and inspect required fields and model ID | Rewriting prompts without reading the error body |
| `401` | Missing or invalid API key | Key source, whitespace, expiry, or revocation | Pasting the key into an issue |
| `403` | Permission, group, model, region, or policy restriction | Account permission, key scope, model availability, terms | Creating accounts repeatedly or evading limits |
| `404` | Missing URL, endpoint, model, or project version | Whether the Base URL includes `/v1`, correct path, and model retirement | Guessing model IDs |
| `408` | Request or upstream timeout | Shorter input, higher client timeout, proxy checks | Unlimited retries of a large request |
| `413` | Request too large | Attachments, image resolution, history size | Splitting one large file into parallel resends |
| `422` | Semantic validation failure | Schema, enums, and tool definitions | Ignoring errors wrapped by the framework |
| `429` | Request, token, concurrency, or quota limit | `Retry-After`, usage graphs, and concurrency | Immediate unlimited retries |
| `500` | Internal upstream or platform error | Request ID and status announcements | Retry flooding |
| `502` / `503` | Upstream unavailable, insufficient capacity, or maintenance | Status page and retry policy | Treating it as a model refusal |
| `504` | Gateway timeout | Short non-streaming test, timeout settings, region | Sending many large requests at once |

## A model refusal is not an ordinary HTTP error

A policy refusal may return `200`, or it may appear as a provider-specific `400`, `403`, or content field. Follow the error body and provider documentation rather than the status code alone.

When the response clearly cites policy or safety limits, adjust scope and data first. Do not attempt a bypass. If the platform made a mistake, use its formal appeal or support channel and avoid posting sensitive content publicly.

## Minimal reproduction template

```text
Date and timezone:
Platform / version:
Full model ID:
Endpoint:
SDK / framework and version:
Streaming:
Approximate input tokens:
Approximate output tokens:
Tools used:
HTTP status:
Error body (secrets removed):
Request ID:
Minimal checks already performed:
```

## Log safety

- Store API keys in environment variables or a secret manager.
- Redact `Authorization`, cookies, tokens in query strings, and personal data.
- Request IDs and timestamps are often more useful than full prompts.
- Confirm retention, cross-border transfer, and training policies before sending enterprise data.
