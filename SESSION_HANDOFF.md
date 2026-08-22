# Session handoff — current state

*Updated 2026-08-22. This file points at the issue list; it never carries a parallel
backlog (ops `AGENTS.md` coordination rule 1). If it disagrees with the board, the board
is right.*

Board: **[MC Map Painter, Project #7](https://github.com/users/fairGround-co/projects/7)**
— 46 issues, 7 epics, every item carrying Status / Area / Priority / Effort / Model.
Three are `Blocked` (#9, #10, #12) and one is in progress (#8).

## Where the repo stands (2026-08-22)

The application is **untouched**. Nothing in the migration has changed a line of
`index.html`. What exists so far is the plan, the tracking substrate, and this doc set.

- `index.html` is still the entire app: 2,055 lines, no build, no `package.json`, no test.
- Still deployed and working at https://fairground-co.github.io/ks-mappainter/.
- Governance docs exist as of #8 (this change). `DECISIONS.md` holds `KS-1`–`KS-4`.
- **No automated review gates.** See the blocker below.

## In flight

**#8 — the agent doc set.** PR #47, branch `cc/8-agent-docs`, awaiting Kyle's review.
Adds `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `PROJECT_BRIEF.md`, `DECISIONS.md`,
`CHANGELOG.md` and this file, plus a second commit pointing `README.md`'s layout table at
the new doc set. Docs only — `index.html` untouched.

Nothing else is in flight. No other branch exists.

## 🔴 Blocked, and it needs Kyle

**#46 — this repo is public and cannot consume the private `ops` CI actions.**

A public repo's workflow cannot resolve an action in a private repo. `ops` already has the
maximal `access_level: user`, and `fairGround-co` is a user account so `internal`
visibility does not exist. Measured; the analysis is `ops` →
`docs/decisions-migration-playbook.md` §0, whose table does not list this repo and whose
closing line claims no such repo exists. Corrected via `ops#45`.

This blocks **#9** (commit-msg hooks + hooks-drift), **#10** (closing-keywords,
decisions-supersession, docs-only gate) and **#12** (required status checks).

Four options are laid out in #46. The one that is *not* an option is vendoring the actions
— that is the fork OPS-28 forbids.

⚠️ **The sequencing trap:** if the answer is "flip this repo private" (the `design-system`
precedent), note that the repo being public is currently **load-bearing for the app** —
`rawUrl` (~1648) fetches the image library unauthenticated from
`raw.githubusercontent.com`. Going private breaks the image library **until #40** moves
blobs to Firebase Storage. Cheap after Epic G; breaking before it.

## What the next agent should pick up

**#13 — `package.json`, Vite and React 18.** The most valuable unblocked work. Epic A's
remaining issues are either blocked by #46 (#9, #10, #12) or waiting on #34 (#11), so the
build is the way forward.

Also genuinely available now:

- **#38** — the Firestore provisioning spike. `human`-tier, needs the Firebase and GCP
  consoles, and it blocks eight issues in Epic G. Starting it early is free.
- **#32** — `docs/ui-inventory.md`, the element census against core. Best written early
  because it is the map Epic D navigates by.
- **#34** — the images-in-git decision. Its *implementation* is #40/#41, but the
  disposition of the six committed PNGs (and whether to purge them from history — the repo
  is public) is a decision that can be made now and that #45 depends on.
- **#48** — the README documents a fine-grained-PAT flow with a *GitHub upload token*
  field that does not exist in the app; what shipped was account-wide `public_repo` OAuth.
  Small, and the repo is public, so the text currently understates credential scope to
  anyone reading it. Becomes a deletion once #43 lands.

**Do not start #11** (release-please) before #34. The app's own image commits are in the
history release-please would read.

## Two decisions deliberately left open

Neither should be pre-empted by downstream work (Kyle, 2026-08-21):

- **#38** — Firestore provisioning: a named Native-mode database on the existing project,
  or a new `ks-mappainter` project.
- **#39** — does presence leave RTDB? Firestore has no `onDisconnect`, so moving it means
  heartbeats plus a stale-record sweep, and a ghost-peer window. The issue asks for a
  number, not an adjective.

## Org conventions this repo is current on

- **OPS-29** — `KS` prefix minted and used; registration in ops is `ops#42` (open).
- **OPS-31** — numeric-position insertion, numbers taken from `main` *and* open PRs.
- **OPS-32** — propagation issues filed in ops rather than edits to it: `ops#42`, `ops#45`.
- **OPS-28** — no shared mechanism forked or vendored here. Consuming them is blocked
  (#46) rather than worked around.
- **OPS-35** — the inventory row refresh is `ops#42`.

Not yet current on: conventional-commit enforcement (#9, blocked), release-please (#11),
the supersession gate (#10, blocked).

## References

- Rules: `AGENTS.md` → `fairGround-co/ops` → `AGENTS.md`
- Design system: `fairGround-co/design-system` → `docs/consuming.md`
- Decisions migration traps: `fairGround-co/ops` → `docs/decisions-migration-playbook.md`
- Graduation candidates from this app's UI: `design-system#37`–`#43`
