# Elixir UI Navigation Map — Existing Controls and Approved Screen Direction

**Status:** source-audited mapping for the approved XOX + LXR-inspired redesign.  
**Scope:** UI navigation and display only. No firmware source changes in this stage.

## Source basis

Audited against the current original Elixir source on `main`:

- `firmware/src/ui.c`
- `firmware/src/ui_draw.c`

The source itself documents the FM-1 panel as an adaptation of the LXR-02 front panel. It already contains LXR-specific parameter ordering and page data (`LXR_PAGES`, `lxr_knob()`, `sect_par_raw()`), including a deliberate LXR filter-knob order. The redesign must build on these existing mappings rather than replace them.

## Existing hardware-control contract

| Control | Existing behavior to preserve |
|---|---|
| ALGORITHM encoder | Selects the active track/voice. |
| SELECT encoder | Moves through pages in the current mode; in SOUND, moves through available pages, respecting the configured Select Button group filter. It also navigates contextual lists/dialogs. |
| PRESETS encoder | Opens/navigates the kit browser in most modes; opens the sound browser in SOUND/KEYS; selects a slot in SAVE/LOAD. |
| Four parameter encoders | Edit the four parameters shown on the screen, left-to-right. Holding a step key edits that step's lock where supported. |
| OCT− | SHIFT while held. Supports fine encoder movement; also participates in clear and context-specific modifier actions. |
| OCT+ | COPY while held; confirms dialogs and performs context-specific actions. SHIFT+OCT+ invokes CLEAR behavior. On SOUND pages, holding it while turning a knob invokes CONTROL ALL. |
| EDIT | Opens MODEL/oscillator-oriented sound pages. SHIFT+EDIT toggles KEYS behavior. |
| ENV | Opens envelope/gate/modulation pages. |
| SEL | Opens filter/shape/insert-FX pages. |
| LFO | Opens LFO/modulation pages. |
| FX | Opens effect processing pages. |
| SEQ | Toggles between EUCLID/GEN and STEP editing. SHIFT+SEQ opens PERF LINKS. |
| ARP | Opens PERF; inside PERF, cycles its four sets. SHIFT+ARP returns to track EUCLID/GEN pages. |
| GLO | Opens MIXER, then CONFIG. A hold from another page can return to the previous page; SHIFT+GLO solos the track. |
| HOME | Contextual route among HOME, PATTERN, LOAD, and SONG. SHIFT+HOME resets active performance effects. |
| SAVE | Opens SAVE; SHIFT+SAVE opens LOAD; toggles SAVE/LOAD while in either mode. |
| PLAY / REC | Transport and recording. SHIFT+PLAY starts the song from its beginning; SHIFT+REC opens recording options. |
| White keys 1–16 | Steps, pattern selection, and context-specific performance actions. |
| Black keys 1–7 | Voice selection/play; SHIFT mutes. |
| Black keys 8–11 | Bar/bank selection; SHIFT selects track length; COPY supports copy operations. |

## Current page-navigation behavior

- SELECT is not a global menu selector: its action depends on the current mode.
- SOUND pages are generated from the selected voice's populated sections. The available page list can be filtered by the active sound-group button and the configured Select Button behavior.
- PERF has four sets. ARP changes set; SELECT moves within the active set. The active set can remember its last page.
- EUCLID and STEP are separate modes reached by SEQ. SELECT pages within the active mode.
- FX page count/order is conditional on effect state and type.
- MIXER has paired pages for volume, pan, FX sends, delay sends, and reverb sends.
- SAVE/LOAD and browsers use SELECT/PRESETS as list/slot controls rather than ordinary page navigation.

## Approved screen behavior

### Standard page

- Four encoder-linked parameter cards remain visible and predictable.
- Each card shows a readable parameter name and current value; a range gauge is used when meaningful.
- The active encoder/parameter receives immediate visual feedback.
- Header/context retains the selected track, functional section/page, and essential pattern/transport state.
- Contextual pages show only controls that exist for the selected voice/section.

### Focused parameter page

- Add a focused display for one selected parameter: full name, prominent value, and useful units/range context.
- Preserve the exact underlying parameter, range, scale, and encoder operation.
- Return to the exact prior page and selected parameter.
- Do not assign an entry/exit gesture yet. First establish whether the installed panel/input layer exposes encoder press events and audit all existing button press/release combinations. Do not steal a current shortcut to open focus mode.

### Screen families and functional priority

1. PART / SOUND
2. FX
3. MIX
4. PERF
5. GEN
6. SEQ
7. HOME / PATTERN / SONG
8. GLOBAL

HOME remains the landing/overview screen. The order above defines the functional navigation priority, not a change to the boot destination.

## Non-negotiable compatibility rules

- Preserve every current Elixir mode, sound page, parameter, range, lock, automation path, preset operation, and save format.
- Preserve the existing physical-control meanings listed above unless a complete replacement is documented and tested.
- Do not remove duplicate access paths until the replacement path is implemented and verified.
- Keep the 240×240 display and partial-redraw/signature architecture. Focus mode must invalidate only the necessary regions.
- Do not change DSP, sound engines, effect algorithms, sequencer/generator behavior, or parameter storage.
- Implement one screen family at a time. Verify navigation, encoder mapping, shortcuts, dialogs, and redraw behavior before committing each source stage.

## Next implementation gate

Before source edits:

1. Confirm the panel input layer's available encoder/button event types, including whether encoder press is supported.
2. Define the focus-view entry/exit gesture without colliding with the existing contract.
3. Complete a page-by-page old-to-new screen mapping for PART, FX, MIX, PERF, GEN, SEQ, SONG, and GLOBAL.
4. Only then begin the first UI source prototype.

## Confirmed encoder hardware constraint

The four parameter encoders are rotation-only controls. They do not provide a press/click action. Do not implement, document, or depend on encoder-press navigation.

### Focus-view access

- The focused parameter view remains part of the approved screen design.
- It must be entered and exited through an existing button or button combination, never by pressing an encoder.
- Preserve all existing button actions, including press/release-sensitive behavior and modifier combinations.
- The exact gesture is intentionally not assigned in this document. Select it only after comparing candidate gestures against the complete existing button contract; if no collision-free gesture exists, use an explicit on-screen selection/navigation path rather than repurposing a shortcut.
- The four encoder rotations continue editing their mapped parameters. Focus mode changes presentation only, not parameter mapping or sound behavior.
