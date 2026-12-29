# Goldfinch Android Apps — Shared Standards (`app-ops`)

Cross-project rules that apply to every Android and Flutter app under `goldfinch-greenfinch`.

## 1. Privacy Policies (Public Hosting in `app-ops`)
- **Single public host:** All app privacy policies MUST live in this public `goldfinch-greenfinch/app-ops` repository and be served via GitHub Pages from `main:/docs` at `https://goldfinch-greenfinch.github.io/app-ops/<app-slug>/`.
- **When creating or updating an app's privacy policy:**
  1. Add or update `policies/<app-slug>.md` (Markdown source) and `docs/<app-slug>/index.html` (published HTML page) in `goldfinch-greenfinch/app-ops`.
  2. Add a card for the app in `docs/index.html` and a row in `README.md`.
  3. Point the app repo's `PRIVACY_POLICY.md`, `play-store/details.json` (`contactWebsite`), and any in-app privacy links directly to `https://goldfinch-greenfinch.github.io/app-ops/<app-slug>/`.
- **No per-app redirect stubs or separate policy repos:** Do not create `docs/index.html` redirect pages inside app repos or separate privacy-policy repositories.

## 2. CI/CD & Google Play Store Workflows
- **Always reuse `app-ops` workflows:** Never copy-paste full Android/Flutter CI, Play Store release, or `sync_play_store.py` scripts into individual app repos. Use thin caller workflows referencing `goldfinch-greenfinch/app-ops/.github/workflows/{android-ci,play-store-release,play-store-listing}.yml@v1`.
- **Follow the skill:** Use `.agents/skills/reuse-play-workflows/SKILL.md` (`/reuse-play-workflows`) whenever onboarding a new app or updating CI/Play Store workflows.
- **No secrets in `app-ops`:** Because `goldfinch-greenfinch/app-ops` is public (for GitHub Pages), never commit keystores, API keys, passwords, `google-services.json`, or private credentials here. Keep all secrets in each app repo's GitHub Actions Secrets.
