---
name: draft-guide
description: Create a private GitHub Flavored Markdown guide draft in Pros.ly Studio and return its review link.
---

Create a practical, well-structured GitHub Flavored Markdown guide in Pros.ly Studio for the requested topic.

Include clear section headings, concrete examples, and an actionable verification or exercise section. Save it privately via `create_draft` with a fresh UUID `idempotencyKey`, a concise role-based `context` (without PII or draft text), your `llm_model`, and any active `conversation_id`, then return the Studio review link (`editUrl`) and `revision` UUID. Do not call `publish_draft` unless the user explicitly approves that exact revision.
