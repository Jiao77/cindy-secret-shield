# Secret Shield (`cindy-secret-shield`)

<p align="center">
  <strong>English</strong> · <a href="README.zh-CN.md">简体中文</a>
</p>

A [Cindy](https://github.com/makecindy/cindy) plugin inspired by [Magpie](https://github.com/yetone/magpie)'s privacy masking: masks passwords, API keys, private keys, JWTs, URL passwords, and auth headers with deterministic in-memory placeholders before model requests leave your machine, and restores them locally during tool execution.

## How it works

1. **Mask before sending (`will-model-request`)**: Intercepts outgoing model payloads across local **Pi**, **Codex**, and **Claude Code** tasks (`subscribe.defaultOn: true`) and replaces detected secrets with deterministic placeholders such as `{{PASSWORD_a1b2c3d4}}` or `{{API_KEY_k3v9x2mq}}`. Plaintext values live in memory only and are never written to settings or disk.
2. **Restore locally during tool execution**: Exposes `run_with_secrets` (run shell commands with restored command/env values and re-masked stdout/stderr) and `write_with_secrets` (write or replace files in the local workspace with restored values), plus `did-tool-result` output guarding on supported engines.
3. **Side panel & settings**: Manage built-in detectors, optional PII categories (Email, Phone, Chinese ID with checksum, Luhn-verified Bank Card), custom prefix/regex rules, allowlist, an in-memory vault for unstructured passwords, a redaction playground, and live activity logs.

## Install

- **From GitHub Releases**: Download `cindy-secret-shield-<version>.cindy` from [Releases](https://github.com/Jiao77/cindy-secret-shield/releases) and import it into Cindy (**Plugins → Import local plugin**), or paste this repository URL into Cindy's GitHub Release plugin installer.
- **Updates**: Local installs automatically check this repository's GitHub Releases (`githubRelease: "Jiao77/cindy-secret-shield"`).

## License

Apache-2.0
