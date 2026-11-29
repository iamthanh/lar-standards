# lar-standards

Canonical code standards for the eight LAR repos: `lunar-alpha-research`,
`lar-conditions`, `lar-probability-scoring`, `lar-probability-engine`,
`lar-ingestion`, `lar-utils`, `lar-strategy-evaluation` and `lar-ui`.

One source of truth for lint config, CI, and the instructions agents read
before they write code. Consuming repos vendor a copy and CI fails if the copy
drifts.

## What it is for

Every LAR repo formats, lints and gates its code the same way, and every repo's
`AGENTS.md` opens with the same instructions for an agent writing code in it.
This repo holds the one copy of each: the lint and editor config, the reusable
CI workflows that gate on it, and the shared instruction block. A consuming
repo vendors them at a pinned tag, and its CI fails if the vendored copy
differs from that tag.

## The model

Three layers, in descending order of how much they actually hold:

1. **Enforced floor** — `ruff format`, `ruff check`, `pytest`, `cargo
   fmt/clippy`. Identical config everywhere, gated in CI, zero human attention.
2. **Agent instructions** — [`agent/AGENTS.shared.md`](agent/AGENTS.shared.md),
   vendored into every repo's `AGENTS.md`. This covers what a linter cannot:
   which repo owns what, seam rules, contract rules, and the specific mistakes
   that have already happened here.
3. **Human review** — [`standards/review-checklist.md`](standards/review-checklist.md),
   six items, none of them style.

A style guide only humans read will not survive AI-written code, because code
arrives faster than review does. Layers 1 and 2 are the ones that scale; layer 3
is the small residue that genuinely needs judgment.

## Layout

```
config/          canonical ruff.toml, mypy.ini, .editorconfig  (vendored downstream)
agent/           AGENTS.shared.md — the block every repo's AGENTS.md contains
standards/       the written standards: python, rust, review checklist
adoption/        per-repo kits: the CI file and AGENTS.md tail a repo starts from
.github/workflows/
  python-ci.yml  reusable (workflow_call) — called by the Python repos
  rust-ci.yml    reusable (workflow_call) — called by lar-probability-engine
  node-ci.yml    reusable (workflow_call) — for lar-ui, which still inlines its own jobs
scripts/
  sync-standards.sh   pull canonical config into a consuming repo
  check-drift.sh      the same comparison CI runs, locally
```

## Adopting this in a repo

`<tag>` below is the current tag (see "Changing a standard" for how to find it).

```bash
# from the consuming repo's root
curl -fsSL https://raw.githubusercontent.com/iamthanh/lar-standards/<tag>/scripts/sync-standards.sh \
  | bash -s -- --ref <tag> --target .
```

Then replace the repo's CI with a call to the reusable workflow:

```yaml
name: CI
on:
  push: { branches: [main] }
  pull_request:
  workflow_dispatch:

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  ci:
    uses: iamthanh/lar-standards/.github/workflows/python-ci.yml@<tag>
    with:
      python-versions: '["3.12", "3.13"]'
      install: 'pip install -e ".[dev]"'
      # Match this to the tag pinned above. Passing it explicitly keeps the
      # workflow you run and the standards you are compared against in step.
      standards-ref: '<tag>'
    secrets:
      ci-token: ${{ secrets.LAR_CI_TOKEN }}
```

Finally, delete whatever the repo was using before — `black`, `isort`,
`pylint`, and any duplicate `mypy.ini` / `setup.cfg` / `[tool.*]` sections.
Two configs for one tool is the failure mode this repo exists to end.

## Changing a standard

1. Edit here. Never edit a vendored copy — the drift job will fail it.
2. Cut the next tag: one more than the highest `vN`. Consuming repos pin to the
   tag.
3. Run `scripts/sync-standards.sh --ref <tag>` in each consumer and commit.

**Tags are never moved.** Every change, however small, is a new `vN`, so a pin
always means the same files. Each consumer moves its pin to the new tag in its
own commit, on its own schedule.

**The current tag is the highest `vN` tag**:

```bash
git ls-remote --tags git@github.com:iamthanh/lar-standards.git 'v*'
```

A consumer's own pin is the `standards-ref` in its CI workflow.

## Why AGENTS.md

`AGENTS.md` is the cross-tool standard, read natively by Claude Code, Codex,
Cursor, Copilot, Gemini CLI and 30+ other tools. `CLAUDE.md` is kept as a
**symlink** to it, because sources disagree on which file wins when both are
present — pointing them at the same bytes makes the question moot. The drift job
fails if `CLAUDE.md` is ever a real file rather than a symlink, since a copy
passes a content check on the day it is made and diverges quietly afterwards.

Symlinks require `core.symlinks` on Windows. If that becomes a problem, the
fallback is a `CLAUDE.md` containing the single line `@AGENTS.md`, which Claude
Code expands as an import.

## Enforcement posture

Format and lint **block the merge**, scoped to files the PR changed. Types are
**advisory**. The reasoning, the measured backlog, and the ratchet plan for
tightening both are in [`standards/python.md`](standards/python.md).
