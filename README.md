# Amoeba TSC Sales Pipeline Tracker

A single-file dashboard for Amoeba TSC's Business Development team, tracking the
ClickUp **Sales Pipeline** list (Overall Sales board) across four tabs: Overall
Summary, Kanban, Reports & Charts, and Ask Claude.

## What this is (and isn't)

This is **not** a hosted web app — there's no server, no database, and no login.
It's one self-contained HTML file (`amoeba-sales-pipeline-tracker.html`) designed
to run as an **artifact inside a Claude / Cowork session**. It talks to ClickUp
and to Claude entirely through Cowork's own bridge functions, using whatever
ClickUp connector is attached to the session that opens it.

This repo exists to make that file **version-controlled and shareable** across
the team, without turning it into a separately hosted product.

## How to open it

1. Pull the latest version of this repo (see below).
2. Open a Claude / Cowork session that has the **Amoeba ClickUp connector**
   attached — the tracker has no API key of its own, it relies entirely on
   whatever ClickUp access your session already has.
3. Upload or paste `amoeba-sales-pipeline-tracker.html` into that session and
   ask Claude to render it as an artifact (or open it directly if your Cowork
   setup supports opening local HTML files as artifacts).
4. The tracker will sync live from ClickUp using your session's connector —
   you'll only ever see ClickUp data your own ClickUp account already has
   permission to see.

Check the version string in the footer (e.g. `v1.0 · 2026-07-30`) against
[CHANGELOG.md](CHANGELOG.md) to confirm you're looking at the current build.

## Pulling the latest version

```bash
git pull
```

Do this before every session where you plan to use the tracker — someone else
on the team may have shipped a change since you last opened it.

## Contributing a change

1. Open this repo in Claude Code.
2. Describe the change you want. Claude Code should read [CLAUDE.md](CLAUDE.md)
   first — it holds the hard constraints that keep this file working as a
   Cowork artifact.
3. Review the diff, and confirm the file still opens cleanly as an artifact
   (no console errors, all four tabs load) before committing.
4. Commit with a clear message, bump the version string in the tracker's
   footer, and add an entry to `CHANGELOG.md`.
5. Push, then let the team know a new version is available so they can pull.

```bash
git add amoeba-sales-pipeline-tracker.html CHANGELOG.md
git commit -m "Describe the change"
git push
```

## Access & sharing

There is no in-app login or user management — access is controlled entirely
by **this repository's permissions**. Add or remove collaborators here to
control who can pull and contribute changes.

Because the tracker reads ClickUp through each viewer's own Cowork session,
everyone only ever sees the ClickUp data their own ClickUp account/connector
already has permission to see — sharing this repo does not grant anyone new
ClickUp access.

## Versioning

Every change should:

- Bump the version string in the tracker's footer (e.g. `v1.1 · 2026-08-03`).
- Add a corresponding entry to [CHANGELOG.md](CHANGELOG.md).

This is the only way a teammate can tell, at a glance, whether the copy they
have open is current.

## Background reference

[docs/rebuild-notes.md](docs/rebuild-notes.md) has the full functional spec:
ClickUp field mappings, the stage/status model, tab-by-tab structure, and the
Amoeba brand pack. Treat it as the source of truth for how the tool behaves.
