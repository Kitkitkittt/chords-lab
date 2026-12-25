# Swarm-ready handoff

Repository: `Kitkitkittt/chords-lab`. Contract: `swarm-ready/v1`. Source inspection: 2026-12-26.
Default branch: `master`. Inspected base: [6a2fc31f8130](https://github.com/Kitkitkittt/chords-lab/commit/6a2fc31f81306fc45a03df5c36b0e615ba02dec0).

**Status: documented; runtime qualification is unverified.** This file defines an agent workflow. It does not install a shell command, enroll the repository in a scheduler, certify test success, or activate VMs. Follow the current user task and existing repository instructions; retain prior authorization within its actual scope.

## Invoke

Give the working agent this prompt:

```text
swarm ready: <one measurable repository objective>
Read SWARM_READY.md and the applicable AGENTS.md. Continue the current owned
work or ready issue, establish the baseline and acceptance check, then prepare
a bounded worker handoff. Use existing authorized tools and capacity. Report
what is documented, implemented, tested, and observed separately.
```

If a `swarm-ready` skill is installed, load it. Otherwise execute the documented workflow directly. Treat the phrase as an agent instruction unless the installed CLI explicitly advertises it. Inspect help/version before using optional command adapters.

## Repository starting point

Read: [AGENTS.md](AGENTS.md), [README.md](README.md), [CONTEXT.md](CONTEXT.md), [DESIGN.md](DESIGN.md), [package.json](package.json), [docs](docs), [tests](tests), [scripts](scripts), [.github](.github).

**Ownership and scope boundaries:** `Kitkitkittt/chords-lab` is a public repository owned by `Kitkitkittt` (`master` is the default branch). Active deployment/Netlify settings (`netlify.toml`, repository hooks) and Wayfinder roadmap issues (such as `#3` and `#8`) remain out of scope for docs-only readiness reviews.

Continue an existing approved issue or a clearly scoped user objective after inspecting the source map below. If none is selected, return the smallest useful improvement and its verifier as the handoff; do not begin a portfolio-wide rewrite.

Start with one writer. Add workers only for disjoint changes or independent experiments whose results can be checked separately. Keep shared interfaces and final integration with one owner.

The base above is an inspection snapshot, not a permanent working branch. Refresh the actual target branch, current issues, incumbent worker and applicable nested instructions before editing. Preserve unrelated changes and upstream/fork boundaries.

## Execution logic

1. **Recover context.** Read the current issue, work order and last evidence-backed handoff. Keep useful work and the active worker. Record source commit, unresolved criteria and the next action; avoid repeating completed investigation.
2. **Define success.** State one outcome, baseline, target, changed paths, verification command and expected result. Keep acceptance criteria and reference data fixed unless the user changes the requirement.
3. **Bound the attempt.** Reuse the existing owner/task/attempt identities, action scope, resource limits, time/cost budget and retry allowance. Do not demand a new user-written permission receipt for already authorized work. If a real capability or grant is missing, name the exact blocked action and continue independent work.
4. **Partition only useful work.** Use one writer per branch/worktree and non-overlapping change scope. Reuse the existing task ledger and dependency graph. Reserve verification capacity before adding workers; avoid recursive worker growth and duplicate coordinators.
5. **Implement and measure.** Make the smallest coherent change. Use differential checks when a trusted reference exists, and deterministic failure simulation when it materially improves reproduction. Record the seed/configuration and counterexamples. Do not weaken tests, rewrite baselines or hide pre-existing failures to claim success.
6. **Verify and integrate.** Verify the exact returned commit independently in a clean environment. Recheck the final integrated revision when changes interact. Follow existing review, merge and deployment rules; a green worker report alone cannot override them. Use the narrowest checks that resolve a concrete risk.
7. **Checkpoint and finish.** Save candidate SHA, evidence, measured outcome, remaining blockers and a precise next action before context/lease expiry. Reconcile lost or duplicate completions before retrying. Release only the run's owned resources after preserving evidence. Stop when the requested outcome is met or a concrete blocker prevents the next required action.

## Verification starting point

### Source-backed local setup

- **Node.js floor:** `^20.19.0 || >=22.12.0` (from `node_modules/vite` in `package-lock.json`; `node_modules/vitest` requires `^20.0.0 || ^22.0.0 || >=24.0.0`).
- **CI baseline (`.github/workflows/ci.yml`):** `ubuntu-24.04`, `node-version: 22`, reproducible install via `npm ci` against `package-lock.json`.
- **Docs-only CI exclusion:** `.github/workflows/ci.yml` configures `paths-ignore` for `**/*.md` and `docs/**`, so documentation-only changes are verified with the Git-only docs review below rather than full browser CI.

### Git-only docs review

Run this offline check from the repository root (requires only `git` and Python 3 stdlib; no `npm install`, build, or network access):

```sh
(
  set -eu
  git diff --check
  grep -Fq 'SWARM_READY.md' AGENTS.md
  grep -Fq 'SWARM_READY.md#git-only-docs-review' AGENTS.md
  grep -Fq 'SWARM_READY.md#verification-starting-point' README.md
  grep -Fq 'SWARM_READY.md#git-only-docs-review' README.md
  python3 -B - <<'PY'
import re
from pathlib import Path

def slugify(heading: str) -> str:
    text = heading.strip().lower()
    text = re.sub(r'[`*_~]', '', text)
    text = re.sub(r'[^\w\s-]', '', text)
    return re.sub(r'\s+', '-', text)

def headings_of(path: Path) -> set[str]:
    counts: dict[str, int] = {}
    anchors: set[str] = set()
    in_code = False
    for line in path.read_text(encoding='utf-8').splitlines():
        if line.strip().startswith('```'):
            in_code = not in_code
            continue
        if in_code:
            continue
        m = re.match(r'^#{1,6}\s+(.*)$', line)
        if m:
            base = slugify(m.group(1))
            idx = counts.get(base, 0)
            counts[base] = idx + 1
            anchors.add(base if idx == 0 else f'{base}-{idx}')
    return anchors

link_re = re.compile(r'\[[^\]]+\]\(([^)]+)\)')
for doc in ('AGENTS.md', 'README.md', 'SWARM_READY.md'):
    src = Path(doc)
    text = re.sub(r'```[\s\S]*?```', '', src.read_text(encoding='utf-8'))
    for target in link_re.findall(text):
        if target.startswith(('http://', 'https://', 'mailto:')):
            continue
        file_part, _, frag = target.partition('#')
        dest = (src.parent / file_part).resolve() if file_part else src.resolve()
        assert dest.exists(), f'Broken link in {doc}: {target}'
        if frag and dest.is_file() and dest.suffix == '.md':
            assert frag in headings_of(dest), f'Broken anchor in {doc}: {target}'
print('git-only-docs-review: OK')
PY
)
```

For a docs-only commit or branch, also verify that changed paths stay within `*.md` / `docs/**` (e.g., `git diff --name-only <base>..HEAD`).

### Runtime verification commands

| Declared command | Source and limit |
| --- | --- |
| `npm run build` | package.json scripts (`tsc -b && vite build`); inspect hooks and select a bounded, non-watch invocation |
| `npm run test` | package.json scripts (`vitest run`); inspect hooks and select a bounded, non-watch invocation |
| `npm run lint` | package.json scripts (`eslint .`); inspect hooks and select a bounded, non-watch invocation |
| `npm run typecheck` | package.json scripts (`tsc -b`); inspect hooks and select a bounded, non-watch invocation |
| `npm run e2e` | package.json scripts (`playwright test`); requires Playwright Chromium browser installation |

Git-only docs checks do not replace runtime verification for code, dependency, or config changes. Build, syntax and lint success are not functional acceptance. Confirm the current setup, lockfile, hooks, required services and focused test scope before running.

## Required handoff result

Return a concise record with `repository`, `objective`, `issue_or_work_order`, `base_sha`, `candidate_sha`, `owner`, `task_id`, `attempt_id`, `worker/session`, `branch/worktree`, `changed_paths`, `environment`, `resource/budget limits`, `acceptance`, `commands_and_results`, `evidence_refs`, `known_failures`, `blocker_owner`, `next_action`, and `cleanup_status`. Use null/unknown when a field is unavailable; never manufacture evidence or authority.

Keep documentation readiness, command availability, source tests, live environment qualification and accepted outcome as separate states. Count verified outcomes, regressions, elapsed time, cost and human interventions. Commits, lines, tokens and worker count describe activity only.
