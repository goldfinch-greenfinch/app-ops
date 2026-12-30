# app-ops

Public shared hub for `goldfinch-greenfinch` apps (native Android & Flutter): GitHub Actions reusable workflows, Google Play Store listing automation, agent skills/guidelines, and hosted app privacy policies.

## Live Privacy Policy URLs (GitHub Pages)

Published from `main:/docs` so individual app source repositories can remain private:

| App | Source Repo | Live Privacy Policy URL |
| --- | --- | --- |
| **All Apps (Index)** | — | https://goldfinch-greenfinch.github.io/app-ops/ |
| **Dandelion Book** | `Kids-Memories-App` | https://goldfinch-greenfinch.github.io/app-ops/dandelion-book/ |
| **Froggy Blitz** | `Froggy-Blitz-Maths-and-English` | https://goldfinch-greenfinch.github.io/app-ops/froggy-blitz/ |
| **Bird Whizz** | `bird-whizz` | https://goldfinch-greenfinch.github.io/app-ops/bird-whizz/ |
| **NestQuest** | `NestQuest` | https://goldfinch-greenfinch.github.io/app-ops/nestquest/ |

To add a new app's privacy policy:
1. Add `policies/<app-slug>.md` and `docs/<app-slug>/index.html`.
2. Add a card in `docs/index.html` and a row in the table above.
3. Push to `main`; GitHub Pages updates automatically.

## Reusable Workflows

Pin callers to `@v1` (or a commit SHA):

| Workflow | Purpose |
| --- | --- |
| `goldfinch-greenfinch/app-ops/.github/workflows/android-ci.yml@v1` | Build, lint/analyze, unit test, and upload debug APK (`project_type: android` or `flutter`). |
| `goldfinch-greenfinch/app-ops/.github/workflows/play-store-release.yml@v1` | Decode upload keystore, run tests, build signed AAB, authenticate via GCP OIDC, and upload to Google Play Console. |
| `goldfinch-greenfinch/app-ops/.github/workflows/play-store-listing.yml@v1` | Validate `play-store/` metadata & graphics on PRs and sync to Google Play Console on `main` via `actions/play-store-sync`. |

## Shared Actions

- `actions/play-store-sync`: Composite action wrapping `sync_play_store.py` (offline validation + idempotent SHA-256 image & metadata sync via Android Publisher API v3).

## Agent Customizations

- `AGENTS.md`: Shared rules loaded across all chats in projects with `app-ops` attached (privacy policy hosting, workflow reuse, and per-repo `AGENTS.md` / `README.md` / `todo.md` standards).
- `.agents/skills/reuse-play-workflows/SKILL.md`: Instructions and caller templates for onboarding any Android or Flutter app repo to these workflows.

## Onboarding a New App Repo

1. Add root `AGENTS.md`, `README.md`, and `todo.md` following the shared standards in `AGENTS.md`.
2. Add the thin caller workflows in `.github/workflows/` (`android-ci.yml`, `play-store-release.yml`, `play-store-listing.yml`) referencing `@v1`.
3. Add repository secrets: `KEYSTORE_BASE64`, `STORE_PASSWORD`, `KEY_PASSWORD` (plus `GOOGLE_SERVICES_JSON_BASE64` for Firebase apps and optional `KEY_ALIAS` if not `upload`).
4. Grant the app repo OIDC access to `github-play-publisher@play-store-developer-517910.iam.gserviceaccount.com` (`roles/iam.workloadIdentityUser`).
5. Add `play-store/` (`details.json`, `listings/<locale>/`, `images/`, `whatsnew/`) and add the app's privacy policy under `policies/` + `docs/` in this repo.

## Contact

Developer contact: **adamlaurajacob@gmail.com**
