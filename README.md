# Workspace Git Change Summary (`workspace_git_summary`)

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)
[![Version](https://img.shields.io/badge/Version-v1.0.0-brightgreen.svg)](./CHANGELOG.md)
[![Type](https://img.shields.io/badge/Type-tools-7c3aed.svg)](https://marketplace.ostrojs.com/tools/workspace_git_summary)
[![Category](https://img.shields.io/badge/Category-git-f59e0b.svg)](https://marketplace.ostrojs.com/tools/workspace_git_summary)
[![Marketplace](https://img.shields.io/badge/Marketplace-Ostro%20Cowork-0ea5e9.svg)](https://marketplace.ostrojs.com/tools/workspace_git_summary)
[![Team](https://img.shields.io/badge/Team-%40OstroCowork%2Ftools-1f2937.svg)](https://github.com/OstroCowork/workspace_git_summary)

Returns current Git branch, short status, and recent commit summary for the active workspace.

---

## Package Files

| File | Purpose |
| :--- | :--- |
| [`tool.json`](./tool.json) | Canonical tool manifest, JSON parameter schema, command template, and repository metadata |
| [`CHANGELOG.md`](./CHANGELOG.md) | Release history (`1.0.0` baseline) |
| [`README.md`](./README.md) | Package overview and documentation |

---

## Tool Runtime Specification

- **Extension Type:** `tools` (`git`)
- **Publisher Tier:** `official_default` · **Audience:** `agent_callable` · **Removable:** `true`
- **Runner Type:** `command`
- **Execution Mode:** `read_only`
- **Permissions:** None declared (`read_only` command runner)

---

## Parameters Schema

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `limit` | `number` | No | Number of recent commits to display (default `5`). |

---

## Command Behavior (`tool.json`)

Executes the read-only command template inside the active workspace:

```sh
git status -sb && echo "---" && git log -n {{limit}} --oneline
```

1. Prints the current branch tracking header and short working-tree status (`git status -sb`).
2. Outputs a `---` separator followed by the last `{{limit}}` commits in `--oneline` format.

Invoke in chat via `@tools:workspace_git_summary` or automatic agent tool selection.

---

## Install & Links

- **Ostro Marketplace:** [https://marketplace.ostrojs.com/tools/workspace_git_summary](https://marketplace.ostrojs.com/tools/workspace_git_summary)
- **Repository:** [https://github.com/OstroCowork/workspace_git_summary](https://github.com/OstroCowork/workspace_git_summary)
- **Issues:** [https://github.com/OstroCowork/workspace_git_summary/issues](https://github.com/OstroCowork/workspace_git_summary/issues)

---

Copyright © 2026 Amar Kumar Singh (OstroJS / Ostro Cowork) — Apache-2.0
