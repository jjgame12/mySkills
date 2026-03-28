---
name: anthropic-engineering-digest
description: Use this skill when the user asks to "get anthropic engineering articles", "fetch anthropic engineering blog", "summarize anthropic engineering posts", "anthropic engineering digest", "what did anthropic engineering publish", or wants to retrieve and analyze content from https://www.anthropic.com/engineering since a specific date. Accepts an optional start date; defaults to the past 7 days. Summarizes each article and evaluates its reference value for AI-assisted coding and context engineering optimization.
version: 1.0.0
disable-model-invocation: true
---

# Anthropic Engineering Digest

Fetch, summarize, and analyze articles from https://www.anthropic.com/engineering published on or after a given date.

## Input

`$ARGUMENTS` — an optional date in `YYYY-MM-DD` format (e.g. `2025-03-01`).

- If provided: include all articles published **on or after** that date.
- If omitted or empty: default to **7 days before today** (i.e. `today - 7 days`).

## Workflow

### Step 1 — Resolve the start date

If `$ARGUMENTS` is a valid `YYYY-MM-DD` date, use it as `START_DATE`.
Otherwise set `START_DATE = today - 7 days`.

Announce the resolved date range at the top of the output:
> Fetching Anthropic Engineering articles from **{START_DATE}** to **{TODAY}**

### Step 2 — Fetch the article index

Fetch https://www.anthropic.com/engineering and extract all article entries visible on the page. For each entry collect:
- Title
- Absolute URL (prefix with `https://www.anthropic.com` if the href is relative)
- Publication date (parse from displayed text, URL slug, or `<script type="application/ld+json">` structured data)
- Short excerpt or description if available

If the page uses pagination or a "Load more" mechanism, continue fetching until articles older than `START_DATE` appear or no more pages exist.

### Step 3 — Filter by date

Keep only articles whose publication date is **on or after** `START_DATE`.

If no articles satisfy the filter, report this clearly and stop.

### Step 4 — Fetch and summarize each article

For every qualifying article, fetch the full article URL and produce a structured summary:

```
### [Article Title](URL)
**Date:** YYYY-MM-DD

**Summary (3–5 sentences):**
<Concise summary of the core ideas, methods, findings, or announcements>

**Key Points:**
- <bullet 1>
- <bullet 2>
- <bullet 3 if applicable>
```

Fetch articles sequentially to avoid rate-limiting. If a fetch fails, note the error and continue with the next article.

### Step 5 — Reference value analysis

After summarizing all articles, add this section:

```
---
## 参考价值分析
```

For each article, evaluate along **two dimensions**:

#### Dimension A — AI 辅助编码参考价值
How useful is this article for developers who use AI coding assistants (Claude Code, Cursor, Copilot, etc.) day-to-day? Consider:
- New models, APIs, or capabilities that affect AI code generation quality
- Tool integrations, IDE plugins, or agentic coding patterns
- Prompting strategies, multi-turn conversation design for coding tasks
- Benchmarks or evaluations of code quality, correctness, safety
- Real-world case studies or workflows for AI-assisted development

#### Dimension B — 上下文工程优化参考价值
How useful is this article for practitioners working on context engineering (managing what goes into the model's context window to maximize output quality)? Consider:
- Context window management strategies (what to include, compress, or omit)
- Long-context retrieval, RAG, memory systems, or caching techniques
- Prompt architecture: system prompts, few-shot design, instruction clarity
- Token efficiency, latency/cost tradeoffs in context construction
- Research on how context composition affects model behavior or faithfulness

Format each evaluation as:

```
#### [Article Title]

| 维度 | 评级 | 说明 |
|------|------|------|
| AI 辅助编码 | 高 / 中 / 低 / 不相关 | <1–2 句具体说明> |
| 上下文工程优化 | 高 / 中 / 低 / 不相关 | <1–2 句具体说明> |

**综合建议：** <针对使用 AI 编码工具和进行上下文优化的工程师，这篇文章值不值得精读、速览或跳过，一句话建议>
```

### Step 6 — Period summary

End with a brief (3–5 sentence) overall digest of the period:
- What themes or directions dominated Anthropic Engineering's publishing?
- What are the 1–2 most impactful articles for the two focus areas above?
- Any emerging patterns worth watching?

## Output format example

```
# Anthropic Engineering Digest
**时间范围：** 2026-03-20 → 2026-03-27

## 共找到文章：3 篇

---
### [How We Built X](https://www.anthropic.com/engineering/how-we-built-x)
**Date:** 2026-03-25

**Summary:**
...

**Key Points:**
- ...
- ...

---
### [Article 2 Title](...)
...

---
## 参考价值分析

#### How We Built X

| 维度 | 评级 | 说明 |
|------|------|------|
| AI 辅助编码 | 高 | 详细介绍了 ... |
| 上下文工程优化 | 中 | 涉及 ... |

**综合建议：** 值得精读，尤其是第 3 节关于 ... 的部分。

---
## 总结

本周 Anthropic Engineering 发布了 3 篇文章，主要聚焦于 ...
```

## Notes

- If the engineering page does not clearly display publication dates, infer from URL slug patterns (e.g. `/2026/03/article-name`), HTML metadata, or structured data in `<script type="application/ld+json">`.
- Do not fabricate content. If an article cannot be fetched, state that clearly and skip it.
- **Output language:** Always respond in Chinese (Simplified) regardless of the input language, since this skill was configured by a Chinese-speaking user.
- Ratings use Chinese: 高 / 中 / 低 / 不相关
