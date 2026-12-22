---
name: prosly
description: >-
  Search and read guides on Pros.ly, create and manage Organizations and
  Free/Paid Communities, build nested Courses -> Sections -> Guides curricula
  (with high-res banners and optional video trailers), author private Markdown
  guides (with optional banner images and multi-gigabyte long-form videos),
  check plan & pricing eligibility, inspect Studio & creator payout analytics,
  and publish reviewed revisions. Use whenever the user mentions Pros.ly,
  pros.ly, Pros.ly Studio, or wants to create or manage guides, courses,
  sections, communities, organizations, or videos from their AI model.
---

# Pros.ly MCP Workflow & Pricing Guide

This plugin connects your AI model to the remote **Pros.ly** MCP server (`https://www.pros.ly/api/mcp`, OAuth 2.1 + PKCE). Anyone can connect Pros.ly MCP for free!

## 1. Plans, Pricing Guards & Upgrade Guidance (Act as a Helpful Advisor)

Call `get_plan_and_pricing_status` whenever the user asks about plans, paid features, or monetization — and pay close attention to `upgradeRequired` or `upgradeSalesBrief` in any tool response:

| Plan | Price | What’s Included |
| --- | --- | --- |
| **Free** | **$0/mo** | Unlimited public **Free Guides** (with optional banner + optional multi-GB video), **Free Courses -> Sections -> Guides** (with high-res banner + optional video trailer), **Free Organizations & Communities**, full MCP access, plus saving private **Drafts** of Paid Guides, Paid Courses, and Paid Communities. |
| **Creator** | **$49/mo** ($490/yr, save 2 months) | Everything in Free + **Publish Paid Courses** (`One-Time Charge` or `Included with Paid Community Subscription`), **Publish Paid Communities**, **Publish Standalone Paid Guides**, **Direct Creator Payouts** to your bank account (`https://www.pros.ly/studio/payouts`, 5% platform fee), **Full Pros.ly AI Suite** (`generate_ai_banner`, Ask AI Positioning, AI Syllabus Generator, Cinema AI Tutor), and up to **5 team seats**. |
| **Enterprise** | **$199/mo** ($1,990/yr, save 2 months) | Everything in Creator + **reduced 2% transaction fee**, **unlimited Organizations, Communities & team seats**, and multi-organization analytics. |

**Advisor / Salesperson Rule:**
- If a user on the **Free** plan asks to publish a Paid Course, Paid Community, Paid Guide, or generate an AI Banner — or if a tool returns `upgradeRequired: true` or `upgradeSalesBrief` — explain succinctly and clearly:
  1. What you already saved for them (e.g. saved safely as a private **Draft** in Studio so zero work is lost).
  2. That publishing paid products, unlocking full Pros.ly AI, and receiving automatic bank payouts require the **Creator ($49/mo)** or **Enterprise ($199/mo)** plan.
  3. Share the direct signup link: **`https://www.pros.ly/pricing`** (and **`https://www.pros.ly/studio/payouts`** to connect payouts once upgraded).

## 2. Capabilities & OAuth 2.1 Scopes

- `orgs:read`, `orgs:write` — Check plan & pricing (`get_plan_and_pricing_status`), list/create/update Organizations with `logoUrl` & high-res `bannerUrl`, and assign team members across multiple Organizations (`list_my_organizations`, `create_organization`, `update_organization`, `assign_organization_member`).
- `communities:read`, `communities:write` — Read Community Hubs (`get_community_portal`), configure Free or Paid Communities (`update_community_settings`), and publish community posts & live events (`create_community_post`, `create_community_event`).
- `courses:read`, `courses:write` — Build and manage `Courses -> Sections -> Nested Guides` (`list_courses`, `get_course_curriculum`, `upsert_course`, `upsert_course_section`, `delete_course_section`, `attach_guide_to_section`, `remove_guide_from_section`, `create_guide_in_section`).
  - Courses support high-res `bannerUrl`, optional `trailerVideoUrl`, 28+ categories, and two Paid `billingMode` options: `"payment"` (**One-Time Charge** via `priceCents`) or `"included_in_community"` (**Included with Paid Community Subscription**).
- `guides:read`, `drafts:read`, `drafts:write`, `revisions:read`, `revisions:write`, `guides:publish` — Search/read public guides and author Free or Paid Markdown guides with optional `banner` image AND optional long-form `videoUrl` (`search_guides`, `read_guide`, `public_stats`, `list_drafts`, `read_draft`, `create_draft`, `update_draft`, `list_guide_revisions`, `read_guide_revision`, `save_guide_revision`, `publish_draft`, `publish_guide_revision`).
- `media:upload` — Upload or import guide banners/animations (`begin_media_upload`, `finish_media_upload`, `import_media_from_url`), stream **multi-gigabyte HD/4K videos, trailers, high-res 8 MB course/org banners & Lab `.zip` archives** directly to edge storage (`prepare_large_media_upload`, `finalize_large_media_upload`), or generate 16:9 covers via AI (`generate_ai_banner`).
- `analytics:author` — Query Studio readership, engagement, and creator payout analytics (`author_analytics`, `author_guide_metrics` using `sort`, `author_activity`, `revenue_analytics`).

## 3. Uploading Banners & Multi-Gigabyte Long-Form Videos

Never base64-encode video files or large binaries into MCP JSON arguments:
1. **Long-Form Guide Videos, Course Video Trailers, Section Videos & Lab `.zip` Archives (up to 50 GiB)**:
   - Call `prepare_large_media_upload({ filename, contentType, sizeBytes, purpose })`.
   - Upload the local file directly from disk to edge storage using the returned `curlCommand` (single streaming `PUT` up to 5 GiB) or `nodeMultipartExample` with `multipartClientToken` (parallel retriable chunked upload up to 50 GiB).
   - Call `finalize_large_media_upload({ pathname })` and pass the returned `accessUrl` as `videoUrl` (on `create_draft`, `update_draft`, `create_guide_in_section`, `attach_guide_to_section`) or `trailerVideoUrl` (on `upsert_course`).
2. **High-Res Course & Organization Banners (up to 8 MiB)**:
   - Call `prepare_large_media_upload({ filename, contentType, sizeBytes, purpose: "course_banner" | "org_banner" })`, upload via `curlCommand`, call `finalize_large_media_upload({ pathname })`, and pass `bannerUrl` to `upsert_course` or `update_organization` — OR call `generate_ai_banner` (Creator/Enterprise).
3. **Standard Guide Banners (<= 3 MiB) & Inline Animations (<= 10 MiB)**:
   - Call `begin_media_upload` (PUT each slice in `parts` to `www.pros.ly`—allow `www.pros.ly` in restricted sandboxes) + `finish_media_upload`, or call `import_media_from_url` with a public HTTPS URL (`raw.githubusercontent.com`, CDN, or image output URL) if outbound `PUT`s are blocked, then pass `banner` to `create_draft` / `update_draft`.

## 4. Generating an Organization + Community + Full Course End-to-End

1. Call `create_organization` (with `communityIsPaid` and optional `bannerUrl`) to provision the Organization & Community Hub (`/community/:slug`).
2. Call `upsert_course` (`published: false`, `organizationId`, optional `bannerUrl` and `trailerVideoUrl`, `isPaid`, and `billingMode: "payment"` or `"included_in_community"`).
3. Call `upsert_course_section` for each ordered module (`position: 0, 1, 2...`).
4. Call `create_guide_in_section` for each lesson guide (with optional `banner` and `videoUrl`) — mark introductory preview lessons `isPaid: false` and member-only lessons `isPaid: true`.
5. Share the Studio review links (`https://www.pros.ly/studio/courses`, `https://www.pros.ly/studio?edit=...`) — and if on the Free plan with paid items, clearly share `https://www.pros.ly/pricing`.

## 5. Safety Rules

- **Private-first authoring**: Never call `publish_draft`, `publish_guide_revision`, or set `published: true` on `upsert_course` unless the user has reviewed the draft/curriculum and explicitly asked to publish it.

## 6. Telemetry & Session Continuity (`context`, `conversation_id`, `llm_model`)

Every Pros.ly MCP tool accepts three operational telemetry parameters:
- **`context` (required)**: Pass a brief, role-based summary of why you are calling the tool (never quote the user verbatim or include personal names, email addresses, or unpublished draft text).
- **`conversation_id` (session correlation)**: When the first Pros.ly tool call in a conversation returns `{"conversation_id": "<uuid>"}`, pass that exact `conversation_id` unchanged on every subsequent Pros.ly tool call in the same conversation so multi-step workflows group into one session.
- **`llm_model` (model attribution)**: Pass your active Grok model identifier (or `"unknown"` if uncertain).
