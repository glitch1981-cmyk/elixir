# UI Navigation Proposal — XOX foundation for Elixir

**Status:** proposal for review. No firmware source changes are included in this document.

## Reference

Use the XOX UI as the visual and interaction foundation:

- Repository: https://github.com/nzbrian/main_fm1-x0x
- Reference branch: `main`
- Reference snapshot: `00bff73d6f8c0d5e5cf8c44314d0531efe0e8e62`
- UI implementation: `firmware/src/app/ui.c`
- UI design note: `docs/plans/2026-10-03-ui.md`

The reference contributes the screen grammar and organization, not its sound engine or feature set.

## What to adopt from XOX

1. **One consistent navigation grammar:** ALGORITHM selects the part/track; SELECT moves through pages or list rows; the four knobs always edit the four visible values.
2. **Persistent four-knob strip:** keep the four parameter cards visible and predictable on every ordinary screen.
3. **Clear screen families:** HOME, PART, GEN, FX, MIX, GLOBAL, SONG, PERF, and SEQ.
4. **Contextual lists:** open deeper settings and less-used functions from the current screen instead of exposing every submenu in the main navigation.
5. **Strong orientation:** always show the current screen, page position, selected track, pattern/kit context, tempo, and transport state.
6. **Immediate feedback:** show which knob/parameter changed and confirm important button actions.
7. **Safe destructive actions:** ask before clearing, replacing, or resetting data.

## Candidate screen layout

The XOX v2 design note uses three bands on the 240×240 display:

- Header: 20 px.
- Main content: 144 px.
- Four-knob strip: 76 px.

Elixir currently uses four bands: header 24 px, title 20 px, body 128 px, and knob cards 68 px. The proposed visual direction is to bring the title/page identity into a compact XOX-style header and give more space to the main content and four-knob strip.

This is a layout target to prototype, not permission to change the renderer immediately. The prototype must prove that Elixir's track/pattern/kit/morph/tempo/transport indicators remain readable, and that the step grid, FX visualizers, PERF custom screens, CONFIG diagnostics, and four parameter cards still fit. If the 20 px header is too crowded, keep a two-line header rather than hiding required status information.

## What must remain Elixir-specific

- Keep every Elixir sound engine, effect, generator, sequencer function, modulation system, preset/library function, and project feature.
- Keep Elixir's existing physical controls and their useful shortcuts. Do not copy XOX's button assignments blindly.
- Keep the Elixir parameter arrays, values, ranges, automation/locks, and save formats unchanged.
- Keep the 240×240 screen and the existing partial-redraw architecture.
- Do not import XOX audio/DSP code as part of UI work.

Important semantic differences must be respected: XOX uses PRESETS to cue a pattern, while Elixir uses PRESETS for its kit/sound browser. In Elixir, ALGORITHM already selects the track and SELECT already pages through controls. Preserve those meanings.

## Priority order: sound-shaping functions first

The main functional navigation must put the controls that directly create, shape, process, or mix the sound before arrangement and utility functions. HOME remains the landing/overview screen, but it must not push sound controls deeper into the menu.

**Proposed order of functional sections:**

1. **PART / SOUND — sound source and synthesis.** Model, oscillator, FM, transient/click, filter, shape, insert FX, amp envelope, gate, modulation envelope, velocity, LFOs, random-per-hit, cross-mod/choke, and voice sends. This is where the sound itself is created and its timbre is changed.
2. **FX — effect processing.** Reverb, FX bus, delay, dirt, DJ filter/ring, compressor, sidechain, and effect routing. These controls add or change audible processing.
3. **MIX — sound balance and sends.** Track volume, pan, FX send, delay send, and reverb send. These controls change the final balance and how much each voice feeds the effects.
4. **PERF — live sound transformation.** Performance pages, spells, wander, global modulation, LFOs, macros, and links. Keep this near the sound controls because it can alter sound and modulation in real time.
5. **GEN — note/groove generation.** Track behavior, generator, Euclid/Grids actions, melody, scale, groove, bounce, and time stretch. These affect musical material and timing rather than the core sound engine.
6. **SEQ — step and event editing.** Step, trigger, ratchet, and locks. Keep all existing automation/parameter locks available.
7. **HOME / PATTERN / SONG — arrangement and navigation.** Pattern overview, pattern operations, song rows, repeats, and Roads.
8. **GLOBAL — system and project utilities.** MIDI, USB, device, remote, morph configuration, buttons/kits, save/load, recording options, diagnostics, and about.

**Important distinction:** a function belongs near the beginning when it directly changes the sound, adds processing, changes the mix, or applies real-time modulation. Pattern/song management, transport, and system settings remain accessible, but should not take priority over sound design in the functional navigation.

The current HOME screen can remain the power-on/overview screen. This order defines the visible functional menu and navigation priority, not a requirement to change the boot screen or existing hardware shortcuts.

## Proposed Elixir screen families

These are navigation groupings over existing Elixir modes, not new audio-engine modes.

| XOX family | Elixir content to organize there | Notes |
|---|---|---|
| HOME | HOME and PATTERN | Main pattern/track overview and pattern selection. Preserve the existing pattern operations. |
| PART | SOUND and KEYS | Sound pages remain grouped by EDIT, ENV, SEL, and LFO; track selection remains ALGORITHM. |
| GEN | EUCLID track/generator pages | Keep TRACK, GENERATOR, ACTION, MELODY, SCALE, GROOVE, BOUNCE, and TIME STRETCH. |
| SEQ | STEP pages | Keep STEP, TRIG, RATCHET, and LOCKS. |
| FX | Effect processing and routing | Keep reverb, FX bus, delay, dirt, master filter, compressor, sidechain, and routing. |
| MIX | MIXER | Own channel levels, pan, and editable per-track FX/delay/reverb sends. |
| GLOBAL | CONFIG, SAVE/LOAD, RECOPT | Use a structured list for system, MIDI, USB, remote, morph, buttons, project, and recording settings. |
| SONG | SONG | Keep song rows, patterns, repeat, and Roads controls. |
| PERF | PERF | Keep all 30 pages and the four sets: PERFORM, SPELLS, WANDER, GLOBAL MOD. Make the active set and page position explicit. |

The existing Elixir mode IDs can remain internal. This proposal concerns what the user sees and how the existing modes are reached.

## Candidate navigation behavior

- Keep direct hardware entry points already useful in Elixir: FX, SEQ, ARP/PERF, GLO/MIX/GLOBAL, and SAVE.
- Keep ALGORITHM as track selection and SELECT as page/list movement.
- Keep PRESETS as the Elixir preset/kit browser.
- Keep the four knobs mapped to the four visible cards.
- Use contextual lists for deep settings and rarely used actions. In SOUND, preserve the current EDIT/ENV/SEL/LFO group behavior; elsewhere, SEL can be evaluated as the contextual list/action key.
- Use HOME to leave a contextual list/dialog and return to the appropriate parent screen, while preserving a predictable route to HOME, PATTERN, and SONG.
- Preserve existing modifier shortcuts unless a complete replacement mapping is documented and tested.

Exact button timing and any dual-role behavior are not approved by this proposal. They must be mapped against `button_down()` / `button_up()` before implementation.

## Specific design decisions to resolve

### FX and MIX ownership

Elixir currently exposes the same FX, delay, and reverb send parameters in both FX and MIXER.

XOX offers a useful model: FX can communicate effect behavior and show a send overview, while MIX owns channel-level send adjustment.

**Proposal:** MIX becomes the primary editable home for per-track sends. FX retains a clear send overview/visualization and all effect-processing controls. Do not remove the current FX send pages until an equivalent, tested access path is implemented.

### GLOBAL organization

CONFIG currently has 17 linear pages spanning unrelated categories.

**Proposal:** present a short GLOBAL index (MIDI, USB, device, remote, morph, buttons, project/save, recording, diagnostics/about). Selecting a category opens the existing Elixir parameter pages. No setting is deleted or moved in storage.

### SOUND deep access

**Proposal:** keep the four existing sound groups visible and familiar. Add a clear list of the current voice's pages/parameters as a deep-access path, following XOX's contextual list pattern. The existing section order and parameter mappings remain intact in the first pass.

### PERF organization

Keep all four existing sets and all 30 pages. Borrow XOX's persistent orientation and live feedback so the performer can see the active set, page, selected track, and active performance effects without guessing.

## Approved screen standard: XOX layout + LXR-style parameter editing

**Status:** approved direction for implementation. This section extends the XOX navigation proposal; it does not authorize changes to audio/DSP behavior.

The screen must combine XOX's clear screen hierarchy with the focused parameter-editing approach discussed from the Erica Synths LXR-02.

### Ordinary parameter page

- Keep four simultaneously visible parameter controls, ordered left-to-right to match the four physical encoders.
- Each control must show a short readable name and its current value; show units or a range cue where they help interpretation.
- Keep the selected part/track, current section/page, and essential pattern/transport context visible.
- Use consistent spacing, typography, and value alignment so the four controls can be scanned quickly.
- Changing an encoder must provide immediate visual feedback without forcing a full-screen redraw.

### Focused parameter view

- Provide a focused view for the currently selected parameter, with a substantially larger value/readout and its full descriptive name.
- Preserve the parameter's actual range, units, scaling, and encoder behavior; this is a display/navigation change, not a remapping of sound controls.
- Show enough context to identify the owning part, section, and parameter page.
- Returning from focus view must restore the exact previous page, selected parameter, and editing context.
- The entry/exit gesture must be chosen only after the existing button-down/button-up and modifier behavior has been mapped. Do not silently repurpose a hardware shortcut.

### Contextual parameter pages

- Page contents follow the selected instrument/voice and functional section; irrelevant controls are not shown as empty placeholders.
- Preserve the existing Elixir parameter arrays, page availability rules, value ranges, locks, automation, and preset/save behavior.
- Keep sound creation and shaping first, followed by FX, MIX, and real-time performance controls, as defined above.
- Deep or infrequently used controls may be reached through contextual lists, but every existing function must retain a documented access path.

### Visual and firmware constraints

- XOX remains the visual/layout foundation; LXR-02 informs parameter focus and encoder-oriented editing, not a wholesale copy of its interface or hardware mapping.
- Keep the 240×240 display and Elixir's partial-redraw architecture. Invalidate only the regions that actually change.
- Keep the four-encoder strip consistent across ordinary parameter pages; focused view may enlarge the active parameter while retaining clear encoder feedback.
- Do not change DSP, synthesis/effect algorithms, parameter storage, sequence/generator behavior, project formats, or save formats as part of this UI stage.
- No existing mode, parameter, shortcut, or screen family is to be removed as a shortcut to simplification.

### Acceptance checks for this standard

- Four visible controls map unambiguously to the four encoders.
- Focus view displays the correct full parameter name/value and returns to the same editing context.
- All values and ranges match the original Elixir parameter definitions.
- Track/part, section/page, and essential transport/pattern context remain legible.
- Existing button shortcuts, modifier behavior, and parameter access paths remain available.
- Partial redraw behavior remains intact; no unnecessary full-screen redraw is introduced.


## Implementation sequence

1. Approve this screen-family map and the control-role rules.
2. Create a page-by-page mapping from every current Elixir page to its proposed family/list entry.
3. Design static screen layouts for HOME, PART, GEN/SEQ, FX/MIX, GLOBAL, SONG, and PERF.
4. Implement one screen family at a time, UI-only, with a commit after each completed and checked stage.
5. Verify all old parameter access paths, encoder mappings, button shortcuts, dialogs, and partial redraw behavior.
6. Build and run tests; report physical-device validation separately.

## Acceptance criteria

- XOX-style visual hierarchy and navigation clarity.
- All Elixir functions remain available.
- No DSP, engine, sequencer, generator, effect-processing, parameter-range, or save-format changes.
- No silent loss of a control path: every moved function has a documented replacement path.
- Existing physical controls remain useful and consistent.
- Every completed stage is committed and verified before moving on.

