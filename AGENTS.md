# ChordsLab — Agent Instructions

## Offline readiness and handoff

Start repository handoffs and offline readiness reviews from [SWARM_READY.md](SWARM_READY.md), which documents:

- Repository ownership, boundaries, and starting points.
- [Source-backed local setup](SWARM_READY.md#source-backed-local-setup) (Node floor, lockfile install, and CI baseline).
- The [Git-only docs review](SWARM_READY.md#git-only-docs-review) for documentation-only changes (`**/*.md`, `docs/**`), which are skipped by `.github/workflows/ci.yml` via `paths-ignore`.

Documentation-only checks do not replace runtime verification; code, dependency, or config changes require the full test suite in [README.md](README.md#testing).

## Agent skills

### Issue tracker

Issues live in GitHub Issues on `Kitkitkittt/chords-lab`, managed via the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

Default vocabulary — label strings equal their canonical role names. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context — one `CONTEXT.md` plus `docs/adr/` at the repo root. See `docs/agents/domain.md`.
