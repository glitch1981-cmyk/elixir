# PERF screen family — source audit

## Scope

Audit of the existing PERF mode in `firmware/src/ui.c` and `firmware/src/ui_draw.c`. This is a source audit only. No parameter mapping, DSP, performance behavior, button assignment, persistence, or redraw code was changed.

## Navigation model

PERF is one mode (`M_PERF`) containing 30 pages, divided into four remembered sets:

| Set | Page range | Pages | Purpose |
|---|---:|---:|---|
| PERFORM | 0–9 | 10 | Live performance controls, roll/effects, density, stutter, rush, transpose, wear |
| SPELLS | 10–14 | 5 | Grimoire, cast, character, limits, motion |
| WANDER | 15–17 | 3 | Quest, pace, home |
| GLOBAL MOD | 18–29 | 12 | Four global LFOs (two pages each), macros (two pages), links (two pages) |

- `ARP` opens PERF from another mode. While already in PERF, each ARP press advances to the next set and restores that set's remembered page when page memory is enabled.
- `SELECT` changes pages only inside the current set.
- `SHIFT + SEQ` jumps directly to LINKS (page 28).
- `SHIFT + ARP` returns to the track's EUCLID pages.
- The title renderer shows the page title and a page counter relative to the current set, not the global 0–29 index.
- The four sets are therefore intentional navigation groups, not four separate modes.

## Navigation clarity update

The PERF title strip now makes the two navigation levels explicit without changing their behavior:

- The left chip reads `ARP 1/4` through `ARP 4/4`, identifying which remembered set the ARP button selects. Its width is derived from the rendered label width so the set number is not truncated.
- The right-side `PG` marker sits beside the existing within-set page count or dots. It identifies the page position without colliding with the physical `SEL` sound-group button; the SELECT encoder remains the page-navigation control.
- The existing page title remains between those indicators. The four-set page memory, page bounds, key meanings, parameter cards, and all button assignments remain unchanged.
- The change is confined to the existing 20-pixel title region and its existing partial-redraw signature; no body layout or DSP code is changed.

Verification complete on source commit `f93bb59dfb000b7878fc299b35b6399f8545a641`: GitHub Actions run #14 passed resource generation, `ui_test: ok (357 shots)`, and `render_test: ok`. Artifact `16621978727` was downloaded and inspected: all 357 PPM captures are 240 × 240; both test logs pass. All 13 PERF/PERFORM captures were reviewed. The `PG` marker is legible beside the page count on the tested PERFORM pages, with no visible overlap or truncation. This is host-side UI/render verification only, not a JieLi firmware build or physical-device test.

## Page and encoder map

The four bottom cards are populated by `P_PERF[page][4]` through the shared `page_params()` path. Card order is physical encoder order, left to right. Unused slots are `VP_NONE`; no encoder press is required.

| Page | Title | Encoder 1–4 |
|---:|---|---|
| 0 | PERFORM | BPM, ROLL, MORPH, MORPH KIT |
| 1 | PERFORM: MORE | DJ FILTER, REPEAT, SHUFFLE, TAPE |
| 2 | PERFORM: DENSITY | DENSITY, GHOST, BUILD, DENSITY VARIATION |
| 3 | PERFORM: STUTTER | STUTTER, SIZE, LENGTH, VARIATION |
| 4 | PERFORM: RUSH | RUSH, TOP, FILTER, GLIDE |
| 5 | PERFORM: RUSH SETUP | START, FREE, FLAM, PITCH |
| 6 | PERFORM: TRANSPOSE | TRANSPOSE, WHEN, HOLD, unused |
| 7 | PERFORM 2: WEAR | VOICE DECIMATION, MASTER DIRT AMOUNT, WEAR DECAY, WEAR SPEED |
| 8–9 | PERFORM 2: SETUP | Eight P2 setup parameters, four per page |
| 10–14 | SPELLS | Grimoire/cast/character/limits/motion parameter groups |
| 15–17 | WANDER | Quest/pace/home parameter groups |
| 18–25 | GLOBAL LFO 1–4 | Each LFO has two pages: destination/depth/sync/retrigger, then rate/mode/wave/phase |
| 26–27 | MACROS | Four macro values, then macro select/target/min/max |
| 28–29 | LINKS | Link select/start/amount/depth, then when/target/effect/window |

The actual parameter IDs and value semantics remain in `P_PERF`, the parameter accessors, and the existing spell/wander modules. The table above is a navigation aid, not a replacement mapping.

## Rendering and feedback

- The PERFORM body has its own live 16-key grid for seven track roll/drill controls and performance-effect keys. It also displays the active DJ filter position, tape progress, active LFO motion, stutter activity, morph-kit state, and density state where applicable.
- SPELLS and WANDER use their own contextual body renderers and key/LED semantics; they are not ordinary parameter pages.
- LINKS uses a dedicated visual editor: eight selectable links and a readable sentence describing the selected relationship.
- Global LFO pages show all four LFO output bars, with the current LFO identified.
- Four parameter cards are still drawn independently. Their signatures include parameter identity/value, active encoder, lock state, and dynamic labels. PERF page changes force the relevant screen update.
- The performance body signature includes live performance state and the page-specific LFO, density, stutter, and morph dependencies. The audit found no source-grounded reason to alter the redraw model in this pass.

## UX findings

The underlying navigation is consistent once its rules are known, but it is not self-explanatory:
1. Thirty pages share one PERF mode, while the four sets have different purposes and different white/black-key meanings.
2. ARP changes the set; SELECT changes the page. That distinction is only apparent after learning the button behavior.
3. The page counter resets within each set, so it does not communicate the overall four-set structure by itself.
4. The four cards remain parameter controls, but several pages are action-oriented or use dedicated key-grid interactions. The user must distinguish encoder editing from live key performance.

This is a discoverability/organization problem, not evidence that the underlying parameter mappings are incorrect. The next UI pass should make the current set and its navigation context easier to recognize without changing ARP, SELECT, SHIFT+SEQ, SHIFT+ARP, key meanings, or encoder mappings. Any visual set indicator must fit the existing 240 × 240 layout and preserve header/status information and partial redraw.

## Constraints retained

- Do not simplify or remove PERF features, including SPELLS, WANDER, LFOs, macros, LINKS, live effects, or performance key behavior.
- Do not repurpose buttons or change key meanings.
- Four encoders rotate only; no encoder-press interaction.
- Do not change DSP, parameter IDs, ranges, storage, or automation.
- Keep independent redraw regions and the four-card parameter strip.
- No firmware compilation or physical-device verification was performed as part of this audit.


## Page-marker wording clarification

The compact right-side title marker is `PG`, not `SEL`. The physical panel has a separate `SEL` button for the SOUND filter group, while the rotary `SELECT` encoder moves between pages. The display now uses `PG` to identify the page counter without suggesting that the `SEL` button changes PERF pages. No control assignment or navigation behavior changes.
