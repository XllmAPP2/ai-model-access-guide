# Open-Source Project Compatibility and Reporting Checklist

[中文](project-compatibility-checklist.md) | [English](project-compatibility-checklist.en.md)

> **Search keywords**: open-source project will not start, AI project setup failed, project compatibility, minimal reproduction, environment variables, dependency conflict, Docker compatibility, Node version, Python version, Go version, API Base URL, model ID, permission check, network troubleshooting, GitHub issue template, security audit, credential leak.

A good issue helps maintainers reproduce the problem and helps future searchers find the same solution.

## Before reporting

1. Search existing issues, release notes, and documentation.
2. Check whether upstream is archived, moved, or renamed.
3. Pin a specific commit, tag, or image digest.
4. Remove API keys, cookies, personal data, internal hostnames, and full offensive payloads.
5. Reproduce with owned data or a public minimal example.

## Required information

| Category | Details |
| --- | --- |
| Version | Commit SHA, tag, release, or image digest |
| Environment | OS, CPU architecture, container runtime, Node/Python/Go versions |
| Installation | Official release, source build, Docker, package manager |
| Configuration | Required environment variable names and non-sensitive values; no secrets |
| Model access | Base URL, model ID, endpoint type, group, SDK version |
| Reproduction | Minimal ordered commands and expected output |
| Actual result | Error message, status, request ID, time, and timezone |
| Already ruled out | Network, credentials, quota, proxy, and version compatibility |
| Safety scope | Isolated environment and authorization for any target |

## Suggested version bundle

```text
Project:
Version / commit:
Environment:
Start command:
Minimal configuration (secrets removed):
Reproduction:
Expected result:
Actual result:
Logs (secrets removed):
```

## Information maintainers should publish

- Status: maintained, archived, moved, or discontinued.
- Supported runtimes and minimum versions.
- External dependencies and required API types.
- Known compatibility limits and security warnings.
- How to build and verify from source.
- Official issue, security-report, and contribution channels.
- Clear license and usage boundaries.

## Project security checks

Before running an unfamiliar AI project:

- Build from a traceable source.
- Pin dependencies and container image digests.
- Bind management interfaces to loopback or controlled networks.
- Review requests for high privileges, host networking, Docker socket access, or cloud credentials.
- Look for unnecessary outbound callbacks, update endpoints, or telemetry.
- Use isolated networks, dedicated accounts, and authorized targets only.
