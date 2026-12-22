---
name: build-course
description: Build a private multi-section course curriculum with nested lesson guides in Pros.ly Studio.
---

Structure and save a private multi-section course in Pros.ly Studio (`published: false`) using `upsert_course`, `upsert_course_section`, and `create_guide_in_section` (passing a concise role-based `context`, your `llm_model`, and echoing any returned `conversation_id` across sequential calls).

Organize sections sequentially (`position: 0, 1, 2...`), draft thorough Markdown lesson guides for each section, and share the Studio review links (`https://www.pros.ly/studio/courses`). Keep the course and lesson guides private until the user explicitly reviews and approves publication.
