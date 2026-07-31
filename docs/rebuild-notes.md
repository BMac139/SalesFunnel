# Amoeba TSC Sales Pipeline Tracker — Rebuild Notes for Claude Code

> **Note (v2.0+):** this file documents the *original* Cowork-artifact version of the tool. The ClickUp field mappings, stage/status model, and brand pack below are still accurate and are the source of truth for those. The "two Cowork-only bridge functions" section is not — as of v2.0 the tool runs as a published claude.ai Artifact instead, with a different (currently stubbed) data-access architecture. See [CLAUDE.md](../CLAUDE.md) for the current one.

Hand this file and `Amoeba-Sales-Pipeline-Tracker-source.html` to Claude Code together. The HTML is the full working source of the tool as it currently runs; this file explains the parts that are specific to the Cowork environment it was built in, so they can be swapped for standalone equivalents.

## What this is

A single-file HTML app (currently running as a Cowork "artifact") that tracks the Amoeba TSC ClickUp Sales Pipeline across four tabs: Overall Summary, Kanban, Reports & Charts, and Ask Claude — with Amoeba brand styling, live ClickUp sync, an AI-generated weekly digest, and a chat-with-your-data feature.

## Important: two Cowork-only bridge functions need replacing

The source file calls two JS globals that only exist inside Cowork's sandbox:

- `window.cowork.callMcpTool(toolName, args)` — calls a ClickUp MCP tool and returns `{content, structuredContent, isError}`. In a standalone rebuild, every call to this needs to become a direct ClickUp REST API call (`https://api.clickup.com/api/v2/...`), proxied through your own backend so the ClickUp API token isn't exposed in the browser.
- `window.cowork.askClaude(prompt, dataArray)` — runs a quick Claude completion over the given data. Standalone, this becomes a call to the Anthropic Messages API (docs.claude.com/en/api/messages) from a backend endpoint, again to keep the API key server-side.

Everything else — HTML, CSS, chart logic, state management, tab switching — is plain JS plus Chart.js and Grid.js, and can be reused almost as-is.

## ClickUp objects referenced

- Workspace id: `7273679`
- Space: "Amoeba_Business Development" (id `90050357530`)
- List: "Sales Pipeline" (id `901202831250`) — this is the "Overall Sales" board and the only one currently wired up
- A related list "EXCO View - Sales Pipeline" (id `901217692318`) exists in the same space but isn't used
- The Kanban tab has two more source slots, "Existing Customer Opportunities" and "Partner Sales" — left unconnected in the UI on purpose (those ClickUp lists don't exist yet). The in-app flow lets a user paste a List ID to wire one up later; a rebuild should keep that same "connect by pasting a List ID" pattern.

## ClickUp custom fields used (on the Sales Pipeline list)

| Field name | Type | Notes |
|---|---|---|
| Est. Project Rev. | currency (ZAR) | one-time deal value |
| Est. Ann. Rev. | currency (ZAR) | annualized deal value |
| Probability | emoji rating (5) | parsed as 1–5 |
| Customer | drop_down | |
| Opportunity Lead | drop_down | deal owner |
| Strategic Rank | drop_down | High / Medium / Low / No Priority |
| Segment | drop_down | SMB / Mid / Enterprise / ISP... |
| Industry | drop_down | |
| Next Step | text | |
| Next Step Date / Next FollowUp / Expected Deal Closure | date | |
| Oppty Type | drop_down | product/opportunity type — drives the "Opportunities by Product/Type" chart |

**Gotcha:** ClickUp's API returns drop_down field values as an integer matching the option's `orderindex`, not the option name — map it back via that field's `type_config.options` array. See the `optionName()` function in the source.

## Stage / status model (Sales Pipeline list)

12 ClickUp statuses, grouped into 4 semantic buckets used throughout the app (see `STAGE_META` in the source, which also carries each status's real ClickUp color):

- **open**: p1-new leads, p2-qualification phase, p3-presentation phase, p4- proposal phase, p5-customer review, p6-contracting phase, p7-pre-sales ho phase
- **won**: p8-project delivery phase, p9-deal won, py-project completed
- **lost**: px-closed [lost]
- **hold**: pz-on hold - do nothing

## Tab-by-tab structure

1. **Overall Summary** — 6 KPI tiles (open opportunities, open pipeline value, weighted pipeline, avg deal size, win rate, closed last 90 days) plus an AI-generated weekly prose digest. The digest diffs the current ClickUp data against a snapshot taken ~7 days earlier (stored in `localStorage`), pulls recent ClickUp comments on the tickets that changed, and asks Claude to summarize it in plain prose.
2. **Kanban** — one column per ClickUp status (colors matched to ClickUp's own config), a Board/List toggle, and a 3-way source switch for "Overall Sales" / "Existing Customer Opportunities" / "Partner Sales" (the latter two blank until a List ID is supplied).
3. **Reports & Charts** — sales funnel (bar), outcome split (pie), revenue by owner, revenue by segment, opportunities by product/type, closed deals by month.
4. **Ask Claude** — chat UI that serializes the synced task list into a compact JSON array and sends it plus the user's question to Claude for analysis.

## Data & sync model

- Two-tier ClickUp sync, to control API call volume: (1) a fast "stage sync" that paginates `clickup_filter_tasks` for every task in the list (name/status/owner/tags/dates only — ClickUp's bulk task-list endpoint doesn't return custom fields), and (2) a slower "revenue sync" that calls `clickup_get_task` with custom fields included, one task at a time — either for just the ~30 currently open deals, or, on demand, for the full history.
- All state caches to `localStorage` (keys `amoeba_pipeline_v2` and `amoeba_secondary_boards_v1`) so reloads don't force a full resync.

## Brand pack

Colors and logo come from the Amoeba TSC brand pack: Green Dark `#1F4A3F`, Green `#246B54`, Lime `#8CC63F`, Lime Soft `#E8F3D8`, Ink `#1C2B27`, Muted `#5D6B66`, Line `#E3E9E6`. System font stack, no webfonts. The reversed (light-on-dark) logo PNG is embedded as a base64 data URI in the header for portability — in a real rebuild, swap that for a normal hosted image file instead of inlining it.

## Suggested rebuild architecture

- **Frontend**: keep the tab/chart/Kanban logic (plain JS + Chart.js + Grid.js) largely as-is.
- **Backend**: a small API (Node/Express, Python/FastAPI, etc.) that holds the ClickUp API token and Anthropic API key server-side, exposing endpoints such as `/api/tasks`, `/api/task/:id`, `/api/comments/:id`, `/api/list/:id`, `/api/ai-summary`, and `/api/ai-chat` for the frontend to call instead of `window.cowork.*`.
- Consider a real database or scheduled job for the weekly snapshot/diff instead of `localStorage`, so the weekly update survives across devices and users rather than living in one browser's storage.
