# Changelog

Conventional commits from 2026-08-22 onward. Automated versioning (release-please) is #11,
which depends on that history being parseable — so entries before it are hand-written.

Note that the version string the deployed app shows today (`v1.0.<N>` in the header badge)
is a **build number**, not a release: `deploy.yml` computes it from `git rev-list --count
HEAD` at deploy time. It moves on docs commits and cannot express a breaking change.
Replacing it is #11.

## 2026-08-22 — The repo becomes governable (#8)

The first change of the platform migration. No application code was touched.

- **Added the standard agent doc set.** `AGENTS.md` is canonical for this repo, with
  `CLAUDE.md` and `GEMINI.md` as thin pointers carrying no rules of their own.
  `PROJECT_BRIEF.md` states what the app is and where it is going;
  `SESSION_HANDOFF.md` carries current state.
- **`AGENTS.md` deliberately does not copy the org rules.** It points at
  `fairGround-co/ops` → `AGENTS.md` instead. A copy per repo is a fork that drifts, and
  OPS-32 exists because propagating a change to N copies is what does not happen
  (`KS-1`).
- **Opened `DECISIONS.md` with the `KS` prefix**, recording the four decisions that shape
  the migration: the governance adoption (`KS-1`), the full React rewrite (`KS-2`),
  core's neutral tier with no `ks-theme` (`KS-3`), and the graduation-candidate route for
  this app's novel UI (`KS-4`). Prefix registration in ops is `ops#42`.
- **Documented the repo's hazards where an agent will actually find them** — the app
  committing user images to its own `main`, the `public_repo` OAuth token in
  `localStorage`, the repo's public visibility being load-bearing for the image library,
  and Firestore being misprovisioned in Datastore mode.

### Known gap this change does not close

This repo is **public** and `ops` is **private**, so it cannot resolve the shared CI
actions — `access_level: user` is already maximal and still does not reach a public
consumer. The governance substrate is therefore adopted as **rules** before it can be
adopted as **mechanism**, and this repo currently has no automated review gates at all.
Tracked as #46, blocking #9, #10 and #12. Vendoring the actions would be the fork OPS-28
forbids and is explicitly not the answer.
