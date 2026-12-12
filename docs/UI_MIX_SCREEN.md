# MIX screen family — interface specification

**Status:** source-audited; second-page context labels implemented.  
**Branch:** `ui-cleanup`  
**Scope:** MIX/MIXER display and navigation clarity only. Preserve the mixer engine, routing, parameter meanings, values, and encoder mappings.

## Existing screen structure

MIX is the global mixer mode (`M_MIXER`), opened with the existing GLO control. It uses ten pages grouped into five pairs:

1. Voice volume
2. Voice pan
3. FX sends
4. Delay sends
5. Reverb sends

Each page retains the shared 240 × 240 layout: status header, title, mixer bar/pan visualization, and four bottom parameter cards mapped left-to-right to the four rotary encoders.

## Source-of-truth page map

The page mapping remains `P_MIXER[10][4]` in `firmware/src/ui.c`. Do not duplicate or simplify it in drawing code.

| Page | Four encoder parameters | What the title communicates |
|---|---|---|
| Volume 1/2 | Voices 1–4 volume | MIX: VOLUME |
| Volume 2/2 | Voices 5–6 volume, FX dry/wet, Master | MIX: VOL + FX/MASTER |
| Pan 1/2 | Voices 1–4 pan | MIX: PAN |
| Pan 2/2 | Voices 5–6 pan, reverb level, reverb size | MIX: PAN + REV |
| FX Send 1/2 | FX send for voices 1–4 | MIX: FX SEND |
| FX Send 2/2 | FX send for voices 5–6, FX dry/wet | MIX: FX SEND + WET |
| Delay Send 1/2 | Delay send for voices 1–4 | MIX: DLY SEND |
| Delay Send 2/2 | Delay send for voices 5–6, delay level | MIX: DLY SEND + LVL |
| Reverb Send 1/2 | Reverb send for voices 1–4 | MIX: REV SEND |
| Reverb Send 2/2 | Reverb send for voices 5–6, reverb level, output volume | MIX: REV SEND + OUT |

The two master-related controls are distinct in the source: `VP_MASTER` reads `master_q12`; `VP_MVOL` is the output volume (`out_vol`). Keep their existing parameter identities and behavior.

## Visualization and redraw

The existing mixer visualization is deliberately parameter-aware:

- Voice volume and sends use each voice's track color.
- Pan is drawn from the center line toward the selected side.
- Voice-volume pages include the live voice peak marker.
- Global parameters use the theme color and their actual parameter names.
- The renderer reads the same four entries returned by `page_params()`; the four cards and the main visualization therefore stay aligned.
- `mixer_sig()` includes all four active page parameter values and adds the live peak for voice-volume controls.
- MIX redraws through the existing body region. Preserve partial redraw; do not force a full-screen redraw for normal parameter turns.

## Implemented clarity change

The old title named only the page family, e.g. `MIXER: PAN (2/2)`, even though the second page also exposed global reverb controls. The same pattern occurred on the other second pages.

Titles are now page-specific so the extra global controls are visible in the page context:

- `MIX: VOL + FX/MASTER`
- `MIX: PAN + REV`
- `MIX: FX SEND + WET`
- `MIX: DLY SEND + LVL`
- `MIX: REV SEND + OUT`

The existing (1/2) / (2/2) marker, overall page count, page order, four encoder mappings, and all button behavior remain unchanged.

## Constraints

- Four encoders rotate only; no encoder-press behavior.
- Do not alter `P_MIXER`, `page_params()`, parameter ranges, mixer/DSP code, send routing, or persistence.
- Keep the live voice peak marker and pan center reference.
- Preserve GLO navigation, mute/solo shortcuts, and all existing track-selection behavior.
- Do not move FX, delay, reverb, or output controls to new pages in this UI-only pass.

## Source audit record — 2026-12-12

Inspected `firmware/src/ui.c` and `firmware/src/ui_draw.c` on `ui-cleanup`.

- Confirmed five two-page groups and all ten `P_MIXER` mappings.
- Confirmed the renderer uses the exact `page_params()` entries for the four cards and visualization.
- Confirmed `mixer_sig()` tracks all four current values and the live voice peak on volume pages.
- Confirmed pan, voice volume, and send bars are drawn by the existing mixer renderer; no generic or fabricated visualizer is needed.
- Found that second-page titles hid the global parameters included alongside voices 5–6. Added page-specific title text only; no parameter mapping or audio behavior changed.
- Source commits: `4ebfff7f0411023b9be2bd756333bbf3092b5481` and `4f1fff0c1326cdb86618612db00a3dc82a7ebc42`.
- No firmware build or physical-device test has been performed.


## Shared send access context — 2026-12-12

FX and MIX intentionally continue to expose the same per-voice send parameter arrays. MIX is the dedicated channel-balance workspace; FX keeps its send access alongside effect processing and routing. To make this relationship clearer without removing either access path, the FX send-page titles now carry a `MIX:` prefix. The MIX page titles and all mappings remain unchanged.


## Navigation and control audit — 2026-12-12

A second source pass checked the actual input path and the visible mixer control labels:

- SELECT encoder rotation moves through the ten MIX pages in order and clamps at the first/last page; there is no encoder press action.
- The four right-side encoders edit the four entries from the existing `P_MIXER` row, left-to-right. Empty `VP_NONE` slots are intentionally blank; no hidden fifth control is implied.
- ALGORITHM encoder rotation selects the track. Track keys retain their GLO-mode mute behavior; SHIFT+GLO solos the selected track. These are existing Elixir controls, not new MIX-specific assignments.
- GLO from another mode opens MIX; tapping GLO while in MIX opens CONFIG. Holding GLO from a mode that was peeked returns to that prior mode/page. Existing behavior is retained.
- MIX bar labels are the corresponding voice abbreviations in track colors. Global controls use their own parameter names and theme color. Voice volume bars retain the live peak marker; pan bars retain the center reference.
- `VP_MASTER` and `VP_MVOL` are distinct controls: the former reads the internal master level (`master_q12`), while the latter reads output volume (`out_vol`). Their existing separate page positions are preserved.

Result: no source defect or safe, evidence-backed interaction change was found in this pass. The current ten-page structure is internally consistent with the input model and existing Elixir shortcuts. No firmware source, DSP, parameter mapping, input assignment, or behavior changed. This is a source/documentation audit only; the previous UI/render CI result remains the latest automated verification.
