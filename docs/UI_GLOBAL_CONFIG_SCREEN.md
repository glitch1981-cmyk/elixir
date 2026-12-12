# GLOBAL / CONFIG screen family — source audit

## Scope

Source audit of CONFIG's 17 pages, page grouping and navigation, parameter cards, contextual help, device settings persistence, remote/MIDI configuration, LOAD diagnostics, ELIXIR/About, and the interaction with the 240 × 240 partial-redraw renderer.

This pass makes one display-only change: the DEVICE help now explains all four settings shown on that page (LED brightness, AUTOSAVE, encoder acceleration, and screen palette). No setting values, ranges, mappings, button assignments, save behavior, MIDI behavior, or project format are changed.

## Navigation and page map

CONFIG is reached from the GLO path. GLO first opens MIXER from other modes; a tap can continue to CONFIG, while the existing hold-to-peek behavior returns to the previous mode/page. From MIXER, GLO opens CONFIG directly. The existing page-memory option can restore the last GLO page. SELECT continues to page through the active mode; no new navigation gesture is introduced.

The 17 CONFIG pages are:

| Index | Page title | Four encoder cards, left to right | Breadcrumb group |
|---:|---|---|---|
| 0 | SEQUENCER | Tempo, Shuffle, Follow, Play | SEQ |
| 1 | MIDI | Global channel, TX filter, RX filter, Routing | MIDI |
| 2 | MIDI CHANNELS | Track channels 1–4 | MIDI |
| 3 | MIDI CHANNELS | Track channels 5–7, Global In | MIDI |
| 4 | MIDI NOTES | Track note assignments 1–4 | MIDI |
| 5 | MIDI NOTES | Track note assignments 5–7 | MIDI |
| 6 | MIDI OUT | Track MIDI note output 1–4 | OUT |
| 7 | MIDI OUT, VOLUME | Track MIDI note output 5–7, Master Volume | OUT |
| 8 | PROGRAM CHANGE OUT | Pattern, Program, Channel, When | OUT |
| 9 | USB MIX | Voice mix-out 1–4 | USB |
| 10 | USB MIX | Voice mix-out 5–6 | USB |
| 11 | DEVICE | LEDs, Autosave, Accel, Colors | DEV |
| 12 | REMOTE | Tracks channel, Global channel, Knob mode, Mute/solo mode | DEV |
| 13 | MORPH | Edit mode, Control All kit behavior | DEV |
| 14 | BUTTONS & KITS | Last page, Kits first, Audition, Select | DEV |
| 15 | LOAD | Diagnostic load display; no parameter cards | SYS |
| 16 | ELIXIR | About/version display; no parameter cards | SYS |

The six breadcrumbs are SEQ, MIDI, OUT, USB, DEV, and SYS. Their grouping is generated from the page index; the dots show the page's position within its group.

## Contextual help

The body help is page-specific and describes the settings whose meanings are not obvious from their short card labels. REMOTE also warns when either configured remote channel overlaps a track or global MIDI channel. USB MIX explains that voice exclusion applies while recording stems and identifies the USB stem order.

The DEVICE page had four cards but its help previously described only AUTOSAVE and ACCEL. The display now explains:
- LEDS: OFF, LOW, or HIGH brightness.
- AUTOSAVE: saves the session when stopped.
- ACCEL: fast encoder turns move further.
- COLORS: the screen palette.

This is a help-text-only correction. The existing value formatting and encoder ranges remain the source of truth.

LOAD and ELIXIR intentionally use the full body instead of parameter cards. LOAD displays audio workload/stack/core diagnostics and the CPU block line. ELIXIR displays the version/About information and CPU line. Preserve the renderer's `body_full` handling and the corresponding card invalidation when leaving these pages.

## Settings and persistence

Device settings are held in `elixir_settings_t` in `project.c` and stored as the separate `OBJ_SETTINGS` object through `storage.c`. The storage layer maintains A/B sector copies, validates header and payload CRCs, writes the commit header last, and reads back the saved copy. This is distinct from the project/session payload and its project-slot autosave.

When a CONFIG setting changes, its setter updates the live setting and calls `settings_later()`. `settings_poll()` writes the settings object only when:
- settings are dirty;
- flash is available and not data-locked;
- the sequencer is stopped; and
- at least one second has passed since the last change.

The main loop calls `settings_poll()` continuously. On boot, `persist_boot()` loads the settings object before project/session boot and applies the stored values to runtime state. The LED brightness is also applied by the live LED update path, not only at boot.

Project autosave is separate: `autosave_on` controls session/project autosave, while the device settings object itself is written by `settings_poll()`. Do not conflate these two persistence paths or change their timing without a separate design and verification pass.

## MIDI and remote constraints

- MIDI channel, TX/RX filters, routing, per-track input channels, global input mode, note assignments, per-track output enables, master output volume, and Program Change Out are all existing mappings.
- Program Change Out's pattern/program/channel/when values retain their current project/settings ownership.
- Remote TRACKS and GLOBAL channels must remain distinct; the setter skips a duplicate channel and resets remote pickup/feedback state after channel or knob-mode changes.
- Remote knob modes remain PICKUP, ABS, and REL. Mute/solo remains PRESS or TOGGLE.
- The remote channel collision warning is conditional and must continue to redraw when the resolved channels change.
- USB MIX excludes selected voices from the stereo mix only while stem recording is live; when not recording, all voices remain in the mix.

## Redraw and compatibility

- CONFIG uses the existing body-region redraw and breadcrumb-region redraw.
- The CONFIG body signature includes the page, stem-recording state, remote channels, CPU load/peak/late counters, battery state, and (for LOAD/About) diagnostic values.
- Keep the separate full-body behavior for LOAD and ELIXIR/About.
- Keep all four encoder cards and their current `P_CONFIG` mapping.
- Preserve all button shortcuts, GLO tap/hold behavior, page memory, MIDI mappings, remote mappings, settings/project storage, and save timing.
- Four encoders remain rotation-only; no encoder-press behavior is added.

## Verification

- Source inspection completed on branch `ui-cleanup`.
- DEVICE contextual help was updated in `firmware/src/ui_draw.c`.
- No firmware compilation, automated test run, or physical-device verification was performed as part of this audit.


## GLOBAL navigation discoverability audit — 2026-12-12

- Rechecked the CONFIG page map against `mode_pages()`, `P_CONFIG`, breadcrumb rendering, and the SELECT input path in `firmware/src/ui.c` / `firmware/src/ui_draw.c`.
- Confirmed the 17 pages are traversed linearly by SELECT. The six breadcrumb labels (SEQ, MIDI, OUT, USB, DEV, SYS) indicate the current page's group and local page position, but they are not selectable category shortcuts.
- This creates a concrete discoverability/navigation cost when returning to a setting in a different category. It is not a navigation defect: the current order, page memory, and GLO entry/peek behavior are internally consistent.
- Design direction for a later prototype: a compact GLOBAL category index or category jump that reuses existing controls without changing CONFIG parameter pages, mappings, settings persistence, or GLO tap/hold semantics. Do not implement until the complete button contract and an unobstructed 240 × 240 layout are demonstrated.
- No firmware source or behavior changed. Source audit/documentation only; no new CI, build, screenshot, or device verification is claimed.


## SHIFT + SELECT category-jump candidate — control contract audit — 2026-12-12

### Verified control availability

- `panel.c` maps SELECT to encoder channel 0; it is rotation-only. The FM-1 input HAL exposes encoder steps, not an encoder-press event.
- ALGORITHM is a separate encoder role used to select the active track.
- PRESETS is a separate encoder role used by the sound/kit browser or SAVE/LOAD slot selection.
- K1–K4 are the four live parameter-edit encoders and must retain their current role.
- The panel buttons are all assigned. In particular, GLO already has MIXER/CONFIG tap behavior and a 400 ms hold-to-peek return path; do not overload it.
- OCT- sets the existing SHIFT state. In `ui_input()`, the SELECT-rotation branch currently does not branch on SHIFT. The only higher-priority SELECT use is an already-open CLEAR selector, which must keep precedence.
- The CONFIG page groups are contiguous and source-defined: SEQ page 0; MIDI pages 1–5; OUT pages 6–8; USB pages 9–10; DEV pages 11–14; SYS pages 15–16.

### Candidate interaction (not yet implemented)

Use **SHIFT + SELECT rotation** only while in CONFIG to jump between the six existing breadcrumb groups, landing on the first page of the selected group. Normal SELECT rotation continues to visit every individual page. This would add a faster category path without removing or replacing the existing linear page path.

Expected category starts:
- SEQ → page 0
- MIDI → page 1
- OUT → page 6
- USB → page 9
- DEV → page 11
- SYS → page 15

When CLEAR is already open, SELECT must continue to change the CLEAR target even while SHIFT is held. Browser/dialog guards and all non-CONFIG modes retain their existing behavior. GLO tap/hold and CONFIG page-memory semantics remain unchanged.

### Risks and required proof before source change

- Confirm the exact `ui.shift` lifetime and the precedence of `ui.clear_open` in the input path (source inspection completed; encode this in tests).
- Test forward/backward category cycling at all six boundaries, including wrap/clamp policy; the proposed behavior cycles categories.
- Test that normal SELECT still visits all 17 pages one by one.
- Test that SHIFT+SELECT outside CONFIG retains its previous behavior.
- Test that SHIFT+SELECT with CLEAR open still changes the CLEAR selection, not the CONFIG category.
- Test GLO tap/hold, page memory, encoder mapping, and all existing CONFIG parameter-card values remain unchanged.
- Confirm the breadcrumb, title and body redraw signatures update correctly after a category jump. No additional screen region or framebuffer is required.
- No control is considered approved for reassignment. This is an additive gesture proposal using a previously undifferentiated modifier/encoder combination; implement only after the user approves this exact interaction.

No firmware source, parameter mapping, settings persistence, MIDI behavior, GLO behavior, or BSP code changed in this audit.
