# `device live` canvas — native-fidelity pass (tiles, paths, drag, add/swap)

**Status:** APPROVED (owner, 2026-12-06) — build authorized, **Approach B (one pass)**.
**Date:** 2026-12-04
**Owner:** mike
**Builds on:** [`2026-11-25-stadium-layout-parity-design.md`](2026-11-25-stadium-layout-parity-design.md)
(APPROVED — the four-pane shell + horizontal canvas this refines). This doc does
**not** reopen that epic's shape; it closes the gap between what shipped (plugin
5.51.0 / engine 0.106.0) and "reads like Stadium." Lands in **helixgen-core**
(`src/helixgen/liveedit/page.html` + inlined CSS); companion plugin pin/doc bump.
Reference: Line 6 **Helix Stadium Edit** app + the signal-path manual page.

## Intent & why

The four-pane Stadium shell shipped, but the **signal-flow canvas inside it does
not read as native**. The owner, moving between the real Stadium app and
helixgen, hits four jarring differences. Goal: make the canvas present **very
close to identical** to native, so muscle memory carries over — keeping the one
agreed divergence (knobs) and helixgen's library browser.

"Identical" = **layout / interaction parity, not pixel / trade-dress parity**:
match arrangement, tile shape, and interactions; do **not** copy Line 6's
artwork, icons, or exact colors (carried over from the parent spec).

## The gap (shipped vs. Stadium)

| # | Zone | Stadium Edit | helixgen today (5.51.0) | Kind |
|---|------|--------------|-------------------------|------|
| 1 | Block tiles | Small, **icon-only**, fixed-width, color-coded; name/params appear in the editor when selected | Wide **full-text pills** — the block name flex-stretches to fill the lane (`.ti-nm{flex:1}`), so each tile is ~hundreds of px | fidelity |
| 2 | Parallel paths | Path A upper lane / Path B lower lane, stacked **tightly** between a Split and a Merge | Paths spread far apart with a "Path 2 · Second Row" label | fidelity |
| 3 | Reorder | Drag a block left/right to reposition | **Broken** (shipped in `helixgen-81v.16`, since regressed) | bug |
| 4 | Add / swap | Tap an empty slot → model list; tap a block → editor (swap there) | Side "Add or swap a block" pane | interaction fidelity |

The **right block-editor sidebar placement** is already correct per the parent
spec (`#focus` is the right grid column) — no change, listed only to confirm it
stays.

## Goals

- Blocks render as **compact, fixed-width, icon-only, color-coded tiles** in a
  tight horizontal row — native tile shape. The block's name/model shows in the
  **right editor sidebar** on selection, not stretched across the tile.
- Parallel paths stack **A-over-B tightly** between Split and Merge — no
  wide gaps, no "second row" label; the branch reads as one split/merge unit.
- **Drag-to-reorder works again** (left/right within a path), landing the move
  on the device via the existing `move_block` endpoint.
- **Add/swap matches native**: tap an empty slot → model browser targets that
  slot; tap a block → right editor opens for it, with swap available there.
- Preserve everything that works: live-write-on-change, follow-the-device,
  undo/redo, snapshots bar, device-native Save, adjective knob-search, and the
  helixgen library browser.

## Divergences from Stadium (unchanged owner calls)

- **Knobs, not bars.** The editor sidebar renders helixgen's rotary **knobs**,
  not Stadium's horizontal slider bars. (Owner, 2026-11-25; reaffirmed
  2026-12-04.)
- **Library stays.** helixgen's tone/IR **library browser** is helixgen-only;
  keep it.

## Non-goals / anti-goals

- Pixel / trade-dress parity; reproducing Line 6 artwork, icons, or exact colors.
- New **structural** editing beyond today's ops — this is not the full
  topology-synthesis editor (that's the separate, engine-blocked
  `2026-11-21-signalflow-editor-parity` track). Add/swap/move/remove/split use
  the **existing** endpoints only; **no new engine behavior**.
- New deep Focus-View editors beyond what the block editor renders today.
- A framework or build step. Stays one vanilla-JS file, full-re-render.
- "Identical but slower": the compact canvas must not make a quick three-block
  tweak worse than today.

## Constraints

- **One file**, `src/helixgen/liveedit/page.html` (~3k lines), vanilla JS, no
  deps, **full-re-render** (`render()` with active-element/focus preservation).
- **Reuse, don't rebuild.** `blockEl(b)`, the model catalog, knob widgets, and
  the drawer all exist — this reshapes tile CSS/markup and the path layout, and
  restores the drag handler. Structural ops unchanged.
- Live-write / follow-device / undo / snapshots / Save / adjective-search
  contracts unchanged. This is a view/interaction change; the written preset is
  unaffected and must round-trip cleanly.
- Degrade gracefully below the four-pane breakpoint (parent spec's narrow mode).

## Approaches

- **B — One comprehensive canvas pass (CHOSEN — owner, 2026-12-04).** Redo all
  four — compact icon tiles, tight A/B stacking, drag-reorder fix, native
  add/swap — as a single coordinated canvas rebuild in one core PR. The owner
  wants the canvas to land native in one go rather than read half-converted
  across three releases. Truest parity soonest; one review, one HW pass, one
  release. Cost: larger PR re-validating the whole device-write path at once —
  mitigated by the constraints below (existing endpoints only, no engine change,
  clean preset round-trip) and a thorough adversarial review + HW smoke before
  merge.
- **A — Incremental, staged (rejected by owner).** One concern per PR + release.
  Lower per-PR risk but leaves the canvas looking half-native between releases;
  the owner explicitly chose the single pass over this.

## Build (single pass)

All four land together in one helixgen-core PR; **no partial-canvas release**.
The work, as one coordinated change to the canvas render + tile CSS/markup:

- **Compact icon tiles.** Reshape `.tile` to a fixed-width, icon-only,
  color-coded tile (drop the flex-stretch name; the name/model moves to the
  right editor sidebar on select).
- **Tight A/B stacking.** Collapse the spread/"second row" layout into native
  A-over-B lanes between one Split and one Merge; redraw branch connectors for
  the compact lanes.
- **Drag-reorder fix.** Restore left/right reorder within a path, landing on the
  device via the existing `move_block` endpoint (root-cause the regression, fix
  once at the shared handler).
- **Native add/swap.** Tap empty slot → model browser targets that slot; tap
  block → right editor sidebar (swap there). Reuse existing add/swap endpoints;
  retire or fold the side "Add or swap" pane.

→ one core release; plugin pin + skill-doc bump follows it.

## What's left to the builder

- Exact tile dimensions, icon glyph set (helixgen's own, not Line 6's), and
  per-category color mapping.
- Root-cause of the drag-reorder regression (grep every caller of the move
  path; fix once at the shared handler, not per-tile).
- Compact branch/connector geometry for stacked A/B lanes; long-chain
  horizontal scroll.
- Exact empty-slot hit target and how the model browser binds to the tapped slot.
- Where the selected block's name/model string renders in the editor sidebar.

## Acceptance

- Tiles are compact icon-only color-coded, one tight row per path; A/B stack
  tightly between Split/Merge; drag-reorder works and lands on the device; tap
  empty → model browser for that slot; tap block → editor sidebar; knobs (not
  bars) in the sidebar; library browser intact.
- Live-write, follow-device, undo/redo, snapshots, Save, adjective-search all
  still work; the preset round-trips cleanly (view change only).
- Each stage ships as a core release, HW-smoke-validated on the owner's XL; the
  plugin pin + skill docs bump after each core release.
