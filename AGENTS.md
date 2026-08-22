# AGENTS.md — operating rules for ALL developer-agents in this repo

Both **Claude Code** and **Antigravity** MUST read this before any action. Tool-native
files (`CLAUDE.md`, `GEMINI.md`) only point here — this is the canonical source *for this
repo*. See `PROJECT_BRIEF.md` for what the app is and `SESSION_HANDOFF.md` for current
state.

## The org rules are not in this file

**`fairGround-co/ops` → `AGENTS.md` is canonical for the whole org** — branching,
coordination, the GitHub PM substrate, versioning, the reuse gate, the `Never` list. Read
it before acting. It is a **private** repo; if you cannot read it, say so rather than
guessing at the rules.

This file deliberately does **not** restate those rules. A copy in every repo is a fork
that drifts, and OPS-32 exists because propagating a change to N copies is exactly what
does not happen. What follows is only what is specific to `ks-mappainter`.

Design-system rules live in **`fairGround-co/design-system` → `docs/consuming.md`**.

## What this repo is

A single-page Minecraft map-art build guide: load an image, dither it against the
Minecraft map palette, and get a per-block build guide plus survival-mode navigation
tools. Deployed to GitHub Pages at https://fairground-co.github.io/ks-mappainter/.

It is **Kyle's personal utility** (the `ks-` prefix), not a fairGround product or client
work. That matters for one live decision: it consumes the design system's **neutral
reference tier only** — no `data-brand`, no theme package (`KS-3`).

## Decisions are `KS-n`

This repo's log is `DECISIONS.md`, prefix **`KS`**, registered per OPS-29 (`ops#42`).

- Cite decisions **with their prefix** — `KS-3`, `OPS-28`, `DS-19`. Never a bare `#n`,
  which in prose means an *issue*. Never `D-n`, which is retired and resolves to two
  different logs.
- Take your number from **`origin/main` and `gh pr list`**, not from your worktree.
  Checking `main` alone is measurably insufficient (OPS-31).
- **Insert in numeric position; never append.** Append-only governs content, not file
  position.
- Before citing an entry, **grep the file for its number** — an entry reading
  authoritatively is not evidence it is live.
- Read `ops` → `docs/decisions-migration-playbook.md` before doing anything structural to
  this file. Ten traps, every one measured.

## Cross-repo references need the repo name

`design-system#38`, `ops#42`, `fairGround-co/ks-mappainter#40`. **Never a bare `#38`.**

This is not stylistic. This repo and `design-system` both have issues in the 37–45 range,
and a bare number silently resolves to whichever repo you are reading it in. It has
already produced wrong links in this repo's own issue bodies once.

## ⚠️ This repo is PUBLIC and cannot consume the shared CI actions

A workflow in a **public** repo cannot resolve an action stored in a **private** repo, and
`ops` is private with `access_level: user` already maximal. So the OPS-28 pattern —
"consuming repos keep thin `@main` callers" — **does not currently work here**.

- Tracked as **#46**; it blocks #9, #10 and #12.
- **Do not vendor the actions to work around it.** That is the fork OPS-28 forbids, and a
  silently diverged guard is worse than no guard.
- Full analysis: `ops` → `docs/decisions-migration-playbook.md` §0.

Until #46 is decided, this repo has **no automated review gates**. Branch protection
requires a PR but requires zero approvals and zero status checks, and `enforce_admins` is
false. Act accordingly: the discipline is manual, so it is on you.

## Repo layout

```
index.html    the ENTIRE app — 2,055 lines (CSS 10–285, markup 286–462, JS 463–2053)
palette.json  the Minecraft map-colour palette — DATA, not code
firebase/     database.rules.json (RTDB security rules)
examples/     regression fixtures + a legacy palette
images/       user-uploaded map art, committed by the app itself — see below
.github/      one workflow: the Pages deploy
```

There is **no build, no `package.json`, no test suite**. Adding them is #13.

## Repo-specific hazards

1. **The app writes to its own git repo.** `publishImage` (~1700) PUTs user images to the
   GitHub contents API and commits to `main` as `Add map-art image <name>`. That is data
   files in git — on ops' `Never` list — and it works only because `enforce_admins` is
   false. Tracked as #34, replaced by #40/#41. Do not build on it.

2. **A `public_repo` OAuth token sits in `localStorage`** as `mcmp_gh_token`, because of
   (1). Write scope over every public repo the user owns. Tracked as #43 — it gets
   *deleted*, not mitigated, once #40 lands.

3. **The repo being public is load-bearing for the app.** `rawUrl` (~1648) fetches the
   image library unauthenticated from `raw.githubusercontent.com`. Going private breaks
   the image library until #40 moves blobs to Firebase Storage. This interacts with #46 —
   read both before touching either.

4. **Firestore on the `mcmappainter` project is in legacy Datastore mode**, which is why
   the app uses Realtime Database. It is a workaround, documented at `index.html:1823`,
   not a preference. Tracked as #38.

5. **The Firebase project is still named `mcmappainter`** — the repo was renamed
   2026-07-09 and the project was not. #35.

6. **Commit messages are not yet conventional.** They must be from now on (`feat:`,
   `fix:`, `docs:`, `chore:`, `refactor:`, `!` for breaking). The enforcing hook is #9,
   which is blocked by #46 — so until then this is manual discipline, and #11
   (release-please) depends on the history being parseable.

## Versioning today

`deploy.yml` stamps `v1.0.<git rev-list --count HEAD>` into the `/*BUILD*/` marker at
deploy time. That is a **build number, not a version**: it moves on docs commits and on
the app's own image commits, it cannot express a breaking change, and it is recorded
nowhere. Replacing it with release-please is #11.

## Before you finish

Follow ops' `AGENTS.md` "Before you finish", and specifically for this repo:

- Update `CHANGELOG.md`; refresh `SESSION_HANDOFF.md`.
- Add a `KS-n` entry if you settled an architecture question — numbered per the rules above.
- Open a PR referencing the issue (`Closes #N`). **Never merge your own** — Kyle reviews.
- Sweep for un-logged deferrals and file them as issues **in the same turn**.

## Current state

This repo is **mid-migration** onto the platform: `ops` governance, `@fairground-co/core`,
and a full React rewrite. 45 issues across seven epics on
[Project #7](https://github.com/users/fairGround-co/projects/7). Read
`SESSION_HANDOFF.md` for where it actually stands, and take work from the board — not from
this file, which will not be updated per-task.
