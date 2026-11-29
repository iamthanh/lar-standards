# Adoption kits

Per-repo starting material for bringing a repo onto these standards. Each
directory holds the CI file that replaces the repo's own workflow and, where the
repo has one, the repo-specific tail for its `AGENTS.md`:

| Kit | Holds | Reusable workflow |
|---|---|---|
| `lar-conditions/` | `AGENTS.tail.md`, `ci.yml` | `python-ci.yml` |
| `lar-ingestion/` | `AGENTS.tail.md`, `ci.yml` | `python-ci.yml` |
| `lar-probability-engine/` | `AGENTS.tail.md`, `ci.yml` | `rust-ci.yml` |
| `lar-ui/` | `ci.yml` | `node-ci.yml` |
| `lar-utils/` | `ci.yml` | `python-ci.yml` |

## Which tag

`<tag>` below, and in every kit's `ci.yml`, is the current tag: the highest
`vN` tag (see "Changing a standard" in the [top-level README](../README.md)).
Replace it before committing.

`main` may sit a commit or two ahead of the current tag with
documentation-only changes. That is harmless: no file the drift job compares
(`ruff.toml`, `mypy.ini`, `.editorconfig`, the shared block) ever references a
tag, so docs drifting ahead cannot fail a consuming repo's build.

Consuming repos pin to a tag rather than `main` for the same reason the LAR
repos pin each other by tag or SHA: a moving reference turns an unrelated
upstream edit into a surprise CI change.

## Steps, per repo

```bash
cd /path/to/<repo>

# 1. Vendor the config, seed AGENTS.md, link CLAUDE.md -> AGENTS.md.
curl -fsSL https://raw.githubusercontent.com/iamthanh/lar-standards/<tag>/scripts/sync-standards.sh \
  | bash -s -- --ref <tag> --target .

# 2. Append the repo-specific tail, if the kit has one.
curl -fsSL https://raw.githubusercontent.com/iamthanh/lar-standards/<tag>/adoption/<repo>/AGENTS.tail.md \
  >> AGENTS.md

# 3. Replace CI, then replace <tag> in it.
curl -fsSL https://raw.githubusercontent.com/iamthanh/lar-standards/<tag>/adoption/<repo>/ci.yml \
  > .github/workflows/ci.yml

# 4. Confirm nothing drifted.
curl -fsSL https://raw.githubusercontent.com/iamthanh/lar-standards/<tag>/scripts/check-drift.sh \
  | bash -s -- --ref <tag> --target .
```

Both scripts require `--ref`; there is no default tag.

`sync-standards.sh` seeds `AGENTS.md` with a "Repo-specific guidance" stub when
the file does not exist. Step 2 appends the real tail; delete the stub heading
so the file has only one. It also creates `CLAUDE.md` as a **symlink** to
`AGENTS.md` — never a copy, which the drift job enforces.

## This repo is public, deliberately

It holds lint config, markdown standards, CI definitions and adoption notes —
no secrets, no strategy, no market data. Being public removes two failure modes:

- **Reusable workflows resolve.** A private repo does not share its workflows
  with other repositories by default, and when it does not, the caller's run
  fails instantly with zero jobs — no failing step, empty log. It reads as a
  broken caller rather than a missing permission.
- **The drift job needs no credentials**, so adopting a repo does not depend on
  a PAT's scope being widened in a second place.

Keep it public. If something genuinely secret ever needs to live here, it
belongs in the consuming repo's private tail instead.

## Prerequisite: LAR_CI_TOKEN

Needed only for the **test** job, which installs the private `lar-*` packages
pinned over `git+ssh`. A repo that depends on a private `lar-*` package needs
the secret before its first test run.

The drift job does **not** need it — `lar-standards` is public. The token is
used there only when present, for the higher rate limit on busy runners.

## Per-kit notes

**`lar-conditions`** — builds the TA-Lib C library (`needs-talib: true`),
which apt cannot provide, and runs a 3.12/3.13 matrix because the library is
consumed by a 3.13 application. The vendored `ruff.toml` is its only ruff
config; `pyproject.toml` carries no `[tool.ruff]` sections.

**`lar-probability-engine`** — calls `rust-ci.yml`: `cargo fmt`, `clippy` and
`cargo test` block whole-repo, plus the drift check.

**`lar-ingestion`** — its tail asks for whole-repo style enforcement rather
than the changed-files scoping `python-ci.yml` applies, and a `src/` layout.

**`lar-ui`** — calls `node-ci.yml` with `lint-scope: 'changed'` while the repo
has ESLint errors outstanding. Switch to `'all'` when they reach zero.

**`lar-utils`** — calls `python-ci.yml`. The vendored `ruff.toml` lists
`lar_utils` as isort first-party, so the shared config fits it unchanged.

## What the drift check catches

`check-drift.sh` fails on a changed `line-length` in `ruff.toml`, an edited
line inside the shared block, a deleted `mypy.ini` and a `CLAUDE.md` that is a
real file, and passes on an untouched copy.
