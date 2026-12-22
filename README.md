# Publishing to the xAI Grok Plugin Marketplace (`grok.com/marketplace/plugins`)

This directory contains the ready-to-publish **Pros.ly** plugin bundle for **xAI Grok** (`https://grok.com/marketplace/plugins`, **Grok Build**, and **Grok Bot**), along with the exact submission workflow for both Pros.ly and upcoming generative-media applications (`Hookflow`, `Pros.ly`, `Encapsa`, `OptixFlow`).

---

## 1. Grok Plugin Package Structure

Grok follows the open **Agent Plugins v1** layout paired with `.grok-plugin/plugin.json`:

- **`.grok-plugin/plugin.json`** — Closed-schema portable manifest (`name`, `version`, `description`, `author`, `homepage`, `repository`, `license`, `keywords`). *Note: Do not place top-level `mcpServers` or `skills` keys inside `plugin.json`; Grok auto-discovers `.mcp.json` and `skills/` from the plugin root.*
- **`.mcp.json`** — Declares the remote `streamable-http` MCP server (`https://www.pros.ly/api/mcp`) with zero hardcoded secrets.
- **`skills/prosly/SKILL.md`** — Domain workflow instructions and revision-gated publishing guardrails.
- **`LICENSE`** — MIT License (`WellSpun LLC`).

Downloadable archive: `/account/mcp/downloads/prosly-grok.zip` (built deterministically by `python3 scripts/package-mcp-clients.py`).

---

## 2. How OAuth Works in Grok

1. When a user installs the plugin via `/marketplace` or `/plugins` in Grok Build (or connects the remote server in Grok Web/Bot), Grok probes `POST https://www.pros.ly/api/mcp`.
2. Pros.ly returns `401 Unauthorized` with `WWW-Authenticate: Bearer resource_metadata="https://www.pros.ly/.well-known/oauth-protected-resource/api/mcp"`.
3. Grok reads Protected Resource Metadata + Authorization Server Metadata (`/.well-known/oauth-authorization-server`) and opens the browser OAuth 2.1 + PKCE consent flow.
   - If Grok Build uses a local loopback callback not yet in `dg_connections.clients` (and does not present an HTTPS CIMD URL), register a static public row in `dg_connections.clients` (`prosly-grok`) matching Grok's exact callback URI.
4. Tokens are negotiated at runtime and stored locally in the user's `~/.grok/` profile—never in `.mcp.json`.

---

## 3. Step-by-Step Submission Process (`grok.com/marketplace/plugins`)

1. **Publish a Public Plugin Repository on GitHub:**
   - Mirror the contents of `integrations/grok/` into the root of a public GitHub repository (e.g., `https://github.com/pros-ly/grok-plugin`) and record the **full 40-character commit SHA** (`git rev-parse HEAD`).
2. **Test Locally in Grok Before Submitting:**
   - Load the local directory or custom MCP server URL (`https://www.pros.ly/api/mcp`), complete OAuth sign-in (`Enable all`), and verify `search_guides`, `create_draft`, and `author_analytics`.
3. **Submit via Portal & Marketplace Catalog PR (`xai-org/plugin-marketplace`):**
   - Fork `https://github.com/xai-org/plugin-marketplace` (or use the submission link on `https://grok.com/marketplace/plugins`) and add your SHA-pinned entry to `.grok-plugin/marketplace.json`:

   ```json
   {
     "name": "prosly",
     "description": "Official Pros.ly plugin (Hosted MCP Server + Skills). Search published guides in clean GitHub Flavored Markdown, build multi-section courses and organization communities, author private drafts in Pros.ly Studio, import or upload media, query Studio and creator payout analytics, and publish reviewed revisions.",
     "category": "development",
     "source": {
       "source": "url",
       "url": "https://github.com/pros-ly/grok-plugin.git",
       "sha": "<FULL_40_CHARACTER_COMMIT_SHA>"
     },
     "homepage": "https://www.pros.ly/docs/connect",
     "keywords": ["prosly", "prosly studio", "prosly mcp", "pros.ly", "courses", "communities"],
     "domains": ["pros.ly", "www.pros.ly"]
   }
   ```

4. **Include Reviewer Verification Details in the PR / Submission Description:**
   - Square `512 × 512` PNG logo (`https://www.pros.ly/web-app-manifest-512x512.png`).
   - Pre-seeded non-MFA test account (`marketplace-reviewer@wellspun.com`) + 3 starter prompts covering read, private Studio draft, and Studio analytics.
   - Note that no `hooks/hooks.json` shell hooks or arbitrary local code execution are bundled—100% of tools execute over authenticated HTTPS MCP.

---

## 4. Publishing Media-Generating Plugins on Grok (`Hookflow`, `Pros.ly`, `OptixFlow`, `Encapsa`)

- **AI Media Generation Is Permitted:** Unlike Anthropic’s public `claude.ai/directory`, xAI Grok permits MCP plugins that generate AI images, video, and audio (making Grok an especially high-converting channel for **Hookflow** given xAI’s X/Twitter creator audience, as well as **Pros.ly** and **OptixFlow**).
- **Use Surface 1 (`/api/mcp` Full Generative Endpoint):** Point `.mcp.json` directly at your full generative `/api/mcp` endpoint and use async job tools (`start_media_render` + `get_media_render`) for any video or multi-banner renders exceeding 15 seconds. See [`../MEDIA-GENERATION-PLAYBOOK.md`](../MEDIA-GENERATION-PLAYBOOK.md).
