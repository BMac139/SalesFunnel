# CLAUDE.md

Instructions for any Claude Code session (mine or a colleague's) editing this
repo. Read this in full before touching `amoeba-sales-pipeline-tracker.html`.

## Architecture: this is a published claude.ai Artifact, not a Cowork artifact

As of v2.0, this file is published via the Artifact publishing feature on
claude.ai and shared as a link, so it's "always current" for anyone who
reopens it after a redeploy. It is **not** opened inside a Cowork session
anymore. This changes what's available to it at runtime:

- There is no `window.cowork` bridge. Do not reintroduce calls to
  `window.cowork.callMcpTool` or `window.cowork.askClaude` — they don't exist
  in a published Artifact and will throw.
- A published Artifact has exactly two possible runtime capabilities:
  `downloads` (offer a generated file to the viewer) and `mcp` (call a
  connector from the *viewer's own* claude.ai connector settings, using their
  credentials). There is **no capability to call an LLM** from a published
  Artifact — none. Do not add a "generate summary" or "ask a question" style
  AI feature back in; it cannot work here, full stop.

## Hard constraint: this must stay one self-contained HTML file

- All CSS and JS stay inline in the one file. No separate `.css`/`.js` files,
  no bundler, no build step, no npm dependencies for the artifact itself.
- The **only** external resources allowed are these three, loaded from
  `cdn.jsdelivr.net` with their exact `integrity` and `crossorigin`
  attributes intact:
  - `chart.js@4.5.0`
  - `gridjs@5.0.2` (script + theme CSS)
  - `mermaid@11.15.0`
- No other external scripts, fonts, stylesheets, or network calls. Any image
  (e.g. the logo) must stay inlined as a `data:` URI.
- Do not introduce a bundler or package.json for the artifact itself.

Before committing any change, verify the CDN `<script>`/`<link>` tags still
match this list exactly — an accidentally-added dependency or a version bump
without updating the integrity hash will silently break the artifact for
every colleague who opens it.

## ClickUp data: currently stubbed, not wired up

`callTool(name, args)` in the `<script>` block is the single choke point
every ClickUp read goes through (`syncStages`, `fetchCustomFieldsFor`,
`syncSecondaryBoard`, etc. all call it). Right now it unconditionally throws
a friendly "not wired up yet" error, which the existing try/catch + `alert()`
handling in each caller surfaces cleanly — this is intentional, not a bug to
"fix" by guessing at a real implementation.

Live ClickUp sync requires all of the following before it can be wired up
for real:

1. A ClickUp connector connected under **claude.ai → Settings → Connectors**
   (a separate thing from Cowork's ClickUp connector — this Artifact can only
   ever use `window.claude.mcp`, which reads from the viewer's own claude.ai
   connectors, prefixed `mcp__claude_ai_*` when visible to a Claude Code
   session).
2. A real, observed request/response pair for each ClickUp tool this file
   needs (`clickup_filter_tasks`, `clickup_get_task`,
   `clickup_get_task_comments`, `clickup_get_list` are the current
   placeholders in the source — their actual claude.ai connector tool names
   and argument shapes have not been verified). Do not guess these — a wrong
   guess ships broken data-fetching to every viewer. Get a Claude Code
   session that can see the connector, make one real call per tool, and
   build `callTool()` against the observed response shape.
3. Once verified, `callTool()` should call
   `window.claude.mcp.callTool(<connector display name>, <tool name>, args)`
   (or `watchTool` for a live-updating view) and return `result.payload`,
   matching the shape the rest of the file already expects (see
   `parseCustomFields`, `optionName`, and the shapes assumed in `syncStages`
   / `fetchCustomFieldsFor`).
4. The published Artifact must then declare the `mcp` capability with the
   connector's display name and the exact tool names in its manifest at
   publish time.

Don't duplicate ClickUp list IDs, custom field mappings, the drop-down
`orderindex` gotcha, or the stage/status grouping here — they live in
[docs/rebuild-notes.md](docs/rebuild-notes.md) so there's exactly one place
they can drift out of sync.

## Dropped in v2.0: AI weekly digest and "Ask Claude" chat

The Cowork-only version had an AI-generated weekly digest and a chat tab
that answered questions about the pipeline, both via
`window.cowork.askClaude`. Both were removed when this became a published
Artifact, because there is no capability for a published Artifact to call an
LLM. Do not re-add either feature unless the underlying platform gains that
capability — check current capabilities before attempting it, don't assume
this note is still accurate indefinitely.

## Brand pack

Amoeba TSC brand colors and typography are documented in
[docs/rebuild-notes.md](docs/rebuild-notes.md) (and already implemented as
CSS custom properties at the top of the file — see `:root`). Any new UI
should reuse those variables rather than introducing new colors or fonts.

## Versioning — required on every change

1. Bump the version string in the tracker's footer (currently
   `v2.0 · 2026-07-30`, near the ClickUp link) to the next version and
   today's date.
2. Add a matching entry to [CHANGELOG.md](CHANGELOG.md).

A colleague should be able to tell, from the footer alone, whether the copy
they have open is current. Note that with a published Artifact, "current"
also depends on someone having redeployed it after merging — bumping the
footer in the repo alone doesn't update the live link (see README.md).

## No half-finished changes

After any edit, the file must still:

- Load without throwing an uncaught JS error.
- Render all three tabs (Overall Summary, Kanban, Reports & Charts) without
  a blank/broken state.
- Degrade gracefully when ClickUp isn't wired up (current state) — sync
  buttons should fail with a clear `alert()`, not a raw console exception.

Test by serving the file locally (e.g. `python3 -m http.server` from this
directory) and opening it in a browser — opening a `file://` URL directly can
serve a stale cached snapshot in some preview tools, so prefer a local server
when verifying a change actually took effect.
