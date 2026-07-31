# Changelog

All notable changes to the Amoeba Sales Pipeline Tracker are documented here.
Bump the version string in the tracker's footer alongside every entry.

## v2.0 · 2026-07-30

Architecture change: moved from a Cowork-only artifact to a published
claude.ai Artifact, so the tool can be shared as a link that stays current
on redeploy. This required real functionality changes, not just repackaging:

- **Removed** the AI-generated Weekly Pipeline Update digest and the entire
  "Ask Claude" chat tab. A published Artifact has no capability to call an
  LLM, so neither feature can work in this architecture.
- **ClickUp sync is currently stubbed**, not live. `window.cowork` doesn't
  exist in a published Artifact; live sync needs a claude.ai ClickUp
  connector plus verified tool call shapes before it can be wired up (see
  CLAUDE.md). Sync buttons now fail with a clear "not wired up yet" message
  instead of a raw error.
- Removed the automatic sync-on-load — the tracker now opens cleanly and
  waits for a manual sync click rather than immediately failing on open.
- Everything else (Kanban, charts, filters, custom-field parsing, brand
  styling) is unchanged.
- Bumped version string to `v2.0 · 2026-07-30`.

## v1.0 · 2026-07-30

- Initial version, set up for shared team maintenance: moved into a
  version-controlled repo with `README.md`, `CLAUDE.md`, and
  `docs/rebuild-notes.md`. No functional changes to the tracker itself —
  same four tabs (Overall Summary, Kanban, Reports & Charts, Ask Claude),
  same ClickUp sync and AI digest/chat behavior via the Cowork bridges.
- Added a version string (`v1.0 · 2026-07-30`) to the footer.
