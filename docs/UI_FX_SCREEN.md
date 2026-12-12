# FX screen family — interface specification

**Status:** source-audited; send-page ownership cue implemented and host-side UI/render CI verified (run #19).  
**Branch:** `ui-cleanup`  
**Scope:** display and navigation labels only. Preserve the FX engine, routing, parameter meanings, values, and encoder mappings.

## Existing screen structure

The FX mode already uses the approved shared screen geometry:

- 24 px status header.
- 20 px title row with the active FX page name.
- 24 px breadcrumb row showing the six FX groups and page dots.
- Native visualizer in the remaining body area.
- Four 60 × 68 px parameter cards, each mapped left-to-right to one rotary encoder.

The FX renderer dispatches to native Elixir visualizers. Keep these visualizations; do not replace them with generic meters or decorative graphs.

## Page families and parameter mapping

The logical FX page list is dynamic. It contains up to 18 entries; optional pages are included only when their effect type makes them relevant.

| Group | Pages / behavior | Encoder mapping |
|---|---|---|
| REVERB | Reverb model and character | Type, Size, Damping, Level |
| FX BUS | Bus enable/type and selected effect parameters | Type, Dry/Wet, Sub, then type-specific P1–P4 |
| DELAY | Main delay, secondary controls, tape/granular controls when applicable | Delay type, sync, time, level; then tone, echo-to-reverb, feedback, band; optional wow, saturation, density, pitch |
| DIRT | Bus and master dirt | Bus dirt, master dirt type, master dirt amount |
| MASTER | DJ/master filter, optional RING second page, master compressor and sidechain | Existing page-specific filter/compressor parameters |
| MIX | Routing plus per-track FX, delay, and reverb sends | Existing route and send parameters, six voices across paired pages |

The source of truth remains `P_FX`, `fx_shown()`, and `page_params()`. Never hard-code a simplified mapping in the renderer.

## Navigation clarity change

The former last breadcrumb label was `SND`, but that group contains both ROUTING and all three send families. Rename that breadcrumb to `MIX` so the group describes the broader signal-mixing function.

The individual page titles remain explicit: ROUTING, FX SEND, DELAY SEND, and REVERB SEND. This is a label-only change; no page order or button behavior changes.

## Redraw and live feedback

The current FX body signature already tracks:

- FX type, algorithm-specific P1–P4 values, and dry/wet.
- Reverb type, size, damping, and level.
- Delay type, time, feedback, tone, level, band, wow, saturation, glitch/density, pitch, sync tempo, and routing.
- Dirt and master dirt parameters.
- Master filter state and RING-specific settings.
- Master compressor threshold, ratio, attack/release, source, gain reduction, and sidechain source hits.
- Per-voice FX, delay, and reverb sends.

The delay visualizer advances at 20 frames per second while its animated page is visible. Preserve this behavior. The FX body is drawn through the existing partial body region beneath the crumbs; ordinary FX edits must not force a full-screen redraw.

## Implementation constraints

- Four encoders rotate only; no encoder-press interaction.
- Keep the existing dynamic page list and conditional pages.
- Keep all four parameter cards and their current source-defined mappings.
- Preserve page dots and the six breadcrumb groups.
- Do not change DSP, routing math, parameter ranges, preset data, persistence, shortcuts, or hardware input behavior.
- Implement only one small screen-family change at a time, then update this specification and the Git worklog.

## Source audit record — 2026-12-12

Inspected `firmware/src/ui.c`, `firmware/src/ui_draw.c`, and `firmware/src/ui_viz.c` on `ui-cleanup`.

- Confirmed 18 possible FX pages with conditional inclusion for bus parameters, GRAIN/TAPE delay controls, and the RING filter's second page.
- Confirmed all pages use the shared four-card parameter renderer and existing page-to-parameter table.
- Confirmed the native REVERB, FX BUS, DELAY, ROUTING, DIRT, DJ FILTER, and MASTER COMPRESSOR visualizers.
- Confirmed the FX body signature tracks the values used by those visualizers, including animated delay frames and compressor gain reduction / sidechain hits.
- Changed only the last breadcrumb label from `SND` to `MIX` because it groups routing and all sends.
- Source commit: `f3ef8320396925c41c53222d11e0b8ca7e2cd054`.
- No firmware build or physical-device test has been performed.


## Send-page ownership cue — 2026-12-12

The FX mode retains its existing send pages and all four editable cards. Their titles now begin with `MIX:` (`MIX: FX SEND`, `MIX: DELAY SEND`, `MIX: REVERB SEND`, with the existing 1/2 and 2/2 suffixes). This makes the shared MIX ownership visible while the user is browsing effect processing in FX.

The change is title text only. FX send pages remain available and editable; MIX retains its matching channel-oriented pages. No page order, parameter array, routing, encoder mapping, DSP, or button behavior changed. Host-side UI/render verification is pending.


## Send-page ownership cue — verification — 2026-12-12

- Source commit `e909204ca0dec38d13a4cdb035fac3a5a14593dd` passed GitHub Actions run #19: https://github.com/glitch1981-cmyk/elixir/actions/runs/48998342756. The run tested the exact source SHA.
- Resource generation, `ui_test`, `render_test`, and artifact upload all completed successfully. `ui_test.log` ends with `ui_test: ok (357 shots)`; `render_test.log` ends with `render_test: ok`.
- Downloaded artifact `elixir-ui-test-results` (ID `16626298493`): 357 PPM captures plus both logs. Reviewed the FX send, mixer send, and routing captures at 240 × 240. The `MIX:` send-page title is legible; no clipping or overlap was visible in the reviewed pages.
- This verifies host-side UI/render behavior only. The proprietary JieLi firmware build, installation, and physical FM-1 verification remain outstanding.
