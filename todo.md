# app-ops — Todo & Backlog

Tracking shared infrastructure, privacy policy hosting, and reusable workflow maintenance across `goldfinch-greenfinch` apps. (Public repo: never record secrets or private credentials here.)

## Next Up
- [ ] **Host Wyrmlore (`Dragon-Quiz-Game`) privacy policy:** Add `policies/wyrmlore.md`, `docs/wyrmlore/index.html`, a card in `docs/index.html`, and a table row in `README.md` once ready for Play Store submission.
- [x] **Host NestQuest (`NestQuest`) privacy policy:** Added `policies/nestquest.md`, `docs/nestquest/index.html`, index card, and README row.

## Workflow & Tooling Maintenance
- [ ] **Keep `@v1` tag aligned with `main`:** Update the floating `v1` release tag whenever reusable workflows in `.github/workflows/` receive non-breaking fixes so caller repos pick them up automatically.
- [ ] **Onboard remaining app repos to shared CI & Play Store workflows:** Add thin caller workflows in `Dragon-Quiz-Game` and `bird-whizz` using `.agents/skills/reuse-play-workflows/SKILL.md` (`NestQuest` onboarded).
- [ ] **Verify GitHub Pages privacy policy index:** Periodically check that every published app under `goldfinch-greenfinch` has an up-to-date card on `https://goldfinch-greenfinch.github.io/app-ops/`.
