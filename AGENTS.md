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

## 3. Per-App Documentation (`AGENTS.md` & `README.md`)
- **Required in every repo:** Every repository under `goldfinch-greenfinch` (including each Android/Flutter app repo) MUST maintain a root `AGENTS.md` and `README.md`. When creating a new app or working in a repo that lacks either file, create them before finishing.
- **Clear split of responsibility:**
  - **`AGENTS.md` (for agents & maintainers):** Compact technical reference covering stack & DB/schema version, non-negotiable app/game invariants, key package/directory map, Dev QA requirements, and exact build/test/release commands. Do not duplicate shared rules already defined in `app-ops/AGENTS.md`.
  - **`README.md` (for humans):** App overview and core features, tech stack, local setup/build/test steps, CI/Play Store release overview, and a link to the app's privacy policy on `https://goldfinch-greenfinch.github.io/app-ops/<app-slug>/`.
- **Update in the same change:** Whenever a task changes architecture, dependencies/SDKs, database/migration versions, core invariants, build/test commands, or major features, update the repo's `AGENTS.md` and `README.md` in the same commit/PR—don't leave docs for a follow-up.
- **Avoid bloat and changelog drift:**
  - Keep each app's `AGENTS.md` concise (aim for **≤ 60–80 lines**), since all connected repos' `AGENTS.md` files are auto-loaded in multi-repo project chats. Move deep design specs or backlogs into `docs/` and reference them.
  - Edit existing bullets in place to reflect current truth rather than appending history; keep release history in `docs/RELEASE_NOTES.md` or `play-store/whatsnew/`.
  - Skip doc edits for minor bug fixes or internal refactors that don't affect behavior, invariants, architecture, or setup.

## 4. Per-Repo Task Tracking (`todo.md`)
- **Maintain a root `todo.md` in every repo:** Every repository under `goldfinch-greenfinch` MUST keep a root lowercase `todo.md` tracking upcoming work, known bugs, release/onboarding gaps, and feature ideas using Markdown task lists (`- [ ]` / `- [x]`) grouped by priority or theme (e.g., In Progress / Next Up, Bugs & Polish, Feature Backlog).
- **Keep `todo.md` in sync with work:**
  - When completing an item tracked in `todo.md`, mark it `[x]` (or prune already-shipped items so the file stays focused on active and upcoming work).
  - When deferring follow-ups, discovering bugs, or capturing new feature ideas during a task, add a concise checkbox item to `todo.md`.
  - Never record secrets, credentials, or private user data in `todo.md` (especially in public repos like `app-ops`).

## 5. Git Persistence & Auto-Push (Strict)
- **Always commit and push without asking:** Remote conversation VMs are isolated per conversation, so unpushed work does not persist to future chats. After completing and verifying any code, config, or documentation changes in a Git repository with a remote, ALWAYS stage, commit with a clear message, and `git push` to the active branch automatically without asking first, and report the commit SHA and branch.
- **If not a Git repository (or no remote):** Do not leave changes stranded on the VM—explicitly ask the user whether to initialize a Git repo / create and attach a GitHub repository and push the changes.
- **Safety guardrails:** Never commit secrets, keystores, `.env` files, or credentials, and never force-push (`--force`). If a push is rejected or auth fails, stop and report the error.
