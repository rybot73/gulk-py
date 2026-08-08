# GitHub Actions CI for checks and tests

## Context

Issue [#13](https://github.com/ryb73/gulk-py/issues/13) asks for a GitHub Actions workflow that
runs "checks and tests", pointing at the Makefile(s) in the repo as the source of truth for what
that means. This is a planning-only pass: it does **not** add `.github/workflows/ci.yml`, it only
documents what that workflow should do and why, so the actual YAML can be added as a focused
follow-up.

### What "checks and tests" actually means today (as found in the repo)

- The repo root has **no** `Makefile`. It's a `uv` workspace (`pyproject.toml`):
  ```toml
  [tool.uv.workspace]
  members = ["packages/*"]
  ```
- `packages/` currently has exactly **one** workspace member: `packages/gulk-lib`. (Checked live
  via the GitHub API — no other packages exist yet, so `gulk-server` and any Godot project from
  issues #8–#11 are not part of this repo yet.)
- `packages/gulk-lib/Makefile` defines:
  ```makefile
  test:
      uv run pytest

  update-snapshots:
      uv run pytest --inline-snapshot=create,trim

  check:
      uv run pyrefly check
      uv run ruff check
      uv run pyright

  watch:
      watchexec -e py -- make check "&&" make update-snapshots

  .PHONY: test check watch update-snapshots
  ```
  `CLAUDE.md` in the same package confirms `make test` and `make check` are the two commands a
  contributor is expected to run before considering work done. `update-snapshots` and `watch` are
  local developer-convenience targets (regenerating `inline-snapshot` fixtures, running under
  `watchexec`), not part of "checks and tests" — CI should not run them.
- `packages/gulk-lib/pyproject.toml`:
  - `requires-python = ">=3.12"`.
  - Dev dependency group: `inline-snapshot`, `pyrefly`, `pyright`, `pytest`, `ruff`.
  - `[tool.pyrefly]` uses `preset = "strict"`; `pyrightconfig.json` sets
    `"typeCheckingMode": "strict"`. Both static-type tools are configured strict, so CI failures
    from either are meaningful, not noise to be suppressed.
- Root `.python-version` pins **`3.12`** — CI should use this exact version rather than a
  hardcoded literal, so the file stays the single source of truth for the interpreter version.
- Root `uv.lock` exists and is committed — CI should install from it with a locked/frozen sync
  (`uv sync --locked` or `uv sync --frozen`) so a workflow run fails loudly if the lockfile is out
  of date, instead of silently re-resolving and masking a dependency drift.

So concretely, "run the project's checks and tests" today means exactly one thing:

> For `packages/gulk-lib` (the only workspace member with a `Makefile`), run `make check` then
> `make test`.

If/when `gulk-server` (issue set #2–#7ish) or other packages are added, the same pattern should
apply to each new package that defines a `Makefile` with `check`/`test` targets. Godot-related
work from issues #8–#11 doesn't exist in the repo yet (no `godot/` directory), so it's explicitly
out of scope for this plan — see "Risks / open questions" below.

## Goal

Add a GitHub Actions workflow that:
- Runs on every pull request and on every push to `main`.
- Installs the pinned Python version and `uv`, syncs dependencies from `uv.lock`.
- Runs `make check` and `make test` for every workspace package that defines a `Makefile` with
  those targets (currently just `packages/gulk-lib`).
- Fails the run if any check/test fails, giving PR authors and `main` the same signal a
  contributor gets locally from running `make check && make test` in the package directory.

## Proposed workflow design

### Where it lives

`.github/workflows/ci.yml` (does not exist yet — `.github/` is not present in the repo at all
today, confirmed via the API). Creating this file is the implementation follow-up to this plan,
not part of this issue.

### Triggers

```yaml
on:
  pull_request:
  push:
    branches: [main]
```

Plain `pull_request` (not `pull_request_target`) is sufficient — this repo has no secrets that the
CI job needs, so there's no reason to use the riskier trigger that would exec fork PR code with
elevated permissions.

### Toolchain setup steps

1. `actions/checkout@v4`.
2. `astral-sh/setup-uv@v5` (or latest `v5.x`, pinned to a specific tag/SHA per repo convention),
   configured to also install Python at the version declared in `.python-version`:
   ```yaml
   - uses: astral-sh/setup-uv@v5
     with:
       python-version-file: ".python-version"
       enable-cache: true
   ```
   `setup-uv`'s `python-version-file` input reads `.python-version` directly, so CI stays in sync
   with that file automatically instead of duplicating "3.12" as a literal in the workflow.
3. `uv sync --locked` at the repo root — this resolves and installs the whole workspace (all
   `packages/*` members plus root dev deps) from `uv.lock` in one step, matching how a contributor
   would set up the whole workspace locally. `--locked` (equivalently `--frozen` for skipping the
   lock-consistency check entirely) makes the job fail if `uv.lock` and the `pyproject.toml` files
   have drifted, which is a real signal worth surfacing rather than silently re-locking in CI.

### Running the checks/tests themselves

Recommendation: **one job, sequential steps per package, no matrix.** Concretely:

```yaml
jobs:
  check-and-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/setup-uv@v5
        with:
          python-version-file: ".python-version"
          enable-cache: true
      - run: uv sync --locked
      - name: gulk-lib checks
        run: make -C packages/gulk-lib check
      - name: gulk-lib tests
        run: make -C packages/gulk-lib test
```

**Why not a matrix across packages:** there's exactly one package today, and the whole point of a
matrix is to parallelize/isolate a variable set of things that's already known to be plural and
somewhat independent. With one package, a matrix is pure overhead (extra YAML, an extra layer of
indirection, extra job-spin-up time and duplicate `uv sync` runs across matrix legs) for zero
benefit. It also doesn't match "keep it simple" for a small solo/small-team project. If a second
package with its own `Makefile` shows up, a couple of extra sequential steps (as sketched below)
is a two-line diff; that's cheap enough that it doesn't justify building generalized matrix
machinery pre-emptively. A matrix would earn its keep once there are enough packages that (a) they
have meaningfully different toolchains/versions to vary across, or (b) total sequential runtime
becomes a real pain point — neither is true today.

**Why not one workflow step per package invoking a loop/`find`:** a hand-written shell loop that
discovers `Makefile`s and runs `check`/`test` dynamically sounds appealing for "automatically
picks up new packages," but it trades a compile-time-visible list of steps (readable directly in
the GitHub Actions UI, one named step per package/target, easy to see at a glance which check
failed) for a dynamic script whose failures are harder to scan and whose behavior is implicit. For
1–2 packages, explicit steps are more debuggable and not meaningfully more maintenance.

If/when a second package is added:

```yaml
      - name: gulk-lib checks
        run: make -C packages/gulk-lib check
      - name: gulk-lib tests
        run: make -C packages/gulk-lib test
      - name: gulk-server checks
        run: make -C packages/gulk-server check
      - name: gulk-server tests
        run: make -C packages/gulk-server test
```

If the package count grows enough that this becomes tedious (e.g., 4+), revisit with a matrix at
that point — not preemptively.

### Caching strategy

`astral-sh/setup-uv`'s `enable-cache: true` handles this — it caches the `uv` cache directory
(compiled wheels, resolved package archives) keyed on the lockfile hash, using
`actions/cache` under the hood. That's the standard, low-maintenance option and needs no extra
`actions/cache` step of our own. No separate pip cache is needed since this project uses `uv`
exclusively (no bare `pip`/`poetry` usage found anywhere in `pyproject.toml` or the Makefile).

### Failure-mode: new package without a Makefile / without check-test targets

Recommendation: **fail fast, explicitly, rather than silently skip.** Concretely, this means the
workflow should keep an explicit, hand-maintained list of `make -C <package> check`/`test` steps
(as shown above) rather than a "discover and run if present" script. Practical consequence: if
someone adds `packages/new-thing` without a `Makefile`, CI simply doesn't run anything for it
(same as today, since nothing references it) — it does **not** silently pass a phantom check, and
it does **not** need special-case skip logic. The reviewer adding the new workflow steps for that
package is naturally forced to notice it needs a `Makefile` with `check`/`test` targets, matching
`gulk-lib`'s convention, because the PR that "enables CI for the new package" is the same PR that
edits `ci.yml`. This is simpler than writing a `find packages -name Makefile | xargs -I{} ...`
auto-discovery script that has to handle the missing-target case (`make check` failing with "No
rule to make target" vs. the `Makefile` being entirely absent) and would fail in a more confusing
way (a shell script producing a wall of `make: *** No rule to make target 'check'` text) than a
missing, clearly-named step in the Actions UI. Auto-discovery could be revisited later if the
number of packages grows large enough that manually listing steps becomes real toil — not a
concern today with one package.

### Permissions

No job in this workflow needs to write to the repo, comment on PRs, or use any secret — default
read-only `GITHUB_TOKEN` permissions are sufficient:
```yaml
permissions:
  contents: read
```

## Risks / open questions

- **Godot / `gulk-server` (issues #2–#11).** No `gulk-server` package and no `godot/` directory
  exist in the repo yet (confirmed live — `packages/` has only `gulk-lib`, there is no top-level
  `godot/`). Godot projects are typically tested/exported via a separate toolchain (e.g. the
  `chickensoft-games/setup-godot` action or manual Godot CLI export steps) that has nothing to do
  with `uv`/pytest. Explicitly out of scope for this plan; if/when that project lands, it should
  get its own job (likely genuinely matrix-worthy once there's a Python job and a Godot job that
  are fundamentally different toolchains) in a follow-up to `ci.yml`, not shoehorned into the
  `check-and-test` job described here.
- **`uv` version pinning.** `setup-uv` can pin a specific `uv` version via `version:`; this plan
  doesn't mandate a specific pin but flags it as a follow-up decision for whoever implements
  `ci.yml` — pinning avoids surprise `uv` upgrades changing resolver/lock behavior in CI, but also
  means remembering to bump it. Reasonable to start unpinned (latest) and add a pin only if it
  ever causes a flaky/surprising CI break.
- **`watchexec`-based `watch` target.** Not runnable/relevant in CI (it's an interactive local dev
  loop) and is correctly excluded from the plan above.
- **Branch protection.** This plan only covers adding the workflow; making the new check(s)
  required via branch protection rules on `main` is a separate, follow-up configuration step (not
  something expressible in the workflow YAML itself) and isn't addressed here.

## Implementation follow-up (not part of this plan)

1. Add `.github/workflows/ci.yml` per the sketch above.
2. Open a PR, confirm the workflow runs green on that PR itself.
3. (Optional, separate task) Enable required status checks on `main` for the new job.
