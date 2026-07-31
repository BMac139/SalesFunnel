# Amoeba TSC Sales Pipeline Tracker

A single-file dashboard for Amoeba TSC's Business Development team, tracking
the ClickUp **Sales Pipeline** list (Overall Sales board) across three tabs:
Overall Summary, Kanban, and Reports & Charts.

## What this is (and isn't)

This is **not** a hosted web app — there's no server, no database, and no
login. It's one self-contained HTML file
(`amoeba-sales-pipeline-tracker.html`) published as a **claude.ai Artifact**
and shared as a link.

Publishing to the same link again ("redeploying") updates it for everyone —
anyone who reopens the link sees the latest version automatically. Only the
account that published it can redeploy it, though, so this repo is still
where the actual editing and version history happens; the published link is
just the "current, always-up-to-date view" of whatever's been redeployed
from it most recently.

**ClickUp sync is not live yet.** As of v2.0 the ClickUp data layer is
stubbed out — see [CLAUDE.md](CLAUDE.md) for exactly what's needed to wire
it up for real (a claude.ai ClickUp connector plus verified tool call
shapes). The **AI weekly digest and "Ask Claude" chat tab have been removed
entirely** — a published Artifact has no way to call an LLM, so those
features can't exist in this architecture.

## Where to access the tool

- **The published link** — https://claude.ai/code/artifact/40fa8167-cee9-4061-9098-66d0a13a8a21 —
  open this to use the tool. This is always the most recent redeploy. It's
  private by default; share it with teammates from the page's share menu.
- **This repo** — where changes are made, reviewed, and version-controlled
  before being redeployed to the link above.

## Pulling the latest version (for editing)

```bash
git pull
```

Do this before asking Claude Code to make a change, so you're editing on top
of the latest committed version.

## Contributing a change

1. Open this repo in Claude Code.
2. Describe the change you want. Claude Code should read
   [CLAUDE.md](CLAUDE.md) first — it holds the hard constraints that keep
   this file working as a published Artifact (single-file, no LLM calls, the
   ClickUp data-layer contract).
3. Test locally before committing — serve the file
   (`python3 -m http.server` from this directory) and open it in a browser.
   Opening the raw file directly can show a stale cached copy in some
   preview tools, so a local server is the reliable way to confirm a change
   actually took effect. Confirm no console errors and all three tabs load.
4. Commit with a clear message, bump the version string in the tracker's
   footer, and add an entry to `CHANGELOG.md`.
5. Push.
6. **Redeploy the published Artifact** from the updated file so the shared
   link actually reflects the change — pushing to GitHub alone does not
   update it. Then let the team know a new version is live.

```bash
git add amoeba-sales-pipeline-tracker.html CHANGELOG.md
git commit -m "Describe the change"
git push
```

## Access & sharing

Two separate things control who can do what:

- **Using the tool**: controlled by who has the published Artifact link and
  whether it's shared with them (Artifacts start private).
- **Editing the tool**: controlled by this repository's collaborator list.
  Add or remove collaborators here to control who can pull and contribute
  changes.

There is no in-app login. Once ClickUp sync is wired up (see CLAUDE.md), each
viewer will connect their own ClickUp connector in their claude.ai settings,
so they'll only ever see ClickUp data their own account already has
permission to see — sharing the link will not grant anyone new ClickUp
access.

## Versioning

Every change should:

- Bump the version string in the tracker's footer (e.g. `v2.1 · 2026-08-03`).
- Add a corresponding entry to [CHANGELOG.md](CHANGELOG.md).

Since the published link only updates on redeploy, the footer version is
also how you confirm a redeploy actually happened — if the live link still
shows the old version string, it hasn't been redeployed yet.

## Background reference

[docs/rebuild-notes.md](docs/rebuild-notes.md) has the full functional spec:
ClickUp field mappings, the stage/status model, tab-by-tab structure, and the
Amoeba brand pack. Treat it as the source of truth for how the tool behaves.
Note it was written for the original Cowork-artifact version — the ClickUp
field mappings and stage model are still accurate, but the "two bridge
functions" section describes the architecture this repo has since moved away
from (see CLAUDE.md for the current one).
