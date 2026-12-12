# GEN screen family — source audit

## Scope

Audit of the generator-related pages in `firmware/src/ui.c`, `firmware/src/ui_draw.c`, and `firmware/src/seq.c`. The generator engine and its parameter meanings are preserved. This pass makes one title-only UI clarification; it does not change generator algorithms, values, storage, or button behavior.

## Where GEN lives

The generator is not a separate mode. It is page 2 of the nine-page track sequencer family in `M_EUCLID`:

| Page | Existing title | Purpose |
|---:|---|---|
| 1 | TRACK | Track length, clock, direction, scale follow |
| 2 | GENERATOR | Select generator and edit its contextual parameters |
| 3 | ACTION | Choose an action and confirm it with OCT+ |
| 4–5 | MELODY (1/2), (2/2) | Melody generation and loop controls |
| 6 | SCALE | Pattern root/scale, track follow, transpose base |
| 7 | GROOVE | Groove, amount, humanize, track follow |
| 8 | BOUNCE | Bounce start and pitch |
| 9 | TIME STRETCH | Track time stretch and realign |

The four encoder cards are left-to-right physical encoder order. The page uses `P_EUCLID` and the shared `page_params()` path. The card renderer includes the active generator ID in each card signature, so contextual labels and values are redrawn when the generator changes.

## Generator choices and engine semantics

The UI order is deliberately not the stored enum order. `GEN_ORDER` preserves existing project IDs while presenting the user-facing sequence:

1. OFF — play the track as written.
2. EUCLID — generate and write evenly distributed hits over the selected length, with rotation. This is not a live generator.
3. MUTATE — on each loop, probabilistically flip or move steps and allow lock drift; Freeze stops mutation.
4. TURING — shift-register pattern generator, with register length, lock/probability behavior, and density.
5. CELLULAR — cellular automaton; Rule selects the 0–255 rule and Freeze stops evolution.
6. GRIDS — Mutable Instruments Grids-style map generator; Part selects BD/SD/HH, with Density and Accent.

The underlying enum order in `seq.c` is OFF, MUTATE, TURING, CA, GRIDS, EUCLID. Do not reorder or renumber stored generator IDs.

## Contextual encoder cards

- OFF: Generator selector, two intentionally empty slots, and NUDGE in encoder 4. NUDGE temporarily rotates the track's steps. OCT+ keeps it; leaving the generator page, changing track/pattern, or enabling a generator restores the original arrangement if it was not kept.
- EUCLID: Generator selector, Length, Hits/Steps, Rotation. The UI substitutes the legacy Euclid fields `PAR_EUKLID_LENGTH`, `PAR_EUKLID_STEPS`, and `PAR_EUKLID_ROTATION`; it does not expose the generic generator slots for this type.
- MUTATE: Generator selector, Amount, unavailable slot, Freeze.
- TURING: Generator selector, register Length, Lock, Density.
- CELLULAR: Generator selector, Rule, unavailable slot, Freeze.
- GRIDS: Generator selector, Part, Density, Accent.

Unavailable slots remain unavailable; they must not be presented as editable parameters. The parameter names, min/max values, formatting, and storage are all resolved dynamically from the selected generator.

## ACTION page

The ACTION page is contextual:
- EUCLID exposes the second pulse: Hits 2, Rotate 2, and Join operation (OR, XOR, AND, SUB).
- GRIDS exposes the map controls: Map X, Map Y, Chaos.
- Other generator/melody states expose the applicable actions from `gen_acts()`: DICE (Euclid only), COMMIT (when a live generator or melody exists), UNDO, and RESET (when live generation/melody exists).

The selected action is shown in the title as `PRESS OCT+ TO …`; OCT+ executes it and reports the result. Do not turn action selection into an encoder press or silently execute destructive actions on selection.

## Visual and redraw behavior

- The GENERATOR page intentionally retains the step grid as the main body; the grid is the clearest representation of the track being generated. There is no separate generator graph in the current renderer.
- Changing the generator opens a temporary explanatory panel with its name and description. The four cards remain independently rendered below.
- Card signatures include the current generator ID and the dynamic parameter name/value, so cards refresh when their meaning changes.
- The generator explanatory panel is a body-region redraw; normal page/card redraw remains partial.
- The dedicated track visualizers belong to GROOVE, BOUNCE, MELODY, and SCALE. They are not generator visualizers and should not be replaced by a generic graph.

## UI clarity change

The old page title was always `GENERATOR`, even when the generator was OFF and the fourth encoder was actually NUDGE. It also did not identify which generator's contextual controls were currently displayed.

Updated only the title:
- OFF: `GEN OFF: NUDGE`
- Other types: `GEN: EUCLID`, `GEN: MUTATE`, `GEN: TURING`, `GEN: CELLULAR`, `GEN: GRIDS`

The existing page counter remains unchanged. The title redraw signature already hashes the rendered title text, so changing generator type invalidates only the title region. No new redraw dependency or full-screen redraw is required.

## Constraints retained

- Preserve all six generator choices and their existing display order.
- Preserve stored enum values and all parameter mappings/ranges.
- Preserve NUDGE rollback/keep semantics and OCT+ confirmation.
- Preserve ACTION page contextual controls and OCT+ execution.
- Preserve the step grid and existing partial redraw architecture.
- Do not change DSP/sequencing algorithms, automation, locks, presets, or persistence.
- Four encoders rotate only; no encoder-press behavior.
- No firmware compilation or physical-device verification was performed as part of this audit.
