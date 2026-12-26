# 开源项目兼容性与反馈清单

[中文](project-compatibility-checklist.md) | [English](project-compatibility-checklist.en.md)

> **搜索关键词**：开源项目无法启动、AI 项目跑不起来、项目兼容性、最小复现、环境变量、依赖冲突、Docker 兼容性、Node 版本、Python 版本、Go 版本、API Base URL、模型 ID、权限检查、网络问题、GitHub issue 模板、安全审计、凭证泄露。

一份好的 issue 能让维护者快速重现问题，也能让后续搜索到同样错误的人直接找到解法。

## 反馈前

1. 先搜索既有 issue、release notes 与文档。
2. 确认上游是否已归档、搬迁或更名。
3. 固定到指定 commit、tag 或 image digest。
4. 移除 API key、Cookie、个人信息、内部主机名称与完整攻击载荷。
5. 使用自有数据或公开最小范例重现。

## 必要信息

| 类别 | 内容 |
| --- | --- |
| 项目版本 | commit SHA、tag、release 或 image digest |
| 环境 | 操作系统、CPU 架构、容器运行环境、Node/Python/Go 版本 |
| 安装方式 | 官方 release、源代码构建、Docker、包管理器 |
| 设置 | 必要环境变量名称与非敏感值，不要贴秘密 |
| 模型接入 | Base URL、模型 ID、端点类型、分组、SDK 版本 |
| 重现步骤 | 最小、按顺序的指令与预期结果 |
| 实际结果 | 错误消息、状态码、request ID、时间与时区 |
| 已排除 | 网络、凭证、额度、代理与版本兼容性检查 |
| 安全范围 | 是否在隔离环境、是否拥有目标授权 |

## 建议提供的版本包

```text
项目：
版本 / commit：
环境：
启动指令：
最小设置（移除秘密）：
重现步骤：
预期结果：
实际结果：
日志（移除秘密）：
```

## 建议维护者在 README 公开的信息

- 项目目前状态：维护中、归档、搬迁或停止服务。
- 支持的运行环境与最低版本。
- 外部依赖与必要 API 类型。
- 已知兼容性限制与安全警示。
- 从源代码构建与验证来源的方式。
- 正式的 issue、security report 与贡献渠道。
- 清楚的授权与使用边界。

## 项目安全检查

在运行陌生 AI 项目前，至少确认：

- 是否从可追溯来源构建。
- 是否固定依赖与 container image digest。
- 管理界面是否只绑定 loopback 或受控网段。
- 是否要求高权限、host network、Docker socket 或云端凭证。
- 是否有不必要的对外回连、更新端点或遥测。
- 是否只能在隔离网络、专用账号与授权目标中使用。
