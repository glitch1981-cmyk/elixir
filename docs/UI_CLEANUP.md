# UI Cleanup Plan

**Status:** audit and proposal only. This is not a final approved UI specification.

## Scope

Improve the clarity and consistency of the existing Elixir interface without changing how the instrument works.

### Non-negotiable constraints

- UI and navigation changes only.
- Do not change DSP, sound engines, sequencer/generator logic, effect algorithms, parameter values or ranges, or saved-data formats.
- Preserve all existing features, parameter mappings, shortcuts, and access to controls.
- Preserve the 240×240 display layout constraints and existing partial-redraw behavior.
- Keep changes small and reviewable; verify rendering and input behavior after each stage.

## Existing interface map

The current UI has 14 main modes: HOME, PATTERN, SONG, SOUND, STEP, PERF, EUCLID, FX, MIXER, CONFIG, SAVE, LOAD, RECOPT, and KEYS.

- **SOUND:** parameter groups SRC, FLT, SHP, ENV, MOD, FX. Related controls include EDIT, ENV, SEL, LFO, SELECT for page navigation, ALGORITHM for track selection, and PRESETS for the preset browser. The sound sections expose up to 34 pages.
- **PERF:** 30 pages across PERFORM, SPELLS, WANDER, and GLOBAL MOD. ARP changes the set; SELECT changes pages within a set.
- **Sequencing:** STEP and EUCLID are selected through SEQ; SHIFT+SEQ opens LINKS; SHIFT+ARP returns to sequencer pages.
- **FX:** groups REV, BUS, DLY, DRT, MST, and SND.
- **MIXER:** includes send controls that overlap conceptually with send-related FX pages.
- **CONFIG:** groups SEQ, MIDI, OUT, USB, DEV, and SYS, covering several different kinds of system and performance settings.
- **HOME/navigation:** HOME and GLO behavior depends on the current mode and includes contextual transitions and shortcuts.

## Audit findings and opportunities

1. **Discoverability:** several sections use layered button combinations and page sets. Their structure should be easier to understand without removing shortcuts.
2. **SOUND:** retain the existing groups and controls; clarify page names, order, and relationships.
3. **PERF:** make the four page sets and their navigation more apparent.
4. **STEP / SEQ / EUCLID:** clarify the distinction between step editing, track-level settings, and generation tools.
5. **FX / MIXER:** define the UI ownership and labeling of send controls so the two sections do not feel duplicated.
6. **CONFIG:** make the purpose and grouping of heterogeneous settings more predictable.
7. **HOME:** review whether frequent operations can be reached more directly without changing established behavior.

## Proposed work order

1. Map every page, displayed label, knob assignment, and input shortcut in the affected sections.
2. Prepare and review a target navigation map before changing source code.
3. Implement UI-only changes in small steps, beginning with labels and page organization.
4. Inspect ui_draw.c redraw paths and preserve partial updates and display performance.
5. Build and run available tests. Confirm physical-device behavior separately when hardware testing is available.

## Acceptance criteria

- Every existing feature and parameter remains available.
- Parameter-to-knob mappings and value ranges are unchanged.
- No DSP, engine, sequencer, effect-processing, or save-format changes.
- Page labels and navigation make the section structure easier to understand.
- Existing encoder, button, and modifier shortcuts continue to work.
- No regression in display refresh, partial redraw, or responsiveness.

## Current decision

This document records the audit and a proposed sequence of work. No redesign details are considered approved until the target navigation map is reviewed.
