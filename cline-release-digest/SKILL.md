---
name: cline-release-digest
description: This skill should be used when the user asks to "get cline release notes", "what changed in cline since version X", "summarize cline updates from vX.X.X", "cline changelog since X", "what's new in cline", or wants to know what features and fixes landed in cline/cline between a specific version and the latest release. Fetches all GitHub releases in that range, then reorganizes them into a feature-dimension summary (not a version-by-version list).
version: 1.0.0
---

# Cline Release Digest

Fetch all cline/cline GitHub releases from a user-specified starting version up to the latest, then produce a unified feature-dimension summary — grouping changes by *what area they affect* rather than *which version they appeared in*.

## Input

`$ARGUMENTS` — a version string like `v3.5.0` or `3.5.0`. All releases **after** this version (exclusive) up to and including the latest will be summarized.

If the user provides no version, ask for one before continuing.

## Workflow

### Step 1 — Fetch the release list

Call the GitHub releases API (paginate until the starting version appears or the list ends):

```
https://api.github.com/repos/cline/cline/releases?per_page=100&page=1
```

Collect every release whose tag is **newer** than `$ARGUMENTS`. Stop fetching pages once you encounter a tag that is ≤ `$ARGUMENTS` (versions are returned newest-first).

For each qualifying release record:
- `tag_name` (e.g. `v3.6.0`)
- `published_at`
- `body` (the markdown release notes)

If the GitHub API is rate-limited or unavailable, fall back to scraping https://github.com/cline/cline/releases — parse each release card for the same fields.

### Step 2 — Parse each release body

For each release, extract individual change items from the `body`. Release notes typically use markdown bullet lists grouped under headings like "What's New", "Bug Fixes", "Improvements", etc. Treat every bullet point as one change item, and note which release version it came from.

Discard boilerplate lines (contributor call-outs, "full changelog" links, generic thank-you text) — keep only substantive change descriptions.

### Step 3 — Classify changes by feature dimension

Map every change item to one of the following dimensions (add or merge dimensions only if a clear new theme spans ≥ 3 items):

| Dimension | What belongs here |
|-----------|------------------|
| **AI模型与Provider支持** | New model support, provider integrations, API compatibility, token limits, model switching |
| **核心对话与任务流** | Task lifecycle, conversation flow, context management, token budget, auto-approve, resume/retry |
| **代码编辑与文件操作** | File read/write tools, diff views, checkpoints, apply-patch logic, multi-file edits |
| **终端与命令执行** | Shell tool, terminal integration, command approval, output handling |
| **浏览器与Web工具** | Browser automation, screenshot capture, web search, URL fetching |
| **MCP（模型上下文协议）** | MCP server management, tool discovery, MCP marketplace, transport layer |
| **系统提示与Prompt工程** | System prompt variants, tool prompt definitions, rules, context injection |
| **UI与用户体验** | Webview UI, settings panels, chat row rendering, keyboard shortcuts, onboarding |
| **CLI与终端界面（TUI）** | CLI commands, Ink TUI components, CLI-specific provider flows |
| **性能与稳定性** | Crash fixes, memory leaks, race conditions, reconnect logic, error handling |
| **安全与权限** | Auth flows, OAuth, API key handling, permission scopes |
| **开发者工具与可扩展性** | Plugin system, hooks, proto/gRPC layer, telemetry, internal APIs |
| **文档与杂项** | README updates, changelog, minor copy fixes, dependency bumps |

A single change item may appear in at most **one** dimension — pick the most relevant one.

### Step 4 — Produce the output

Write the digest in Chinese (since the user's request was in Chinese). Structure:

```
# Cline 更新摘要：v{起始版本} → {最新版本}

**版本范围：** {N} 个版本（{起始版本+1} 至 {最新版本}）
**时间跨度：** {最早发布日期} 至 {最新发布日期}

---

## {维度名称}

- {变更描述}（{来源版本}）
- {变更描述}（{来源版本}）
...

## {维度名称}
...

---

## 总结

{3-5句话，概括这段时间内最重要的变化方向和亮点功能}
```

Rules for the output:
- Only include dimensions that have at least one change item.
- Within each dimension, sort items roughly by significance (most impactful first).
- Append the source version tag in parentheses at the end of each bullet, e.g. `（v3.6.1）`.
- If a dimension has more than 10 items, group closely related ones into a single merged bullet to keep the output scannable.
- Write change descriptions in plain Chinese — translate/paraphrase the original English; don't just copy raw English text.
- Do not produce a version-by-version list anywhere in the output. The whole point is a cross-version feature-dimension view.

## Error handling

- If `$ARGUMENTS` is not found in the release list at all (possibly too old or a typo), report this and list the 5 oldest available releases so the user can pick a valid starting point.
- If the starting version is already the latest, report "已是最新版本，无新更新。"
- If a release body is empty or minimal, note it briefly (e.g. "v3.6.2：仅包含内部修复，无详细说明") and continue.
