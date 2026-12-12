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


## Navigation interaction audit — pass 2

### SELECT encoder behavior

SELECT is context-sensitive; it is not a universal page-only encoder.

Priority in `ui_input()` is:
1. CLEAR selector (bounded by the current mode's clear options; step-lock clearing is skipped outside STEP);
2. kit browser selection;
3. sound browser selection;
4. SAVE/LOAD slot or name-position selection;
5. SOUND page traversal (optionally restricted to the currently selected sound-button group when `kset.sbtn` is enabled);
6. HOME/RECOPT bar selection;
7. PATTERN bank selection;
8. PERF page selection within the active PERF set;
9. ordinary mode page traversal.

This means any proposed “simpler SELECT navigation” must preserve the higher-priority modal contexts and the non-page roles above. A global rotary page shortcut would conflict with existing functions.

### ALGORITHM encoder behavior

ALGORITHM changes the selected track by one track per encoder detent, clamped to the valid track range. It is handled separately from SELECT and is ignored while a blocking dialog is active. It is therefore a track selector, not a mode/page selector.

### PRESET encoder behavior

PRESET has three major contexts:
- SAVE/LOAD: changes the selected slot;
- SOUND or KEYS, when the kit browser is not open: changes the selected sound in the sound browser;
- other modes: opens the kit browser at its remembered/current starting entry, then moves through the browser list on subsequent turns.

The kit browser list combines slots, library kits and factory kits. Its order can be configured; empty library entries are skipped. The browser also closes after an inactivity timeout without loading anything.

### Button navigation and modifiers

- FX opens FX.
- EDIT opens the model/sound pages; ENV, filter (SCL) and LFO open their respective sound-section groups.
- SEQ alternates between track/generator pages and step-edit pages, using remembered mode state when page memory is enabled. SHIFT+SEQ opens PERF's LINKS page.
- ARP opens PERF and, while already in PERF, cycles its four sets (PERFORM, SPELLS, WANDER, GLOBAL MOD). SHIFT+ARP returns to the track/generator pages.
- HOME cycles HOME → PATTERN → HOME, while PATTERN opens LOAD; LOAD can lead to SONG. SHIFT+HOME performs PERF RESET.
- GLO opens MIXER/CONFIG with additional page-memory and hold-to-return behavior; SHIFT+GLO solos the selected track.
- SAVE toggles SAVE/LOAD context or opens the default KIT/MORPH save path; SHIFT+SAVE opens LOAD.
- PLAY/REC remain transport controls, with SHIFT variants for song-start playback and recording options.
- OCT- is SHIFT; OCT+ is COPY, with SHIFT+OCT+ entering CLEAR or invoking page-specific actions. Their behavior is highly context-dependent.

### Important interaction risk

The button handlers contain many mode-specific actions, confirmation dialogs, and transport exceptions. The UI processes button press/release edges, then note-key edges, then encoder input. Any navigation change must be tested against both press and release behavior, including held modifiers and simultaneous transport input.

### Test harness capabilities confirmed

The UI host test simulates panel buttons, note keys, encoder turns and elapsed milliseconds; it can capture 240x240 PPM screenshots. It includes helpers for reaching modes, sound sections, PERF pages and sequencer pages. This is a useful foundation for adding focused navigation regression tests without changing firmware timing.

### Pass-2 conclusion

The physical controls already have a clear division of responsibility:
- ALGORITHM = track selection;
- SELECT = context-aware page/list/bank/bar/clear navigation;
- PRESET = sound/kit browser or save/load slot selection;
- four right-side encoders = current page's four parameter cards.

The main complexity is not the number of controls but the number of contextual exceptions and overlapping modifier meanings. The next useful step is to compare the on-screen hints and labels against these actual behaviors, then identify only concrete mismatches or unnecessarily hidden transitions. No source changes are justified by this pass alone.

## Visible-control hint audit — pass 3

### Confirmed mismatch: MIXER / CONFIG track-key hint

Evidence in the clean main source:

- firmware/src/ui_draw.c, draw_shift_legend(): the legend's default first pair is VOICE / mute. When the current mode is MIXER or CONFIG, the code changes the description to solo, producing VOICE / solo.
- firmware/src/ui.c, black_down(): in MIXER or CONFIG, an ordinary track-key press toggles that track's mute bit (sq.muted). Only while SHIFT/OCT- is held does the same track key call solo_key().
- firmware/src/ui.c, button_down(): SHIFT/OCT- is the modifier state used by that path.

Therefore the displayed MIXER/CONFIG hint VOICE — solo is incomplete and misleading: it describes only the modified action while omitting the default MUTE action and the OCT- modifier required for SOLO.

Classification: **display/help-text defect; no evidence of a control-handler defect**.

Safe correction candidate for a later approved UI change: retain VOICE — mute and add an explicit OCT- + VOICE — solo hint, subject to available screen space and consistency with the existing legend layout. Do not alter black_down(), mute state, solo state or modifier handling to fix this mismatch.

### Test coverage observation

The host UI test explicitly verifies the behavior at tests/ui_test.c:12852-12865: track keys toggle mute in MIXER and CONFIG, and OCT- + track key toggles solo without changing mute state. It also captures the glo-mutes screenshot. However, these assertions verify handler behavior, not whether the visible help text accurately describes it; no direct semantic assertion for the VOICE / mute / solo legend was found in the inspected test path. A focused regression test should verify the MIXER/CONFIG hint content (or a stable rendered-region signature/pixel expectation) alongside the existing behavioral checks if this correction is approved.

### Pass-3 conclusion

At least one concrete hint mismatch is confirmed. This is sufficient to justify a narrowly scoped documentation/UI-label fix in a future change, but not a broader navigation rewrite. Continue checking other mode-specific hints before proposing implementation. No firmware source or runtime behavior has been changed.


### Resume checkpoint — 2026-12-12

Audit is complete through pass 3. The next task is the remaining mode-by-mode comparison of visible hints, labels and encoder legends in `ui_draw.c` against actual input handling in `ui.c` and existing assertions in `tests/ui_test.c` / `tests/render_test.c`.

The MIXER/CONFIG VOICE hint mismatch above is the first confirmed issue. Do not implement its proposed correction yet; continue the audit first. No source files have been modified. Resume from this point on `main` when the user says “Гит”.


## User-confirmed design boundary — cosmetic UI improvement only

The user confirmed the intended direction:

- Make the interface easier to understand and navigate without removing or changing any existing capability.
- Reuse the graphics system already present in the firmware: existing drawing primitives, rendering routines, display geometry, parameter cards, visual components and partial-redraw approach.
- Improve only presentation and usability: naming, hints, menu/page organization, visual hierarchy and consistency.
- Preserve all modes, functions, parameter meanings, control mappings, button/encoder actions and their behavior.
- Do not modify DSP, sequencer, MIDI, storage or project formats, USB, OTA, bootloader, BSP, physical input/display mapping, timing or scheduling.
- Do not introduce a new graphics framework, expand the framebuffer, or replace the current renderer.
- Complete the audit and present a prioritized, evidence-backed cosmetic-change plan before editing firmware source.
- After approval, implement in small Git steps and validate with the existing UI and render tests plus focused regression assertions.

This is a scope constraint for the entire UI effort, not permission to start changing source immediately.


## Hint audit re-check — pass 4

### Re-evaluation of the MIXER / CONFIG VOICE legend

The earlier pass-3 note classified `VOICE / solo` as an incomplete hint because the ordinary, unmodified track-key action is MUTE. A deeper check of the rendering condition changes that conclusion:

- `draw_shift_legend()` is not the normal idle legend. `draw_body()` selects it only through `shift_menu()`.
- `shift_menu()` is true while OCT-/SHIFT is held (except PERF, PATTERN and live-key contexts).
- In MIXER/CONFIG, `black_down()` explicitly maps an ordinary track-key press to MUTE and a SHIFT-held track-key press to SOLO.
- Therefore, while the shift legend is on screen, `VOICE / solo` describes the action currently available and is not itself a confirmed incorrect hint.
- The earlier suggestion to replace it with `VOICE / mute` plus another SOLO line is withdrawn. It would risk making the modifier overlay less accurate.

**Revised classification:** not a confirmed defect. The normal, non-shift MIXER/CONFIG screen should still be checked for a visible MUTE hint, but no evidence has yet been collected that it displays a contradictory label. Keep this item open only for that separate normal-state check.

### Test-suite clarification

The inspected `tests/render_test.c` includes `engine_host.h` and exercises audio rendering, levels, voices, effects and USB stems; it is not the UI framebuffer/render regression test. `tests/ui_test.c` drives the UI through the web emulator, captures 240x240 framebuffer screenshots as PPM files, and contains behavioral assertions. UI visual changes must therefore be checked through the UI test's screenshot output and focused assertions; do not describe `render_test.c` as a bit-exact UI render test.

### Existing presentation assets confirmed

The current renderer already provides reusable UI building blocks: region-based redraw signatures, text fitting/wrapping, rounded rectangles, chips, dividers, compact parameter cards with value gauges, track-colour coding, page-group crumbs with dots, contextual help rows, list rows, and mode-specific diagrams/visualizations. Cosmetic improvements should compose and clarify these existing elements rather than introduce a parallel graphics system.

No source files changed during this pass.


### Confirmed discoverability gap: MUTE in the normal MIXER view

Evidence:
- In `ui.c`, `black_down()` maps an ordinary track-key press in MIXER/CONFIG to toggling that track's mute bit; OCT- held maps the same key to SOLO.
- `ui_draw.c:draw_mixer()` draws four parameter bars and their labels, but no ordinary-state instruction that track keys toggle MUTE.
- `draw_title()` shows the mode/page title and page dots; it does not add a MUTE instruction.
- `draw_shift_legend()` appears only while `shift_menu()` is active. Its MIXER/CONFIG `VOICE / solo` line is therefore correct for the modifier-held state, but it does not teach the normal MUTE action before the user holds OCT-.
- The grid's track labels show mute/solo state visually (muted labels are dimmed/struck; solo has a marker), but these are state indicators rather than an instruction for the track-key action.

**Classification:** confirmed discoverability/usability gap, not a functional defect. The handler behavior is already tested in `tests/ui_test.c`; the missing part is a clear normal-state instruction.

**Cosmetic-only candidate for the later plan:** add a compact MUTE hint in the normal MIXER/CONFIG context using existing text/help primitives and available screen space. Keep the OCT- overlay's SOLO wording and all handlers unchanged. Decide exact placement only after the full mode-by-mode hint audit.


## Hint and label audit — pass 5

### Areas cross-checked against input handlers

- **PATTERN:** the three visible actions (COPY, PASTE, DELETE) match the OCT+/OCT- modifier paths and the pattern-page handlers. Delete opens a confirmation prompt; the prompt correctly distinguishes OCT+ confirm and OCT- keep. No mismatch found.
- **SONG:** the body shows editable pattern rows and the current row/play position. White-key input writes the selected pattern into the current song row and advances the row; no misleading action hint was found in the inspected screen.
- **SAVE/LOAD:** slot selection, naming controls, OCT+ save/load and OCT- + OCT+ delete labels match the corresponding input paths. Project handling has its own project confirmation flow. No mismatch found in the inspected paths.
- **KEYS:** the normal keyboard and scale-fold views label octave/accent, track selection and grid access; these correspond to key_play, keys_fold and modifier paths. REC's note-recording message is conditional on recording while transport runs. No confirmed mismatch found.
- **PERF:** the visible lower-line hints are state-dependent. The fallback `BLACK: MUTE / BAR KEYS: REPEAT` is used only when no special PERF subpage (DENSITY, STUTTER, LFO, MORPH, etc.) overrides it; the black-key handler toggles mute in that ordinary PERF context, and bar-key repeat is displayed alongside the repeat setting. Latch hints appear only while SHIFT is held. No confirmed mismatch found.
- **CONFIG:** help pages are explanatory descriptions of their corresponding configuration groups; the inspected MIDI, USB mix, remote, morph and button/kit descriptions are consistent with the labels and relevant state. No confirmed mismatch found in this pass.
- **SOUND and FX:** both use existing group crumbs and page dots to show location within the page families; SOUND also retains its step strip, and FX draws the existing page-specific visualizations. These are navigation cues rather than action instructions. Their structural consistency remains part of the broader visual hierarchy review.

### Current evidence-backed finding list

1. Normal MIXER/CONFIG screens do not visibly teach that track keys toggle MUTE. The OCT- overlay correctly teaches SOLO while held. This remains the only confirmed discoverability gap from the hint passes so far.
2. No additional incorrect action labels were confirmed in PATTERN, SONG, SAVE/LOAD, KEYS, PERF or the inspected CONFIG help pages.

### Existing graphics to reuse

The current firmware already has compact text/help rows, theme-coloured terms, rounded cards, dividers, page dots, group crumbs, value bars, track-colour markers, state indicators and mode-specific diagrams. The eventual proposal should use these existing pieces and preserve the renderer's region invalidation/partial redraw behavior.

This pass is a source-and-handler audit only. No firmware source, mappings or runtime behavior changed.



## Navigation and page-structure audit — pass 6

### HOME
- HOME is presented as the PATTERN page: the title is "PATTERN", its four parameter controls are BPM, SHUFFLE, TRACK LENGTH and TRACK VOLUME, and its body uses the pattern grid.
- HOME/PATTERN navigation is intentionally short: HOME button cycles HOME to PATTERN and back; from PATTERN the same button opens LOAD. This is a context-dependent transition and should be represented clearly in any future navigation guide.
- No source or handler changes proposed.

### STEP
- STEP has four pages: STEP, TRIG, RATCHET and LOCKS.
- The first three retain the step grid as the main body; LOCKS replaces it with a dedicated lock list.
- The title includes the selected step number, so page context and step context are both visible.
- The four knob groups are materially different: note/length/volume/shift; probability/condition/flam; ratchet count/shape/rate/fade; lock row/parameter/value.
- Track-key/grid interaction is context-sensitive: selecting a different step selects it; pressing the selected step toggles it. This distinction is important for any future explanatory hint.
- No confirmed functional or label mismatch in the inspected STEP paths.

### EUCLID / track sequencing pages
- Nine pages are ordered TRACK, GENERATOR, ACTION, MELODY (1/2), MELODY (2/2), SCALE, GROOVE, BOUNCE and TIME STRETCH.
- The normal body is the grid. GROOVE, BOUNCE, both MELODY pages and SCALE switch to dedicated visualizations; generator-pop and ACTION can also replace the ordinary page body contextually.
- Parameter availability changes with generator type. EUCLID exposes its length/steps/rotation controls; GEN OFF exposes NUDGE; GRIDS and EUCLID add their own ACTION-page controls.
- ACTION's title changes to explain the pending OCT+ action (DICE, COMMIT, UNDO or RESET), and special labels distinguish GRIDS MAP and EUCLID 2. These are deliberate contextual labels, not static page names.
- This page family has the highest context sensitivity reviewed so far. A future UI guide should distinguish the stable page order from conditional controls and body views.
- No confirmed misleading label found in the inspected paths.

### SOUND and FX structure
- SOUND pages are generated dynamically per selected track and model/voice. The page list follows a fixed section order but omits empty or unheard sections; some sections can have two halves. The title shows the section and, where needed, its half-page number. This is functional, but page positions are not globally fixed across tracks.
- SOUND draws its visualization, section crumbs and step strip as separate regions. This gives useful context, though the dynamic page count can make navigation feel different after changing tracks.
- FX pages are also dynamic. The FX type may add/remove the type-specific parameter page; delay type changes the visible delay pages; TAPE/GRAIN variants add contextual pages; RING adds a second master-filter page. The page order ends with ROUTING followed by FX SEND, DELAY SEND and REVERB SEND groups.
- FX titles distinguish split pages and special variants (including GRAIN and RING). Page count/order therefore depends on active effect configuration.
- Existing crumbs and page dots communicate local position, but neither dynamic family has a single invariant page map. A later cosmetic proposal should improve orientation without making the dynamic page model appear fixed.
- No confirmed incorrect title or parameter mapping found in the inspected SOUND/FX structure.

### Pass 6 conclusion
1. HOME, STEP and EUCLID use the same general grid-first approach but have distinct contextual exceptions; the UI should explain those differences without flattening them into one navigation rule.
2. SOUND and FX are intentionally dynamic page families. Their navigation should be made easier to understand through existing crumbs, titles and compact help—not by changing page availability or the underlying traversal.
3. No firmware source, mappings, graphics primitives, DSP, sequencer behavior or runtime behavior changed in this pass.



## Cross-mode navigation consistency — pass 7

### Navigation indicators by mode family
- SOUND, FX and CONFIG use the dedicated 24 px crumb region. The active group is highlighted; dots below it indicate the current page within that group.
- Other modes use the title line and page dots, or a numeric page counter when the page family is larger than eight pages. The active mode title and selected track remain visible.
- This is a structural difference, not a confirmed defect: SOUND/FX/CONFIG contain meaningful page groups, while STEP/EUCLID/PERF and the grid-first modes expose page sequences or contextual submodes.
- SOUND crumb groups correspond to the existing physical sound-button families (EDIT, SEL, ENV, LFO). FX crumbs group reverb, bus, delay, dirt, master processing and sends/routing. CONFIG crumbs group sequencer, MIDI, output, USB, device and system settings.
- The crumb page counts are calculated from the pages actually shown. This correctly accommodates dynamic SOUND pages and FX pages whose availability depends on the selected voice/model or active effect configuration.
- CONFIG's final group is intentionally broad ("SYS") and includes device, remote, morph, buttons/kits, load and about pages. The individual page title remains the detailed locator.

### Consistency findings
1. No confirmed mismatch was found between crumb grouping and the corresponding page-family order in the inspected code.
2. The active group and page position are represented consistently within each crumb-enabled family.
3. The non-crumb modes still expose their page identity through the title and page indicators; no evidence supports replacing their existing presentation with a new navigation framework.
4. The normal MIXER/CONFIG MUTE discoverability gap recorded in earlier passes remains the only confirmed actionable hint issue.
5. The main usability opportunity is cross-mode orientation: preserve each mode's existing navigation model, but make the meaning and hierarchy of title, group and page indicators more immediately understandable using current text and drawing primitives.

### Pass 7 conclusion
- Treat the current differences as mode-specific navigation models, not as a requirement to force every mode into identical breadcrumbs.
- Any later cosmetic work should establish a shared visual grammar (location, group, page, available action) while retaining the current per-mode layout and input behavior.
- No firmware source, graphics primitive, input mapping, renderer, DSP or runtime behavior changed in this pass.



### MUTE hint placement constraint
- The normal MIXER page uses most of the 128 px body for four vertical parameter cards and their labels. There is no obvious dedicated help row that can be added without competing with the existing mixer visualization.
- CONFIG pages use the same compact body region for their explanatory help items; LOAD and ABOUT use a full-height diagnostic layout.
- Therefore the MUTE hint's exact placement is not yet approved or assumed. The later proposal must compare a compact title-area hint, a restrained body-edge label, or a context-specific help treatment and verify it with 240x240 UI screenshots.
- Keep the existing track-key MUTE and SHIFT+track-key SOLO handlers unchanged.
