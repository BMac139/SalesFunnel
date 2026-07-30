# CLAUDE.md

Instructions for any Claude Code session (mine or a colleague's) editing this
repo. Read this in full before touching `amoeba-sales-pipeline-tracker.html`.

## Hard constraint: this must stay one self-contained HTML file

`amoeba-sales-pipeline-tracker.html` is rendered as a **Cowork artifact**, not
served by a web app. That means:

- All CSS and JS stay inline in the one file. No separate `.css`/`.js` files,
  no bundler, no build step, no npm dependencies for the artifact itself.
- The **only** external resources allowed are these three, loaded from
  `cdn.jsdelivr.net` with their exact `integrity` and `crossorigin`
  attributes intact:
  - `chart.js@4.5.0`
  - `gridjs@5.0.2` (script + theme CSS)
  - `mermaid@11.15.0`
- No other external scripts, fonts, stylesheets, images, or network calls.
  Any image (e.g. the logo) must stay inlined as a `data:` URI.
- Do not introduce a bundler or package.json for the artifact itself. If you
  add tooling later (e.g. a linter), keep it fully separate from what ships
  in the HTML file.

Before committing any change, verify the CDN `<script>`/`<link>` tags in the
file still match this list exactly — an accidentally-added CDN dependency or
a version bump without updating the integrity hash will silently break the
artifact for every colleague who opens it.

## Data access: only through the two Cowork bridges

- `window.cowork.callMcpTool(toolName, args)` — all ClickUp reads/writes go
  through this. It only exists when the file is opened inside a Cowork
  session with a ClickUp connector attached.
- `window.cowork.askClaude(prompt, dataArray)` — all AI-generated text (the
  weekly digest, the Ask Claude chat tab) goes through this.

Do not replace either bridge with a direct `fetch()` to the ClickUp REST API
or the Anthropic API — there is no backend to hold an API key, and the whole
point of this architecture is that each viewer's own Cowork session and
ClickUp connector supplies access, not a shared credential baked into the
file. Do not invent new bridge functions — if a capability doesn't exist on
`window.cowork`, it isn't available to this artifact.

## ClickUp data model

Don't duplicate ClickUp list IDs, custom field mappings, the drop-down
`orderindex` gotcha, or the stage/status grouping here — they live in
[docs/rebuild-notes.md](docs/rebuild-notes.md) so there's exactly one place
they can drift out of sync. Read that file before touching anything that
reads or interprets ClickUp fields (in particular the `optionName()` helper
and `STAGE_META` in the source).

## Brand pack

Amoeba TSC brand colors and typography are documented in
[docs/rebuild-notes.md](docs/rebuild-notes.md) (and already implemented as
CSS custom properties at the top of the file — see `:root`). Any new UI
should reuse those variables rather than introducing new colors or fonts.

## Versioning — required on every change

1. Bump the version string in the tracker's footer (currently
   `v1.0 · 2026-07-30`, near the ClickUp link) to the next version and
   today's date.
2. Add a matching entry to [CHANGELOG.md](CHANGELOG.md).

A colleague should be able to tell, from the footer alone, whether the copy
they have open is current.

## No half-finished changes

Colleagues open this file directly inside Cowork with no dev server, build
step, or browser console to debug from. After any edit, the file must still:

- Load without throwing a JS error.
- Render all four tabs (Overall Summary, Kanban, Reports & Charts, Ask
  Claude) without a blank/broken state.
- Complete a ClickUp sync successfully (assuming the session's connector has
  the normal permissions).

If a change can't be finished in one pass, don't commit it — an artifact
that's broken for everyone else on the team is worse than a feature that
ships a day later.
