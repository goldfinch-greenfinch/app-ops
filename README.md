# app-ops

Shared GitHub Actions reusable workflows, Google Play Store listing automation, and agent skills for `goldfinch-greenfinch` apps (native Android & Flutter).

## Reusable Workflows

Pin callers to `@v1` (or a commit SHA):

| Workflow | Purpose |
| --- | --- |
| `goldfinch-greenfinch/app-ops/.github/workflows/android-ci.yml@v1` | Build, lint/analyze, unit test, and upload debug APK (`project_type: android` or `flutter`). |
| `goldfinch-greenfinch/app-ops/.github/workflows/play-store-release.yml@v1` | Decode upload keystore, run tests, build signed AAB, authenticate via GCP OIDC, and upload to Google Play Console. |
| `goldfinch-greenfinch/app-ops/.github/workflows/play-store-listing.yml@v1` | Validate `play-store/` metadata & graphics on PRs and sync to Google Play Console on `main` via `actions/play-store-sync`. |

## Shared Actions

- `actions/play-store-sync`: Composite action wrapping `sync_play_store.py` (offline validation + idempotent SHA-256 image & metadata sync via Android Publisher API v3).

## Agent Skills

- `.agents/skills/reuse-play-workflows/SKILL.md`: Instructions and caller templates for onboarding any Android or Flutter app repo to these workflows.

## Repository Settings

This repository is private and configured with **Settings → Actions → General → Access → Accessible from repositories owned by `goldfinch-greenfinch`** (`access_level: user`) so private app repos under `goldfinch-greenfinch` can call these workflows and actions.

## Onboarding a New App Repo

1. Add the thin caller workflows in `.github/workflows/` (`android-ci.yml`, `play-store-release.yml`, `play-store-listing.yml`) referencing `@v1`.
2. Add repository secrets: `KEYSTORE_BASE64`, `STORE_PASSWORD`, `KEY_PASSWORD` (plus `GOOGLE_SERVICES_JSON_BASE64` for Firebase apps and optional `KEY_ALIAS` if not `upload`).
3. Grant the app repo OIDC access to `github-play-publisher@play-store-developer-517910.iam.gserviceaccount.com` (`roles/iam.workloadIdentityUser`).
4. Add `play-store/` (`details.json`, `listings/<locale>/`, `images/`, `whatsnew/`).
