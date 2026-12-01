# 09 — Remove unused upstream workflows

**Type:** infra (no failing runs) · **Depends on:** nothing

## What & why
Upstream has GitHub Actions workflows for things this fork doesn't do. They need upstream's secrets, so on the fork they can only fail:
- `build.yml` ("Build/release"): upstream's release build for all platforms, signed and published to GitHub Releases and the Snap store. Runs on `v*` tags and **daily**. The fork builds with `build-windows.yml` (change 01) instead.
- `store-release.yml`: publishes to the Mac App Store and Microsoft Store. Runs **daily** on a schedule.
- `website-release-deploy.yml`: deploys losslesscut.app (Cloudflare). Runs on **every published release**, so after every fork Windows build (change 01's `build-windows.yml` publishes a release).
- `website.yml`: builds and checks the losslesscut.app website from `website/`. Not needed for the app.

They are deleted.

## How
Delete `.github/workflows/build.yml`, `.github/workflows/store-release.yml`, `.github/workflows/website-release-deploy.yml` and `.github/workflows/website.yml`.

On a new upstream, also check `.github/workflows/` for any **other new workflow** that publishes, deploys, runs on a schedule or on `release`, or needs upstream secrets, and delete it too (then list it here).
Keep `test.yml` (change 08) and `build-windows.yml` (change 01).
Before deleting `build.yml`, compare its Windows steps with `build-windows.yml` (see change 01's Verify).

## Verify
- `ls .github/workflows/` shows only `build-windows.yml` and `test.yml`.
- The Actions tab lists only "Build Windows release" and "Test" as workflows.

## Drop when
Never.
