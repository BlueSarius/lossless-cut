# 08 — CI tests on Windows only

**Type:** infra (saves CI time) · **Depends on:** nothing

## What & why
Upstream's `Test` workflow runs on `ubuntu-latest` and `windows-latest`. This fork is only built and used on Windows, so the test matrix is **Windows only**.

(This change used to also restrict the triggers to pull requests + pushes to `master`, so each PR commit wasn't tested twice. Upstream does that itself since `0fe3caa9` "Tests: don't run twice for each push to a pull request", so that part was dropped in the sync to `a30b0539`.)

## How
In `.github/workflows/test.yml`:
- Change the matrix to `os: [windows-latest]`.
- If upstream's triggers ever go back to running on every push, restrict them again to `push: branches: [master]` + `pull_request`.

If upstream renames the workflow or adds more OSes or jobs, apply the same idea: keep only Windows.
Leave `build.yml` (upstream's release build) alone. It only runs on tags, a schedule or manually, and is not used by this fork. The fork's builds use `build-windows.yml` (change 01).

## Verify
On the sync PR, the Checks tab shows a single `test (windows-latest)` job.

## Drop when
Never. If the fork is ever used on Linux or macOS, add those OSes back.
