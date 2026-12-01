# 09 — Remove unused upstream workflows

**Type:** infra (no failing runs) · **Depends on:** nothing

## What & why
Upstream has GitHub Actions workflows for things this fork doesn't do. They need upstream's secrets, so on the fork they can only fail:
- `store-release.yml`: publishes to the Mac App Store and Microsoft Store. Runs **daily** on a schedule.
- `website-release-deploy.yml`: deploys losslesscut.app (Cloudflare). Runs on **every published release**, so after every fork Windows build (change 01's `build-windows.yml` publishes a release).
- `website.yml`: builds and checks the losslesscut.app website from `website/`. Not needed for the app.

They are deleted.

## How
Delete `.github/workflows/store-release.yml`, `.github/workflows/website-release-deploy.yml` and `.github/workflows/website.yml`.

On a new upstream, also check `.github/workflows/` for any **other new workflow** that publishes, deploys, runs on a schedule or on `release`, or needs upstream secrets, and delete it too (then list it here).
Keep `test.yml` (change 08) and `build-windows.yml` (change 01). Leave upstream's `build.yml`: it is disabled in the fork's Actions settings ("Build/release": disabled manually), so it never runs.

## Verify
- `ls .github/workflows/` shows only `build.yml`, `build-windows.yml` and `test.yml`.
- The Actions tab shows no new "Store release", "Website" or "Website deploy after release" runs.

## Drop when
Never.
