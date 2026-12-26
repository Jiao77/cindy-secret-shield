# 密盾脱敏 (`cindy-secret-shield`)

<p align="center">
  <a href="README.md">English</a> · <strong>简体中文</strong>
</p>

一款受 [Magpie](https://github.com/yetone/magpie) 隐私脱敏启发的 [Cindy](https://github.com/makecindy/cindy) 插件：在请求发往 AI 厂商之前，自动将密码、API Key、私钥、JWT、连接串密码与鉴权请求头替换为确定性占位符；在本地执行工具时还原为真实值，并对输出二次脱敏。

## 核心能力

1. **发往 AI 厂商前自动脱敏（`will-model-request`）**：开启 `subscribe.defaultOn: true`，本机 **Pi / Codex / Claude Code** 任务（含新对话首条消息）默认自动脱敏。同一明文始终映射为同一占位符（如 `{{PASSWORD_a1b2c3d4}}`、`{{API_KEY_k3v9x2mq}}`），保住 Prompt Cache；明文仅留存内存，绝不落盘。
2. **工具调用时本地还原真值**：提供 `run_with_secrets`（本地还原命令与环境变量中的占位符并执行，返回前二次脱敏 stdout/stderr）和 `write_with_secrets`（本地还原并写入/替换工作目录内文件，严格校验本地可写与防路径逃逸），同时在支持的引擎上通过 `did-tool-result` 兜底脱敏工具输出。
3. **右侧面板与规则设置页**：提供仅内存的「敏感值保险箱」（适合无特征纯密码）、脱敏试测台、实时活动日志，以及内置检测开关、可选 PII（邮箱/手机号/校验通过的身份证/Luhn 校验银行卡）、自定义前缀或正则规则与白名单。

## 安装方式

- 前往 [Releases](https://github.com/Jiao77/cindy-secret-shield/releases) 下载 `cindy-secret-shield-<version>.cindy`，在 Cindy 侧栏 **「插件」** 中导入（或直接拖入/双击安装）。
- 已配置 `"githubRelease": "Jiao77/cindy-secret-shield"`，Cindy 桌面端支持自动检查本仓库的新版本 Release。

## 开源协议

Apache-2.0
