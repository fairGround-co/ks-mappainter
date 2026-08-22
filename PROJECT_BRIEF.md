# Project brief — ks-mappainter (MC Map Painter)

## What it is

A browser tool that turns any image into a **Minecraft map-art build guide**. You load an
image, it dithers the image against the Minecraft map-colour palette, and it produces a
per-block build plan plus the navigation tools you need to actually execute the build in
survival mode.

Live at **https://fairground-co.github.io/ks-mappainter/**. MIT licensed, public repo.

## Who it is for

Kyle, and anyone who finds it. This is a **personal utility** — the `ks-` prefix in the
org's naming rule marks it as neither a fairGround product nor client work. That is not
incidental: it is the reason the app consumes the design system's neutral tier with no
brand identity of its own (`KS-3`).

It is a real tool with real users, not a toy. It is deployed, it has a live multi-user
collaboration layer, and people have uploaded images to it. Migration work must keep it
working.

## What it actually does

**Image → build guide.** Three dithering algorithms (Floyd–Steinberg, ordered 4×4,
nearest), sized in whole maps (1 map = 128×128 blocks, up to 32×32 maps), with
contain/cover/stretch fitting. `palette.json` carries the Minecraft map palette: each
colour's RGB, its placement tier (raised / flat / lowered), the block that produces it,
and alternatives.

**Block preferences.** Every map colour resolves to a *ranked* list of candidate blocks,
drag-reorderable, with exclusions — so the guide uses blocks you can actually get. The
top non-excluded block per colour wins.

**Survival-mode execution.** This is the half that makes it more than a dithering toy: a
zoomable pixel canvas (1–32×) with bounds-clamped panning, a column inspector showing the
exact block stack at any coordinate, real world coordinates (upper-left X/Z, editable
in place), arrow-key column stepping, a D-pad for chunk-scale movement, bookmarks, `/tp`
command generation with a settable Y level, and a minimap that doubles as a per-map
done/skip progress tracker.

**Materials planning.** A shopping list of blocks and counts for the whole build.

**Collaboration.** Shared workspaces on Firebase, GitHub sign-in, per-session presence
(so one account can collaborate with itself across tabs), peer cursors, a presence avatar
stack, and join/leave notifications. Guests get read-only access.

## Direction

The app works. The current programme is not about features — it is about **moving it onto
the fairGround platform** and fixing the architecture it accumulated while being built
fast and alone.

Three strands, tracked as seven epics on
[Project #7](https://github.com/users/fairGround-co/projects/7):

1. **Governance and build** — the `ops` substrate, conventional commits, real versioning,
   a Vite + React 18 build (epics A, B).
2. **Design system** — token contract adoption and a full React rewrite on
   `@fairground-co/core` primitives, plus feeding this app's genuinely novel UI back into
   the shared component set (epics C, D, E).
3. **Backend** — getting off the three stores the app fell into (git for images, RTDB
   because Firestore was misprovisioned, `localStorage` for profiles *and an OAuth
   token*) and onto Firestore + Storage (epics F, G).

## Constraints that shape the work

- **Keep it working.** It is deployed and in use. The dithering engine's output must stay
  byte-identical through the rewrite.
- **The engine is not the target.** Palette, dithering and materials logic are pure
  computation and correct. The UI layer and the persistence layer are what change.
- **It is public, which is currently load-bearing** — the image library is fetched
  unauthenticated from `raw.githubusercontent.com`. That also blocks the shared CI actions
  (#46). Both resolve when image blobs move to Storage (#40).
- **No brand.** Contract tokens and core's neutral tier only. If you are typing a hex,
  you are doing it wrong (`docs/consuming.md` invariant 2).

## Where the rules live

`AGENTS.md` in this repo, which points at **`fairGround-co/ops` → `AGENTS.md`** for the
org-wide operating rules and **`fairGround-co/design-system` → `docs/consuming.md`** for
design-system rules. `DECISIONS.md` here carries the `KS-n` log.
