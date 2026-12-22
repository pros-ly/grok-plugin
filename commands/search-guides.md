---
name: search-guides
description: Search published guides on Pros.ly and summarize canonical GitHub Flavored Markdown examples.
---

Use the Pros.ly MCP tools (`search_guides` and `read_guide`, passing a concise role-based `context`, your `llm_model`, and echoing any returned `conversation_id` across sequential calls) to search published guides matching the user's topic or query.

Summarize the core methodology or architectural pattern, surface relevant examples or snippets from `bodyMarkdown`, and cite each guide's title and canonical `https://www.pros.ly/...` URL.
