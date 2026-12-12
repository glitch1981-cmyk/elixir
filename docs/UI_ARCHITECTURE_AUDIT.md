# UI Architecture Audit — Clean Elixir Baseline

Baseline: `main` at `e58a672d8c6dbde8c0fe045ea5236f81b97a30cd`  
Audit date: 2026-12-12  
Scope: source inspection only; no firmware behavior changed.

## Files verified on the clean baseline

| File | Lines | Blob SHA | Responsibility |
|---|---:|---|---|
| `firmware/src/ui.c` | 4,606 | `82a0ca070869fa7f7e6357013dc255775ab67542` | UI state machine, modes/pages, physical control events, parameter editing, dialogs and LEDs |
| `firmware/src/ui_draw.c` | 3,695 | `99f9560fb52a0028f80ea64b5face72d042a7632` | 240x240 screen composition, grid, sound pages, cards and partial redraw |
| `firmware/src/panel.c` | 36 | `e715f54ffb67b7d36ce1b39b7a1751d7597d2eb3` | Logical labels mapped to measured matrix button/encoder IDs |
| `firmware/src/gfx.c` | 864 | `90f309494bd0c67ce4462d4ec610cc3913f89cdf` | Small-canvas drawing primitives and text rendering |
| `tests/ci_tests.sh` | 19 | `fe01d89c1df118d3db89b1eb8bea1f6602752c40` | Host UI test, render test, remote parameter and documentation checks |

## Confirmed architecture

### 1. UI modes and navigation

The UI declares 14 modes in `ui.c`: HOME, PATTERN, SONG, SOUND, STEP, PERF, EUCLID, FX, MIXER, CONFIG, SAVE, LOAD, RECOPT and KEYS.

Sound editing is not a fixed flat menu. It declares 17 section identifiers and a maximum of 34 section/half-page slots. The actual list is dynamic through `sound_pages()`; available sections depend on the selected track/voice and section usage.

Navigation state is distributed across a single static UI state object. It includes current mode, track, bar, section, half-page and page; per-mode page memory; per-section sound-page memory; performance-set page memory; held/latching modifiers; tap-versus-hold state; browser and save/load state; and dialog/recording state.

Relevant locations:
- mode/page count: `ui.c:390`, implementation at `ui.c:703`
- dynamic sound-page list: `ui.c:416`
- encoder handling: `ui.c:2576`
- white-key handling: `ui.c:3429`
- black-key handling: `ui.c:3601`
- button handling: `ui.c:3780`, release handling at `ui.c:4162`
- input polling: `ui.c:4209`
- LED output: `ui.c:4384`

### 2. Physical control boundary

`panel.c` is a compact hardware mapping layer. It maps logical button labels to measured matrix IDs and logical encoder roles to hardware encoder channels, with direction correction. The default mapping includes SELECT, ALGORITHM, PRESET and four parameter knobs.

The UI audit must distinguish:
- logical navigation behavior in `ui.c`;
- physical hardware mapping in `panel.c`;
- raw FM-1 input acquisition.

No physical IDs, encoder channels, direction values or input polling cadence are to be changed as part of a navigation-only improvement.

### 3. Display/rendering

`ui_draw.c` documents a 240x240 display split into:
- header: y=0..23;
- title: y=24..43;
- body: y=44..171;
- four knob cards: y=172..239.

The renderer uses region signatures to avoid redrawing unchanged regions. Grid rendering and its 16 columns are tracked separately so playhead movement can redraw only affected columns. The sound-page renderer and sound visualisation are separate paths.

Relevant locations:
- grid: `ui_draw.c:517`
- sound browser: `ui_draw.c:613`
- sound page: `ui_draw.c:2003`
- sound strip: `ui_draw.c:2008`
- body composition: `ui_draw.c:2106`
- parameter cards: `ui_draw.c:3559`
- top-level draw: `ui_draw.c:3574`

### 4. Existing host validation

`tests/ci_tests.sh` compiles and runs:
1. `tests/ui_test.c` — panel-driven UI and feature behavior;
2. `tests/render_test.c` — bit-exact render checks;
3. `tools/remote_params.py` — remote parameter map validation;
4. `tools/remote_docs.py --check` — manual/cheat-sheet consistency.

This is the existing validation contract to preserve. A UI change must be accompanied by focused UI assertions and render checks where visible output changes.

## First-pass findings and constraints

1. The UI is a stateful control system, not merely a collection of screens. Several controls have context-sensitive tap/hold, modifier, latch and release semantics.
2. The number and order of pages can be dynamic. A visual/menu reorganization must use the existing page model rather than assume a fixed page count.
3. Virtual parameters (`VP_*`) are part of the UI contract and can represent actions or side effects, not only stored sound values. They must not be reordered or repurposed casually.
4. The panel mapping is already isolated in `panel.c`; navigation improvements should normally stay above this boundary.
5. Rendering is optimized around partial updates. Redrawing the full screen or increasing framebuffer use is not an acceptable default solution.
6. The existing UI and render tests are substantial regression barriers and should be inspected before any implementation proposal.

## Not yet concluded

This is a structural first pass, not a complete UX evaluation. It does not yet establish:
- which navigation paths are confusing or redundant in actual use;
- whether every mode/page is reachable and exits consistently;
- whether labels and hints accurately describe all tap/hold combinations;
- whether page ordering is optimal across tracks and voice models;
- whether the UI test suite covers all critical navigation paths.

## Next audit steps

1. Map every mode's page groups and transitions, including SELECT/ALGORITHM/PRESET behavior.
2. Trace modifier precedence and press/release semantics for SHIFT, COPY/CLEAR, GLO, SAVE, PLAY and REC.
3. Compare visible labels/hints in `ui_draw.c` with the actual handlers in `ui.c`.
4. Inspect the relevant UI tests before identifying gaps.
5. Produce a prioritized, evidence-backed navigation improvement plan. Do not change source until that plan is reviewed.
