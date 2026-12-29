---
name: reuse-play-workflows
description: >-
  Sets up or updates GitHub Actions CI, Google Play signed AAB deployment, and
  Play Store listing-as-code sync by reusing the shared workflows in
  goldfinch-greenfinch/app-ops. Use whenever adding CI/CD, Play Store deploy,
  or store listing sync to an Android or Flutter app repository under
  goldfinch-greenfinch.
---

# Reuse Shared Android & Play Store Workflows (`goldfinch-greenfinch/app-ops`)

Never copy-paste full Android CI, Play Store release, or `sync_play_store.py` scripts into individual app repositories. Always create thin caller workflows in the app repo that delegate to `goldfinch-greenfinch/app-ops` pinned to `@v1`.

## 1. Choose the App's Parameters

Inspect the target app repo first to determine:
- **`project_type`**: `"android"` (native Gradle with `./gradlew` at repo root) or `"flutter"` (`pubspec.yaml` + `android/`).
- **`package_name`**: Android `applicationId` from `app/build.gradle.kts` or `android/app/build.gradle.kts`.
- **`artifact_name` prefix**: Short kebab-case app slug (e.g. `froggy-blitz`, `dandelion-book`, `bird-whizz`).
- **Firebase**: Whether `app/google-services.json` (or `android/app/google-services.json`) is required (`require_google_services: true` + `GOOGLE_SERVICES_JSON_BASE64` secret).
- **Flutter extras** (if `project_type: flutter`):
  - `flutter_version`: pin to the repo's Flutter version (check `.metadata` revision / `pubspec.yaml` Dart SDK) so future Flutter releases don't break Gradle wrapper compatibility.
  - `java_version`: match `android/app/build.gradle.kts` (`"17"` or `"21"`).
  - `base_version_code`: current highest Play Console versionCode so CI computes `--build-number=$((base_version_code + github.run_number))` (omit or `-1` to use `pubspec.yaml` as-is).
  - Ensure `android/app/build.gradle.kts` handles missing `key.properties` safely (using `as? String`) so debug CI builds do not crash when `key.properties` is absent.

## 2. Add Thin Caller Workflows in `.github/workflows/`

All three workflows live in the app repo so each app triggers, runs, and views deploys independently.

### A. `.github/workflows/android-ci.yml`

```yaml
name: Android CI (Build & Test)

on:
  push:
    branches: [main, master]
    paths-ignore:
      - "play-store/**"
  pull_request:
    paths-ignore:
      - "play-store/**"
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: android-ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  ci:
    uses: goldfinch-greenfinch/app-ops/.github/workflows/android-ci.yml@v1
    with:
      project_type: android # or flutter
      artifact_name: <app-slug>-debug-apk
      # java_version: "17" # optional (default "21")
    secrets: inherit
```

### B. `.github/workflows/play-store-release.yml`

Always grant `permissions: contents: read` and `id-token: write` on the caller job (required for OIDC to GCP).

```yaml
name: Deploy <App Name> to Google Play

on:
  push:
    branches: [main]
    paths-ignore:
      - "play-store/details.json"
      - "play-store/listings/**"
      - "play-store/images/**"
      - "play-store/STORE_LISTING.md"
      - ".github/workflows/play-store-listing.yml"
  workflow_dispatch:
    inputs:
      track:
        description: "Google Play release track"
        required: true
        default: "internal"
        type: choice
        options: [internal, alpha, beta, production]
      status:
        description: "Release status ('draft' to review in Play Console, 'completed' to roll out immediately)"
        required: true
        default: "completed"
        type: choice
        options: [completed, draft]
      upload_to_play:
        description: "Upload signed AAB directly to Google Play Console (disable to only build the AAB artifact)"
        required: true
        default: true
        type: boolean

permissions: {}

concurrency:
  group: play-store-release
  cancel-in-progress: false

jobs:
  deploy:
    if: github.ref == 'refs/heads/main'
    permissions:
      contents: read
      id-token: write
    uses: goldfinch-greenfinch/app-ops/.github/workflows/play-store-release.yml@v1
    with:
      project_type: android # or flutter
      package_name: <com.example.app>
      artifact_name: <app-slug>-release-aab
      track: ${{ inputs.track || 'internal' }}
      status: ${{ inputs.status || 'completed' }}
      upload_to_play: ${{ github.event_name == 'push' || inputs.upload_to_play }}
      # require_google_services: true # if Firebase app
      # java_version: "17"            # optional (default "21")
      # base_version_code: 17         # Flutter only: auto-increment build number
    secrets: inherit
```

### C. `.github/workflows/play-store-listing.yml`

Only add `".github/workflows/play-store-listing.yml"` to `pull_request.paths` / `push.paths` once `play-store/listings/` is populated; otherwise keep `paths` limited to `play-store/**` so PRs don't fail validation or overwrite a live listing prematurely.

```yaml
name: Sync <App Name> Play Store Listing

on:
  pull_request:
    paths:
      - "play-store/**"
  push:
    branches: [main]
    paths:
      - "play-store/details.json"
      - "play-store/listings/**"
      - "play-store/images/**"
  workflow_dispatch:
    inputs:
      dry_run:
        description: "Validate against Google Play API without committing changes"
        required: true
        default: false
        type: boolean
      skip_images:
        description: "Sync text metadata and contact details only (skip icon, feature graphic, and screenshots)"
        required: true
        default: false
        type: boolean
      force_images:
        description: "Force re-uploading images even if SHA-256 matches Play Console"
        required: true
        default: false
        type: boolean
      changes_not_sent_for_review:
        description: "Stage changes in Play Console without automatically submitting for review"
        required: true
        default: false
        type: boolean

permissions: {}

concurrency:
  group: play-store-listing
  cancel-in-progress: false

jobs:
  listing:
    permissions:
      contents: read
      id-token: write
    uses: goldfinch-greenfinch/app-ops/.github/workflows/play-store-listing.yml@v1
    with:
      package_name: <com.example.app>
      dry_run: ${{ inputs.dry_run == true }}
      skip_images: ${{ inputs.skip_images == true }}
      force_images: ${{ inputs.force_images == true }}
      changes_not_sent_for_review: ${{ inputs.changes_not_sent_for_review == true }}
```

## 3. Standard `play-store/` Layout (Listing as Code)

Do **not** copy `sync_play_store.py` into app repos — it runs directly from `goldfinch-greenfinch/app-ops/actions/play-store-sync@v1`.

```text
play-store/
├── details.json                         # contactEmail, contactWebsite, optional defaultLanguage
├── listings/<locale>/                   # e.g. en-GB, en-US
│   ├── title.txt                        # <= 30 chars, no ALL CAPS / banned promo terms
│   ├── short_description.txt            # <= 80 chars
│   └── full_description.txt             # <= 4000 chars
├── images/
│   ├── icon/                            # single 512x512 PNG (<= 1 MB)
│   ├── featureGraphic/                  # single 1024x500 24-bit PNG (no alpha) or JPEG
│   ├── phoneScreenshots/                # up to 8, 24-bit PNG/JPEG, 320..3840px, <= 2:1
│   ├── sevenInchScreenshots/            # optional
│   └── tenInchScreenshots/              # optional
└── whatsnew/
    └── whatsnew-<locale>                # no file extension, <= 500 chars
```

## 4. One-Time Repo & Cloud Onboarding Checklist

Verify and remind the user of any missing items when onboarding a new app repo:

1. **GitHub repository secrets** (`Settings → Secrets and variables → Actions`):
   - `KEYSTORE_BASE64`: base64-encoded upload `.jks` keystore
   - `STORE_PASSWORD`: keystore password
   - `KEY_PASSWORD`: key password
   - `KEY_ALIAS` *(optional)*: only needed if the upload key alias is not `upload`
   - `GOOGLE_SERVICES_JSON_BASE64` *(optional)*: base64-encoded `google-services.json` for Firebase apps
2. **GCP Workload Identity Federation binding** (confirm with user before running IAM changes):
   ```bash
   gcloud iam service-accounts add-iam-policy-binding \
     github-play-publisher@play-store-developer-517910.iam.gserviceaccount.com \
     --project=play-store-developer-517910 \
     --role="roles/iam.workloadIdentityUser" \
     --member="principalSet://iam.googleapis.com/projects/455048723691/locations/global/workloadIdentityPools/github-actions/attribute.repository/goldfinch-greenfinch/<REPO_NAME>"
   ```
3. **Google Play Console access**: Confirm `github-play-publisher@play-store-developer-517910.iam.gserviceaccount.com` has release/listing permissions for `<package_name>` in Play Console (and the first AAB has been uploaded manually if the app is brand new).
