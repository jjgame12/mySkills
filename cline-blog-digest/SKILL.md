---
name: cline-blog-digest
description: This skill should be used when the user asks to "read cline blog", "fetch cline.bot blog", "summarize cline blog posts", "digest cline blog", "get blog posts from cline.bot", or wants to retrieve and analyze blog content from https://cline.bot/blog since a specific date. Fetches all posts on or after the given date, summarizes each one, and evaluates their relevance to AI-assisted coding work.
version: 1.0.0
disable-model-invocation: true
---

# Cline Blog Digest

Fetch, summarize, and analyze blog posts from https://cline.bot/blog published on or after a given date.

## Input

`$ARGUMENTS` — a date in `YYYY-MM-DD` format (e.g. `2025-01-01`). All blog posts published on or after this date will be included.

## Workflow

### Step 1 — Fetch the blog index

Fetch https://cline.bot/blog and extract all blog post entries. For each entry collect:
- Title
- URL (absolute, prefixed with `https://cline.bot` if relative)
- Publication date (ISO-8601 preferred; parse from any displayed format)
- Short excerpt or description if available

If the page uses pagination or a "load more" mechanism, fetch subsequent pages until no posts newer than `$ARGUMENTS` appear.

### Step 2 — Filter by date

Discard any post whose publication date is strictly before `$ARGUMENTS`. Keep only posts published **on or after** `$ARGUMENTS`.

If no posts satisfy the filter, report this clearly and stop.

### Step 3 — Fetch and summarize each post

For every qualifying post, fetch the full article URL and produce a structured summary:

```
### [Post Title](URL)
**Date:** YYYY-MM-DD

**Summary (3–5 sentences):**
<concise summary of the main ideas, announcements, or technical content>

**Key Points:**
- <bullet 1>
- <bullet 2>
- <bullet 3 if applicable>
```

Fetch posts sequentially to avoid rate-limiting issues. If a fetch fails, note the error and continue.

### Step 4 — AI-assisted coding relevance analysis

After summarizing all posts, add a section:

```
---
## AI-Assisted Coding Relevance Analysis
```

For each post, evaluate:

1. **Relevance level**: High / Medium / Low / Not relevant
2. **Why it matters** (if relevant): How does this content help developers who use AI coding tools day-to-day? Consider:
   - New features or capabilities in Cline or similar AI coding assistants
   - Workflow improvements, best practices, or productivity tips
   - Integrations with IDEs, APIs, or developer toolchains
   - Insights about prompting, context management, or agentic coding patterns
   - Research findings about AI code quality, safety, or performance
   - Community patterns, use cases, or real-world adoption stories

Format each evaluation as:

```
#### [Post Title] — Relevance: <High|Medium|Low|Not Relevant>
<1–3 sentences explaining the relevance (or lack thereof) for AI-assisted coding practitioners>
```

### Step 5 — Overall digest summary

End with a brief (3–5 sentence) overall summary of the period's blog activity and its collective significance for anyone working with AI coding tools.

## Output format example

```
# Cline Blog Digest — Posts since 2025-06-01

## Posts Found: 4

---
### [Title of Post 1](https://cline.bot/blog/post-1)
**Date:** 2025-06-10

**Summary:**
...

**Key Points:**
- ...
- ...

---
### [Title of Post 2](https://cline.bot/blog/post-2)
...

---
## AI-Assisted Coding Relevance Analysis

#### Title of Post 1 — Relevance: High
...

#### Title of Post 2 — Relevance: Medium
...

---
## Overall Summary
...
```

## Notes

- If the blog page does not clearly display publication dates, use any date signals available (URL slugs, metadata, page content, or structured data in `<script type="application/ld+json">`).
- Do not fabricate content. If an article cannot be fetched, state that clearly.
- Write summaries in Chinese if the user's request was in Chinese; otherwise use English.
