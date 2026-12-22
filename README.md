# Pros.ly Plugin for Grok

Connect **Grok** and **Grok Build** to **[Pros.ly](https://www.pros.ly)** (`https://www.pros.ly/api/mcp`) — a publishing studio and learning platform for GitHub Flavored Markdown guides, multi-section video and prose courses, and organization communities.

Search and read published guides, author and revise private Markdown drafts in Pros.ly Studio, structure nested `Courses -> Sections -> Guides` curricula, manage Organization Community Hubs, upload banners and long-form videos, query Studio readership and creator payout analytics, and publish reviewed revisions.

---

## Installation

In **Grok Build**, open `/plugin`, search for **prosly**, and install.

On first connection, Grok opens the Pros.ly OAuth 2.1 consent screen in your browser (`https://www.pros.ly/account/connect`). Sign in with your Pros.ly account, click **Enable all** (or select individual scopes), and click **Allow access**. No API keys or secrets are stored in `.mcp.json` or pasted into chat.

---

## Included Components

- **Hosted MCP Server (`prosly`)** — `https://www.pros.ly/api/mcp` (`http` / Streamable HTTP, OAuth 2.1 + PKCE + CIMD).
- **Skill (`prosly`)** — End-to-end authoring workflow for guides, multi-section courses, communities, media uploads, and revision-gated publishing guardrails.
- **Slash Commands (`commands/`)**:
  - `search-guides` — Search published Pros.ly guides and summarize canonical GitHub Flavored Markdown examples.
  - `draft-guide` — Create a private Markdown guide draft in Pros.ly Studio and return its Studio review link.
  - `build-course` — Build a private multi-section course curriculum with nested lesson guides in Pros.ly Studio.
  - `studio-analytics` — Report 7-day/14-day views, reading-depth completion, top guides, reader comments, and payout metrics.

---

## MCP Tools & OAuth Scopes (40 Creator Tools)

Every tool carries MCP safety annotations (`title`, `readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`) so Grok distinguishes read-only lookups from private Studio writes and live publication:

| Scope | Tools | Capabilities |
| --- | --- | --- |
| `guides:read` | `search_guides`, `read_guide`, `public_stats` | Search published guides by topic/keyword, read exact stored GitHub Flavored Markdown with canonical URLs, and inspect platform counts. |
| `drafts:read` | `list_drafts`, `read_draft` | List and read your private unpublished Studio drafts and `editUrl` review links. |
| `drafts:write` | `create_draft`, `update_draft` | Create and update private Studio drafts with UUID `idempotencyKey` and `expectedRevision` optimistic concurrency protection. |
| `revisions:read` | `list_guide_revisions`, `read_guide_revision` | Inspect pending private working copies of already-published guides. |
| `revisions:write` | `save_guide_revision` | Save edits to a published guide's private working copy without modifying the live page. |
| `guides:publish` | `publish_draft`, `publish_guide_revision` | Release an explicitly approved draft or working-copy revision to a live canonical URL. |
| `orgs:read`, `orgs:write` | `get_plan_and_pricing_status`, `list_my_organizations`, `create_organization`, `update_organization`, `assign_organization_member` | Check plan eligibility, create and configure Organizations with branding, and manage team seats. |
| `courses:read`, `courses:write` | `list_courses`, `get_course_curriculum`, `upsert_course`, `upsert_course_section`, `delete_course_section`, `reorder_course_sections`, `attach_guide_to_section`, `remove_guide_from_section`, `create_guide_in_section` | Build and manage nested `Courses -> Sections -> Guides` curricula with optional high-res banners and video trailers. |
| `communities:read`, `communities:write` | `get_community_portal`, `update_community_settings`, `create_community_post`, `create_community_event` | Inspect Community Hubs, configure spaces, and publish community posts and live events. |
| `media:upload` | `begin_media_upload`, `finish_media_upload`, `import_media_from_url`, `prepare_large_media_upload`, `finalize_large_media_upload`, `generate_ai_banner` | Upload static images (≤ 3 MiB), short animations (≤ 10 MiB), high-res banners (≤ 8 MiB), long-form HD/4K videos, and Lab `.zip` archives, or generate 16:9 covers via AI. |
| `analytics:author` | `author_analytics`, `author_guide_metrics`, `author_activity`, `revenue_analytics` | Query 7-day/14-day view velocity, reading-depth completion, reaction breakdowns, per-guide rankings, reader discussions, and creator payouts. |

---

## Example Prompts

- *"Search Pros.ly for published TypeScript guides and summarize their practical patterns with canonical URLs."*
- *"Create a private Pros.ly Studio draft on Postgres indexing strategies with a hands-on verification lab and share the Studio review link."*
- *"Build a private 3-section course in Pros.ly Studio on modern CSS architecture and return the Studio course link for review."*
- *"Check my Pros.ly Studio analytics, rank my published guides by interactions, and summarize recent reader comments."*

---

## Authentication, Network Endpoints & Security

This plugin ships **no shell hooks (`hooks.json`), no local binaries, and no `postinstall` scripts**, and it requests **no local filesystem secret access**. All operations execute over authenticated HTTPS against Pros.ly's first-party endpoints:

- `https://www.pros.ly/api/mcp` — Hosted Streamable HTTP MCP endpoint (`Authorization: Bearer <access_token>`).
- `https://www.pros.ly/.well-known/oauth-protected-resource/api/mcp` & `https://www.pros.ly/.well-known/oauth-authorization-server` — RFC 9728 / RFC 8414 OAuth 2.1 discovery metadata (`client_id_metadata_document_supported: true`, `code_challenge_methods_supported: ["S256"]`).
- `https://www.pros.ly/account/connect` & `https://www.pros.ly/api/oauth/token` — Browser consent screen and PKCE authorization-code token exchange.
- First-party presigned object-storage upload URLs (returned only when `begin_media_upload` or `prepare_large_media_upload` is explicitly invoked by an authenticated author with `media:upload` scope).

Connected sessions can be inspected or revoked anytime at [Account → Connected clients](https://www.pros.ly/account#connections-heading).

---

## Documentation, Support & License

- **Documentation:** [Connect to Pros.ly](https://www.pros.ly/docs/connect) · [MCP Tool Reference](https://www.pros.ly/docs/tools)
- **Support:** [pros.ly/support](https://www.pros.ly/support) (`support@pros.ly`)
- **Policies:** [Privacy Policy](https://www.pros.ly/privacy) · [Terms of Service](https://www.pros.ly/terms)
- **License:** Plugin files are distributed under the [MIT License](LICENSE) (`Copyright (c) 2026 WellSpun LLC`).
