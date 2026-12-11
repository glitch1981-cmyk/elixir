# UI Cleanup Plan

**Status:** audit and proposal. The target redesign is not yet approved.

## Scope and constraints

Improve the clarity and consistency of the existing Elixir interface without changing how the instrument works.

- UI and navigation changes only.
- Do not change DSP, sound engines, sequencer/generator logic, effect algorithms, parameter values or ranges, or saved-data formats.
- Preserve all features, parameter-to-knob mappings, shortcuts, and access to controls.
- Preserve the 240×240 display constraints and partial-redraw behavior.
- Make small, reviewable changes. Build and test after implementation; do not claim device validation unless the hardware is actually tested.

## Hardware controls: verified behavior

The panel mapping is documented in `ui.c` and confirmed against the input handlers.

- **ALGORITHM:** selects the active track/voice.
- **SELECT:** advances through pages in the current mode. In SOUND it advances through the current sound-button group when CONFIG's Select Button option is enabled; otherwise it traverses all populated sound pages.
- **PRESETS:** opens or navigates the kit browser in most modes; in SOUND/KEYS it operates the sound browser; in SAVE/LOAD it changes the selected slot.
- **Knobs 1–4:** edit the four parameters shown in the four screen cards, in left-to-right order. Holding a step key while turning a knob edits that step's lock where supported.
- **OCT− / SHIFT:** fine adjustment while turning a knob; also modifies many button actions. Holding SHIFT while turning disables acceleration and changes the detent to fine movement.
- **OCT+ / COPY:** copy/confirm behavior depends on mode; on sound pages it enables CONTROL ALL while held. SHIFT+COPY invokes CLEAR behavior.
- **EDIT / ENV / SEL / LFO:** open the four sound-section groups described below.
- **FX:** opens the effects pages.
- **SEQ:** toggles between STEP and the track's EUCLID/generator pages. SHIFT+SEQ opens LINKS in PERF's GLOBAL MOD set.
- **ARP:** opens PERF; while already in PERF, cycles its four sets. SHIFT+ARP returns to the track's EUCLID pages.
- **GLO:** opens MIXER, then CONFIG; behavior also supports a temporary return to the previous page when held. SHIFT+GLO solos the selected track.
- **HOME:** contextual navigation between HOME, PATTERN, LOAD, and SONG.
- **SAVE:** opens SAVE; SHIFT+SAVE opens LOAD; in SAVE/LOAD it toggles between the two.
- **PLAY / REC:** transport and recording. SHIFT+PLAY starts the song from its beginning; SHIFT+REC opens recording options.
- **White keys 1–16:** steps/pattern selection according to the current mode.
- **Black keys 1–7:** select/play voices; SHIFT mutes. Other key ranges select bars/banks or provide mode-specific performance actions.

The four parameter cards occupy four 60-pixel columns across the 240-pixel display. This layout and its region-based redraw behavior must be retained.

## Existing page and parameter map

### HOME, PATTERN, SONG, RECOPT, KEYS

- **HOME:** BPM, Shuffle, Track Length, Track Volume.
- **PATTERN:** voice count, Shuffle, pattern keep, play mode.
- **SONG:** three pages — song number/row/pattern/repeat; row editing/pattern/play; Roads mode/surprise/home behavior.
- **RECOPT:** recording quantize.
- **KEYS:** octave, velocity, accent.

### SOUND

SOUND pages are generated per selected voice. Only populated parameter halves are shown, and a voice can have up to 34 page slots in the allocation. The current page order is:

1. MODEL
2. OSCILLATOR
3. FM
4. TRANSIENT / CLICK
5. FILTER
6. SHAPE
7. INSERT FX
8. AMP EG
9. GATE
10. MOD EG / VELO
11. LFO 1
12. LFO 1 MODE
13. LFO 2
14. RANDOM PER HIT
15. CROSS MOD / CHOKE
16. FX TRACK SENDS

Each section can occupy two pages/halves when it has enough parameters. Empty or unheard sections are filtered for the selected voice.

The four sound buttons are group filters, not four individual section selectors:

- **EDIT:** MODEL group — MODEL, OSCILLATOR, FM, TRANSIENT.
- **ENV:** envelope group — AMP EG, MOD EG / VELO, GATE.
- **SEL:** filter group — FILTER, SHAPE, INSERT FX.
- **LFO:** modulation group — LFO 1, LFO 1 MODE, LFO 2, RANDOM, CROSS MOD / CHOKE, FX TRACK SENDS.

EDIT can restore the last-used MODEL-group page when page memory is enabled. ENV, SEL, and LFO open their group's first page. SELECT then moves through the chosen group when Select Button is enabled.

### STEP

Four pages, selected with SELECT:

1. **STEP:** note, length, volume, shift.
2. **TRIG:** probability, condition, flam.
3. **RATCHET:** count, shape, rate, fade.
4. **LOCKS:** lock row/parameter/value editing.

### EUCLID / track generator pages

Nine pages, selected with SELECT:

1. **TRACK:** track length, clock, direction, follow.
2. **GENERATOR:** generator type and its A/B/C controls. The available controls depend on generator type.
3. **ACTION:** generator actions; additional controls appear for EUCLID or GRIDS.
4. **MELODY (1/2):** shape, spread, bias, steps.
5. **MELODY (2/2):** deja, loop, length, variation.
6. **SCALE:** root, scale, follow, transpose base.
7. **GROOVE:** groove, amount, humanize, follow.
8. **BOUNCE:** start and pitch.
9. **TIME STRETCH:** stretch and realign.

The GENERATOR page is context-sensitive: for EUCLID it shows Euclid length/steps/rotation; with no generator it exposes NUDGE; ACTION has generator-specific controls. This is existing behavior, not a proposed redesign.

### PERF

30 pages are divided into four sets. ARP cycles the sets; SELECT moves within the active set.

- **PERFORM (pages 1–10):** PERFORM, MORE, DENSITY, STUTTER, RUSH, RUSH SETUP, TRANSPOSE, WEAR, SETUP 1/2, SETUP 2/2.
- **SPELLS (pages 11–15):** GRIMOIRE, CAST, CHARACTER, LIMITS, MOTION.
- **WANDER (pages 16–18):** QUEST, PACE, HOME.
- **GLOBAL MOD (pages 19–30):** LFO 1–4 (two pages each), MACROS, MACRO SETUP, LINKS, LINK SETUP.

The current page titles and four-knob parameter arrays are defined in `P_PERF` and `PERF_TITLE` in `ui.c`. The four sets remember their last page when page memory is enabled.

### FX

FX has 18 possible page definitions; the visible count and order are dynamic according to the selected bus/delay/filter types.

Current page definitions, in display order when applicable:

1. Reverb
2. FX bus
3. FX bus parameters (only when the selected bus type needs them)
4. Delay core
5. Delay tone/feedback/routing-related controls
6. Delay character controls (conditional on delay type)
7. Routing
8. Dirt
9. DJ filter
10. DJ Ring controls (only for Ring)
11. Compressor
12. Compressor sidechain
13–14. FX sends
15–16. Delay sends
17–18. Reverb sends

The exact four parameters on each page are in `P_FX`; `fx_shown()` determines which pages are visible.

### MIXER

Ten pages, arranged as five pairs:

1–2. Volume
3–4. Pan
5–6. FX sends
7–8. Delay sends
9–10. Reverb sends

The page titles are VOLUME, PAN, FX SEND, DLY SEND, and REV SEND, each with a second page.

**Verified overlap:** FX pages 13–18 and MIXER pages 5–10 expose the same FX, delay, and reverb send parameter arrays. This is a genuine navigation/ownership duplication. Do not remove either access path until a replacement has been designed and approved.

### CONFIG

17 pages:

1. Sequencer
2. MIDI global settings
3–4. MIDI channels
5–6. MIDI notes
7–8. MIDI OUT (second page also includes master volume)
9. Program Change OUT
10–11. USB MIX
12. Device settings
13. Remote settings
14. Morph settings
15. Buttons & Kits
16. Load diagnostics
17. Elixir / About and CPU information

This is broader than a simple SEQ/MIDI/OUT/USB/DEV/SYS grouping. The actual page titles and parameter arrays are defined by `CONFIG_TITLE` and `P_CONFIG`.

## Audit findings

1. The top-level button layout is compact but relies on mode-dependent and modifier-dependent behavior. Any redesign must preserve these shortcuts.
2. SOUND's four buttons are group filters. Their labels and page contents should communicate the group relationship clearly.
3. PERF has four distinct sets and 30 pages. The set boundary is controlled by ARP, while SELECT stays inside the set; this distinction should be more visible.
4. STEP and EUCLID are both reached through SEQ, but represent different layers: per-step editing versus track/generator configuration.
5. FX and MIXER duplicate send parameter access. This needs a deliberate ownership/navigation decision, not deletion by assumption.
6. CONFIG contains 17 pages across sequencing, MIDI, USB, device, remote, morph, button, load, and about functions. Its grouping needs to reflect actual content.
7. HOME is context-sensitive. Improve discoverability without removing its established transitions.

## Proposed work order

1. Complete this source-based page/knob inventory, including exact visible labels and conditional pages.
2. Review and approve a target navigation map before source changes.
3. Implement UI-only changes in small steps, preserving parameter arrays and shortcuts.
4. Inspect `ui_draw.c` rendering and region invalidation after each change.
5. Build and run available tests. Test on physical FM-1 hardware when available and report that separately.

## Acceptance criteria

- Every existing feature and parameter remains available.
- Parameter-to-knob mappings and value ranges are unchanged.
- No DSP, engine, sequencer, generator, effect-processing, or save-format changes.
- Page labels and navigation make the structure easier to understand.
- Existing encoder, button, and modifier shortcuts continue to work.
- No regression in 240×240 rendering, partial redraw, or responsiveness.

## Current decision

This document is a source-based inventory and proposal. It is not approval to remove, merge, or remap any control. The next design decision must be made against this verified map before implementation.


## Rendering architecture: verified constraints

The display renderer is split into independent regions:

- **Header:** pattern/song state, kit name, morph/keys indicators, BPM, transport and recording state.
- **Title:** current mode/page title, track indicator, page position and contextual messages.
- **Body:** mode-specific content, visualizers, lists, step/performance views and dialogs.
- **Cards:** four parameter cards, each with its own cached signature.

The `region()` helper skips a region when its signature has not changed, unless `ui.force` requests a refresh. The frame path draws header, title, body, then cards. A redesign must preserve these invalidation rules; changing a label or page can require invalidating both title and body/card regions.

Several modes do not use a generic body renderer:

- FX pages draw effect-specific visualizations; send pages reuse the mixer drawing path.
- PERF has dedicated body renderers for SPELLS, WANDER, RUSH, TRANSPOSE, and LINKS.
- CONFIG's LOAD diagnostics and ABOUT pages use the full body height and suppress the ordinary knob-card row.
- SOUND has its own browser/section behavior and dynamically filtered page list.

**Implementation constraint:** do not replace the frame with an unconditional full-screen redraw. Preserve region signatures, the FX visualizers, the special PERF renderers, and CONFIG's full-height pages. Re-check `ui_draw.c` after any change to title text, page count, or card placement.
