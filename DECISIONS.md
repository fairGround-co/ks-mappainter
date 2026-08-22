# Decisions Log — ks-mappainter

Append-only. Newest at top. **Numbering is per-repo with a repo prefix: `KS-n` here**,
`OPS-n` in `fairGround-co/ops`, `DS-n` in `fairGround-co/design-system` (OPS-29). The
prefix is registered in ops' OPS-29 registry via `ops#42`.

Repo-scoped decisions only. Org-scoped decisions (repo topology, CI mechanisms,
governance) live in ops' `DECISIONS.md`; design-system contract and component decisions
live in design-system's.

**Before you add an entry**, read `fairGround-co/ops` → `AGENTS.md` rules 10–13 and
`docs/decisions-migration-playbook.md`. In short: take your number from `origin/main`
**and** `gh pr list`; insert in numeric position rather than appending; mark a superseded
entry on both sides in the same PR; and never cite an entry without grepping this file for
its number first.

---

## Platform migration — the four decisions that shape it (2026-08-21, with Kyle — issues #2, #8)

KS-4. **Novel UI elements are registered as `graduation-candidate` issues in
    `design-system`, not graduated directly and not left unrecorded.** This app was
    built with no reference to the design system, which makes its UI evidence rather
    than only a migration cost: where it independently agrees with the contract that is
    corroboration, and where it has something core lacks it is a candidate. Seven were
    filed — `design-system#37`–`#43`.
    - **Two are unblocked** because this app supplies the second consumer the graduation
      gate asks for: `EditableKpi` (`design-system#38`) and `DragReorder`
      (`design-system#39`) were both already line items on design-system's
      `docs/adoption-plan.md`, derived from LotPlanner, and this app arrived at the same
      interaction semantics independently. Sequencing them is design-system's call, not
      this repo's.
    - **Five stay app-internal** pending a second consumer: `DirectionalPad`,
      `PresenceStack`, `CollapsibleDialog`, `ConnectionStatus`, `OverviewNavigator`.
      Registering early is the point of the gate — it stops the next agent rebuilding
      them.
    - **The app-side duty** is that all seven get built behind boundaries liftable into
      core without touching app state (#33). A candidate that must be rewritten to
      graduate was never registered in any useful sense.

KS-3. **This app consumes the design system's neutral reference tier only — no
    `data-brand`, no theme package, and no `ks-theme` repo.** It is a personal utility
    with no brand to express, and the neutral tier is exactly what core ships it for.
    - **Why not create `ks-theme`:** it would be a new repo to seed, an inventory row to
      maintain (OPS-35), a lookbook to publish, and a brand-values set with exactly one
      consumer — for an app that has no brand.
    - **Why not point at `fairground-theme`:** that would brand a personal Minecraft
      utility as fairGround company work, which the inventory's owner-prefix rule
      (`ks-` vs `fg-`) deliberately separates.
    - **Unexpected benefit:** `docs/consuming.md`'s verification pattern asks every
      consumer to check its work with `data-brand` off. Here that is the permanent
      state, so the neutral tier gets exercised continuously rather than in a one-off
      check.
    - **Scope note:** whether `ks-`-prefixed repos should *ever* get theme packages is an
      org-level question, not this repo's. Raised in `ops#42`.

KS-2. **The migration is a full React rewrite, not incremental token adoption.** Vite +
    React 18, every panel rebuilt on `@fairground-co/core` primitives, with the canvas
    and dithering engine re-hosted rather than rewritten.
    - **Why a rewrite was necessary at all:** `core` ships React primitives with
      `peerDependencies: react >=18`, and the app is 2,055 lines of vanilla DOM in one
      file with no build. The only bundler-free path is core's IIFE `core.global.js` —
      but that lives on GitHub Packages, which requires auth, so a `<script>` tag cannot
      fetch it and the package would have to be **vendored**. OPS-28 treats a vendored
      shared mechanism as a fork.
    - **Why not staged** (tokens first, React later): considered and rejected in favour
      of one migration. The cost is a long-lived branch with the app effectively frozen;
      the benefit is not paying for two passes over the same 1,590 lines of JS.
    - **The engine is not in scope.** Palette, dithering and the shopping list are pure
      computation and must cross unchanged — verified byte-identical against
      `examples/sunset-dither.png` (#15).

KS-1. **This repo adopts the fairGround `ops` governance substrate, and its decision log
    is prefixed `KS`.** GitHub holds the state — issues are tasks, the Project board is
    status, PRs are integration — and these files hold only the rules.
    - **`ops` → `AGENTS.md` is canonical org-wide and is deliberately NOT copied here.**
      A copy in every repo is a fork that drifts, and OPS-32 exists precisely because
      propagating a change to N copies is what does not happen. This repo's `AGENTS.md`
      carries only what is specific to `ks-mappainter`.
    - **`KS` had to be minted**, not assumed. OPS-29's registry enumerated `OPS`, `DS`,
      `LP`, `GG`, `TV` and reserved `NP`; a repo not named by that rule reasonably
      concludes the rule is not about it, which is how `gainground` and `lotmix` each
      built a colliding `D-n` log. Registration is `ops#42`.
    - **Two letters, not one.** The playbook's trap 7b records that a one-letter prefix
      can collide with a repo's own identifier grammar — `lotmix` phase parcels labelled
      `D-01`…`D-14` were data, and a blanket `D-n` pass would have renamed fourteen of
      the client's parcels. `git grep` confirms no `KS-<n>` token appears as data in this
      repo.
    - **Known gap at adoption:** this repo is public and `ops` is private, so it cannot
      consume the shared CI actions and has **no automated review gates** today (#46).
      The substrate is adopted as *rules* before it can be adopted as *mechanism*, and
      that ordering is deliberate — the alternative is vendoring, which OPS-28 forbids.
