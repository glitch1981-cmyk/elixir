# PART / SOUND — first screen specification

**Status:** approved visual direction; implementation specification for the first UI prototype.  
**Branch:** `ui-cleanup`  
**Scope:** display/layout only. No DSP, parameter, preset, sequencer, or hardware-control changes.

## Design intent

Use XOX's clear screen hierarchy and persistent four-control layout, with LXR-02-style parameter names and focused value editing. Keep Elixir's existing sound groups, page order, contextual parameter availability, and encoder mappings.

The four physical parameter encoders are rotation-only. Each continues to edit the parameter in its corresponding left-to-right slot. No interaction depends on encoder press.

## Standard PART / SOUND page

The concept sketch is a 240 × 240 display. It is deliberately aligned to the existing renderer's four horizontal regions:

- Header: y=0..23 (24 px).
- Page title/context: y=24..43 (20 px).
- Main content: y=44..171 (128 px).
- Four parameter cards: y=172..239 (68 px).

The existing renderer already uses these dimensions and independently invalidates the header, title, body, and each of the four cards. Preserve this architecture.

### Schematic

```text
┌────────────────────────────────────────┐ 0
│ P01  KIT / PATTERN       124 BPM  ▶ REC│ Header 24
├────────────────────────────────────────┤ 24
│ TRACK 1     PART / SOUND   OSCILLATOR 1/2│ Title 20
├────────────────────────────────────────┤ 44
│                                        │
│          MAIN SOUND CONTENT            │
│                                        │ Body 128
│  Context-specific visual / information │
│  Only show controls relevant to voice  │
│                                        │
├──────────┬──────────┬──────────┬────────┤ 172
│ KNOB 1   │ KNOB 2   │ KNOB 3   │ KNOB 4 │
│ WAVE     │ DETUNE   │ MIX      │ SUB    │
│ SAW      │ 32       │ 84       │ 56     │
│ ━━━━━    │ ━━━      │ ━━━━━━   │ ━━━━   │
└──────────┴──────────┴──────────┴────────┘ 240
   60 px      60 px      60 px      60 px
```

Values and parameter names in this sketch are illustrative only. Actual names, values, units, and ranges must come from the selected Elixir voice and its existing parameter metadata. Do not hard-code the example values.

### Four parameter cards

- Keep four cards in one horizontal row, one per physical encoder; do not use a 2×2 grid.
- Preserve the existing 60 × 68 px card geometry and card-level partial redraw.
- Show a concise readable name and current value.
- Show the existing range gauge when the parameter has a meaningful numeric range.
- Retain existing lock/Control-All/idle states and their visual distinction.
- Keep the active encoder indication.
- Do not invent a universal 0–127 range: display the parameter's real range/units.

### Main content

The main 128 px region is contextual to the selected sound page and voice. It may show a compact visual, parameter context, or useful explanatory detail, but must not duplicate the four card values unnecessarily. Do not remove existing sound-page information or model-specific behavior merely to make the screen cleaner.

The current EDIT, ENV, SEL, and LFO groups and the existing SOUND page navigation remain intact in the first pass.

## Live visual feedback while editing

The central SOUND visualizer must remain visible while any of the four encoders is being turned.

- Keep the selected section's native Elixir visualization in the main body; do not replace it with a full-screen or full-body parameter detail panel.
- The corresponding bottom parameter card remains the edit indicator: it highlights the active encoder and displays that parameter's current value.
- The visualizer must respond to the same underlying parameter changes already represented by the SOUND page. Examples include oscillator shape/pitch, envelope timing/shape, filter response, and LFO waveform/depth.
- Preserve the original voice/model-specific visualizer logic in `ui_viz.c`; do not substitute decorative or fabricated graphics.
- Keep the existing crumbs, step strip, and four cards in their current regions. Preserve independent redraw and avoid forcing a full-screen redraw for ordinary encoder movement.
- No new button gesture or encoder-press behavior is introduced.

This supersedes the temporary Focus View implementation described in the implementation log below. The active card plus live contextual visualizer is the approved editing feedback.

## Source-grounded constraints

The current branch source confirms:

- `ui_draw.c` defines `HDR_H=24`, `TITLE_H=20`, `BODY_Y=44`, `BODY_H=128`, `CARD_Y=172`, and `CARD_H=68`.
- The four cards are drawn independently by `draw_cards()`; each card is 60 px wide and has its own redraw signature.
- The existing card renderer already supports parameter labels, values, range gauges, active-encoder highlighting, lock indication, and unavailable/idle states.
- `ui.c` maps sound parameters through `LXR_PAGES`, `lxr_knob()`, `sect_par_raw()`, and `sect_par()`. In particular, the filter's first page has a deliberate encoder order. These mappings must remain authoritative.
- Some sound parameters/pages are conditional on the selected voice/model. Never show a placeholder as an editable parameter when the source marks that slot unavailable.

## First implementation sequence

1. Prototype the standard PART / SOUND layout using the existing geometry and card renderer.
2. Keep the current page title, selected track, pattern/kit, tempo, transport, and recording status readable.
3. Improve labels/value legibility only where it does not break the 60 × 68 card constraints.
4. Verify all four encoder-to-parameter mappings for representative voices and every sound group, especially the FILTER order and model-dependent empty slots.
5. Verify step-lock editing, Control All, morph editing, and partial redraw.
6. Only after the standard page is stable, implement the focused presentation and its safe entry/exit path.
7. Commit this screen family separately before moving to FX.

## Acceptance criteria

- No change to sound or parameter behavior.
- No lost or remapped sound pages or shortcuts.
- Four rotary encoders continue editing the four displayed slots left-to-right.
- No encoder-press dependency.
- Track, page, kit/pattern, tempo, and transport context remain legible.
- Conditional parameters and unavailable slots remain correctly handled.
- Partial redraw remains in use; ordinary encoder changes do not force a full-screen redraw.
- Build and relevant tests are run before claiming source implementation is verified.


## Implementation log

### First source pass — 2026-12-12

- Confirmed that the existing renderer already provides the approved 240 × 240 region layout: 24 px header, 20 px title, 128 px contextual body, and four 60 × 68 px parameter cards.
- Confirmed the sound page already uses contextual crumbs, a voice-specific sound visual, and a separate 16-step strip with independent redraw.
- Updated `firmware/src/ui_draw.c`: short parameter names now use the medium font when they fit within the card; longer names retain the compact font. Values, gauges, lock states, and active-encoder highlighting are unchanged.
- No parameter mapping, DSP, input handling, or save data was changed.
- Commit: `6ab394a68102df15d2a29d2a2986a16b2ae7497d`.
- Build status: not verified in this pass; no push-triggered GitHub Actions run was returned. Do not treat this source edit as a firmware build or hardware test.
- Focused parameter view remains a separate next step. Its entry/exit control must be selected only after checking the complete existing button press/release and modifier behavior; encoder press is not available.


### Control audit — 2026-12-12

- Audited `button_down()`, `button_up()`, and the panel edge dispatch in `ui_input()`.
- No dedicated free button or safe existing chord was found for a persistent Focus View toggle. Existing controls already have mode, modifier, transport, save/load, performance, and hold/release behavior.
- Do not repurpose `OCT-` / SHIFT, `OCT+` / COPY, `GLO`, `HOME`, `EDIT`, `ENV`, `SEL`, `LFO`, `FX`, `SEQ`, `ARP`, or `SAVE`.
- The current firmware already tracks the last turned card in `ui.hot` (1..4) and its timestamp in `ui.hot_ms`; `knob_turn()` sets these on encoder rotation, and the highlight expires after 1200 ms. This is an existing, non-conflicting signal for a transient parameter-detail view.
- Recommended implementation: in SOUND mode only, use the existing `ui.hot` selection to temporarily replace the central contextual body with focused parameter details while a knob is being turned. Keep the four bottom cards visible and unchanged; encoder rotation continues editing the same parameter. When the existing 1200 ms highlight expires, restore the original contextual body. No new button gesture or encoder press is required.
- Before implementing, verify that the focused detail can be rendered from the same resolved parameter metadata used by the cards, including actual name, value, min/max and units where available. Preserve SOUND visualizer and step-strip state by making the temporary body a redraw-only presentation state.


### Focused SOUND parameter view — implementation pass (2026-12-12)

- Added a transient detail view to the existing SOUND body. It is activated only by a valid encoder turn made while SOUND is active; turns in other modes cannot trigger it.
- The selected parameter is resolved from the same four entries returned by `page_params()`, preserving the existing left-to-right encoder mapping.
- The detail panel shows the full parameter name from the existing parameter metadata, the current formatted value, the actual formatted minimum/maximum, and a range indicator. If a step lock is being edited, the displayed value reflects that lock.
- The four parameter cards remain visible and unchanged. The detail view replaces only the central SOUND visualizer temporarily; the SOUND crumbs and step strip retain their existing draw paths.
- The existing 1.2-second hot-card timeout now forces a redraw when it expires, restoring the normal SOUND visualizer.
- No button gestures, encoder press behavior, parameter mapping, sound engine, or persistence format were changed.
- Source changes: `firmware/src/ui.c` and `firmware/src/ui_draw.c`.
- Verification: source edits and branch diff were checked on `ui-cleanup`. No GitHub Actions run was available for the pushed commits (the repository workflow is tag-triggered), and no local firmware build or hardware test has been performed. Treat this as source implementation pending compilation and device verification.


### Visualizer-preserving SOUND edit feedback — 2026-12-12

- Replaced the temporary parameter-detail body with the native `draw_sound_viz()` path at all times. Turning an encoder no longer covers the oscillator, envelope, filter, LFO, or other contextual graphic.
- The existing hot-card highlight and value display identify the active encoder/parameter while the visualizer redraws from its existing parameter-dependent signature.
- Removed the now-obsolete `hot_sound` state and the full-body `draw_focus_parameter()` renderer. No encoder mapping, button action, DSP, sound parameters, or persistence format changed.
- Source changes: `firmware/src/ui.c` and `firmware/src/ui_draw.c`.
- Verification still required: compile the firmware and inspect the visualizer refresh/partial-redraw behavior on device. No build or hardware test is claimed by this source change.

### Native visualizer dependency audit — 2026-12-12

- Compared every SOUND visualizer dispatch branch in `ui_viz.c` with the values included by `sound_sig()`.
- Confirmed that the regular OSC, FM, TRANSIENT, FILTER, SHAPE, INSERT, AMP EG / GATE, MOD, LFO 1 / 2, RANDOM, CROSS MOD, and SENDS visualizers have their relevant page parameters represented in the signature; their cross-page dependencies (FM's oscillator values, envelope gate state, LFO retrigger hits/tempo, choke groups, and SENDS voice peak) are also accounted for.
- Found one missing dependency in the special OSC fallback: when the selected model makes the normal oscillator page unheard, `viz_pitch()` draws from MODEL page parameters 2–4, while `sound_sig()` previously tracked only the first MODEL parameter.
- Updated `sound_sig()` to include the three MODEL shape/pitch parameters while on OSC with a selected model, and to include `morph_amt` so the visualizer refreshes when the morph changes the OSC/model visualization path.
- The fix changes only the SOUND body signature. It retains the existing `R_BODY` partial redraw and does not set a full-screen redraw flag or alter DSP, parameter mappings, or controls.
- Source change: `firmware/src/ui_draw.c`.
- Commit: `3f6b21412a7b11dbd093a17d4df16253a0770301`.
- Verification: source-level dependency audit completed. Firmware compilation and physical-device testing remain outstanding.
