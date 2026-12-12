# Git worklog — Elixir UI cleanup

## Resume point

When the user says **"Гит" / "Git"**, resume this project from this file and the latest commit on `ui-cleanup`.

- Repository: https://github.com/glitch1981-cmyk/elixir
- Working branch: `ui-cleanup`
- Protected branch: `main` — do not modify or merge into it without explicit approval.
- Upstream reference: https://github.com/dmajka/elixir
- Current focus: reproduce the documented firmware toolchain, build, run render/UI tests, inspect generated 240 × 240 screen captures, then verify on a physical device. The cross-screen review is complete; see [UI_CROSS_SCREEN_REVIEW.md](UI_CROSS_SCREEN_REVIEW.md).
- Screen specifications: [UI_PART_SOUND_SCREEN.md](UI_PART_SOUND_SCREEN.md), [UI_FX_SCREEN.md](UI_FX_SCREEN.md), [UI_MIX_SCREEN.md](UI_MIX_SCREEN.md), [UI_PERF_SCREEN.md](UI_PERF_SCREEN.md), [UI_GEN_SCREEN.md](UI_GEN_SCREEN.md), [UI_SEQ_SCREEN.md](UI_SEQ_SCREEN.md), and [UI_HOME_PATTERN_SONG_SCREEN.md](UI_HOME_PATTERN_SONG_SCREEN.md), plus [UI_GLOBAL_CONFIG_SCREEN.md](UI_GLOBAL_CONFIG_SCREEN.md).

## Approved interface rules

- XOX is the layout/navigation reference; LXR-02 is the four-encoder parameter-editing reference.
- Preserve all Elixir features, sound engine, DSP, parameter meanings/ranges/mappings, presets, locks, automation, save/load and shortcuts.
- Four encoders rotate only; never depend on encoder press.
- Keep the 240 × 240 renderer's partial redraw and independent regions.
- SOUND keeps its native, contextual Elixir visualizer visible while editing. The active encoder is identified by the highlighted bottom card and its live value; do not replace the visualizer with a full-body Focus View.
- Preserve native oscillator, envelope, filter, LFO and other visualizers in `firmware/src/ui_viz.c`.
- Continue screen families in this order: SOUND, FX, MIX, PERF, GEN, SEQ, HOME/PATTERN/SONG, GLOBAL.
- Implement one screen family at a time; inspect source, document decisions, commit to `ui-cleanup`, and report build/device verification separately.

## Latest completed work

- Removed the transient full-body SOUND parameter panel so the original contextual visualizer remains visible during encoder turns.
- Kept the existing active-card highlight and value feedback.
- Removed obsolete `hot_sound` state and `draw_focus_parameter()`.
- Audited all native SOUND visualizer branches against `sound_sig()`. Fixed the OSC model-fallback path so MODEL parameters 2–4 and `morph_amt` invalidate the SOUND body when required.
- The fix is limited to the existing `R_BODY` signature; it preserves partial redraw and does not change DSP, parameter mapping, button mapping, or persistence.
- Implementation details and verification limits are recorded in [UI_PART_SOUND_SCREEN.md](UI_PART_SOUND_SCREEN.md).
- Audited the FX page list, parameter mappings, native visualizers, and partial-redraw signature. Renamed the final breadcrumb group from `SND` to `MIX` because it contains routing and all send pages.
- Added [UI_FX_SCREEN.md](UI_FX_SCREEN.md) with the source-grounded page map and constraints. FX label commit: `f3ef8320396925c41c53222d11e0b8ca7e2cd054`; FX specification commit: `a53d47a9f688c5b78912cbfa9a9e9c092c242866`.
- Audited all ten MIXER pages and their four-encoder mappings, bar/pan visualization, live voice peak marker, and partial-redraw signature. Updated only page titles so second pages disclose the global FX, reverb, delay, master, wet, and output controls they contain.
- Audited all 30 PERF pages, their four remembered navigation sets, ARP/SELECT/SHIFT+SEQ/SHIFT+ARP behavior, four-encoder parameter mapping, dedicated SPELLS/WANDER/LINKS bodies, live performance grid, and partial-redraw dependencies. Added [UI_PERF_SCREEN.md](UI_PERF_SCREEN.md). The audit found a discoverability issue in the four-set navigation, but no evidence justifying a change to parameter mappings or performance behavior.
- Audited the nine-page track sequencer family, all six generator choices, stored enum order versus UI order, contextual generator cards, NUDGE keep/rollback, ACTION-page operations, and grid/visualizer redraw paths. Clarified the GENERATOR page title so it identifies the active type and explicitly calls out NUDGE when generation is OFF. Added [UI_GEN_SCREEN.md](UI_GEN_SCREEN.md). The change is title-only; generator behavior and parameter mappings are unchanged.
- Audited SEQ's four STEP pages, separate track-level sequencer pages, step tap/hold behavior, lock editing and capacity, probability/conditions, flam/shift, ratchets/bounce/fade, note lengths, track length, and grid/LOCKS partial-redraw signatures. Fixed a display-only issue: 0% probability steps now use the same conditional outline as all values below 100%, instead of appearing fully active. Added [UI_SEQ_SCREEN.md](UI_SEQ_SCREEN.md). No sequencer behavior, values, storage, or controls changed. Source commit: `5f64ade3bbc00cab15a69957b63a65ef77b4332a`; SEQ specification commit: `e3e91ca3ecf104517f563187720727bc8f4337f9`.
- Audited HOME/PATTERN/SONG, the HOME-button navigation cycle, 32 pattern slots in two banks, copy/delete/save/load behavior, 64 songs with 64 rows, row repeat/insert/delete, and ROADS playback. Clarified HOME's title, added direct PLAYING/QUEUED/USED labels to the pattern browser, corrected its used-marker scan to cover all seven tracks and four bars, and added the corresponding 32-slot usage state to its partial-redraw signature. Added [UI_HOME_PATTERN_SONG_SCREEN.md](UI_HOME_PATTERN_SONG_SCREEN.md). No pattern/song engine, storage, button, or encoder semantics changed. UI commits: `fe16271d02be8e48aad37294732dad50c952b229` and `4195ea856d65ca05203af2cd23bf302103cf765a`; specification commit: `bf70638716a2c432fb4e9dbbd2b3e1e4bb474d55`.
- Added [UI_MIX_SCREEN.md](UI_MIX_SCREEN.md). MIX title commits: `4ebfff7f0411023b9be2bd756333bbf3092b5481` and `4f1fff0c1326cdb86618612db00a3dc82a7ebc42`; MIX specification commit: `2841602df2c6da6a3c0cefaa5d433d1d903660e4`.
- SOUND signature fix commit: `3f6b21412a7b11dbd093a17d4df16253a0770301`; SOUND audit documentation commit: `131f2f17b5ac91c48bf162c06360f0c14166a92e`.
- Audited all 17 GLOBAL/CONFIG pages, their six breadcrumb groups, GLO tap/hold navigation, MIDI input/output and Program Change settings, USB stem mix, remote channels/modes, device settings, LOAD diagnostics, About, and partial-redraw dependencies. Confirmed device settings are stored separately from project/session autosave in the A/B-protected settings object; writes are deferred until stopped and one second after the last change. Fixed the DEVICE help text so it explains all four visible controls (LEDS, AUTOSAVE, ACCEL, COLORS). Added [UI_GLOBAL_CONFIG_SCREEN.md](UI_GLOBAL_CONFIG_SCREEN.md). No settings, parameter mappings, shortcuts, MIDI behavior, persistence timing, or project format changed. Source commit: `3ac125478d1721e7a926615d0292846ec8254f3e`; audit documentation commit: `946d1e919d5fbb28188c50c8643335749daa8c43`.

## Cross-screen review — completed

- Added [UI_CROSS_SCREEN_REVIEW.md](UI_CROSS_SCREEN_REVIEW.md), covering shared titles/breadcrumbs, page mappings, encoder cards, contextual help, partial redraw, navigation constraints, and build/test readiness.
- Corrected encoder-card invalidation dependencies in `firmware/src/ui_draw.c`. Card signatures now account for delay type/sync, DJ filter type, delay/reverb routing for the LOOP display, selected modulation-link context, resolved morph-kit name, step-note lock state, and the current lock-list signature.
- These corrections address cases where the body region refreshed but a card label or formatted value could remain stale. They are display-only; parameter mappings, ranges, DSP, sequencing, persistence, and controls are unchanged.
- Clarified renderer comments to state that SOUND, FX, and CONFIG share the breadcrumb region.
- Source commits: `4c26056cc30e8a208ea17d0f2741e3876cd0e997` and `d4384062f349fb21aec1eacfed1c75f1af039407`; review document commit: `b1c02ad251ffb74dcf8ec4c29a8af589dfb34271`.

## Verification status

- Source changes were committed to `ui-cleanup`.
- Firmware compilation and physical-device testing have **not** been performed. GitHub Actions has no status checks for these commits; the repository release workflow runs only on `v*` tags, so do not create a tag merely to trigger a release build.
- No local firmware build environment is available in this workflow. Do not claim compilation or tests passed.
- Next step: reproduce the documented JieLi pi32v2 + AC79 SDK build environment, run the README's render_test and ui_test commands, inspect build/shots at 240 × 240, then arrange physical-device verification. Preserve current mappings and controls.

## Working rules

1. Start from the current `ui-cleanup` HEAD; do not create another branch.
2. Do not modify `main`.
3. Fetch current file contents before editing and preserve unrelated changes.
4. Keep commits small and descriptive.
5. Update this worklog and the relevant screen specification after each meaningful milestone.
6. Distinguish source inspection, successful compilation, automated tests, and physical-device verification. Never report one as another.


## Build environment check — 2026-12-12

Checked the execution environment available for this session before attempting a firmware build:

- Host: Linux x86-64.
- Python 3 is available; Pillow 12.3.0 and fontTools 4.63.0 are installed.
- The default JieLi toolchain is absent: `~/.jieli/toolchain/pi32v2/bin/clang`.
- The default AC79 SDK is absent: `~/fw-AC79_AIoT_SDK/cpu/wl82/tools/uboot.boot`.
- Docker is not installed/available.
- Direct GitHub access from the build container fails at DNS resolution, so the repository and vendor toolchain cannot be cloned/downloaded from this environment.

Result: the documented build cannot be run here. No firmware build, render test, UI test, screenshot inspection, or device test was attempted or passed. The blocker is the missing vendor toolchain and SDK, with no available Docker or outbound network route.

Resume when a Linux x86-64 build host has the JieLi pi32v2 toolchain and the tested AC79 SDK installed (or when a working Docker/network environment is available). Then run the documented build and tests in order; do not change source merely to bypass missing build infrastructure.

## Standalone UI/render CI — 2026-12-12

- Added `.github/workflows/ui-tests.yml` on `ui-cleanup`.
- The workflow runs on pushes to `ui-cleanup` and supports manual dispatch.
- It provisions Ubuntu 24.04 font dependencies, installs Python Pillow/fontTools, runs `tools/gen.sh`, compiles and runs `tests/ui_test.c` and `tests/render_test.c`.
- UI captures (240 × 240 PPM) and test logs are uploaded as the `elixir-ui-test-results` artifact for 14 days, including on failure.
- This workflow deliberately does not attempt the proprietary JieLi firmware build or installation. It provides an independent host-side validation path for the renderer, UI interactions, and audio render tests.
- Workflow commit: `2ea7d78a1e6c4490265b13167ad3d2a30b01cba8`.
- The workflow has been added but its first GitHub Actions run has not yet been inspected; do not treat the tests as passed until the run completes and its logs/artifact are reviewed.
- Next: inspect the Actions run for this commit, fix any environment or test failures without changing sound behavior, then review the generated screen captures.


## Standalone UI/render CI — verified, 2026-12-12 (run #3)

- GitHub Actions run #3 completed successfully on `ui-cleanup`: https://github.com/glitch1981-cmyk/elixir/actions/runs/48966155445
- Tested commit: `002aceabce642603ab316ef11528e007522cc368` (`test: correct mixer delay send page assertion`). The change in this commit is limited to `tests/ui_test.c`; the UI implementation, DSP, and `main` were not changed by the fix.
- Resource generation completed successfully: 13 tables generated (36,404 B RAM from 4,213 B packed), UI fonts (42,792 B), keycaps (5,757 B), and 85 factory kits.
- UI test completed: `ui_test: ok (357 shots)`.
- Render test completed: `render_test: ok`. This confirms the host-side render test ran; it is not a proprietary JieLi firmware build or a physical-device test.
- Downloaded and inspected artifact `elixir-ui-test-results` (2,732,607 bytes; artifact ID `16613586120`; retained until 2026-12-26). It contains 357 PPM screen captures and both test logs. All 357 captures are exactly 240 × 240 pixels.
- Inspected the mixer delay-send capture (`301-mixer-dly-send.ppm`), FX routing captures (`302-fx-routing.ppm`, `303-fx-routing-loop.ppm`, `304-fx-routing-dlyfx.ppm`), plus the related FX delay/send and mixer send/reverb captures. The rendered pages are present and legible at the expected resolution; no UI source change was indicated by this test failure.
- Root cause of the initial run failure was a stale assertion in `tests/ui_test.c`: it used the wrong mixer title slot and expected `MIXER: DLY SEND` instead of the established `MIX: DLY SEND` title. Corrected in commit `002acea`; the UI itself was left unchanged.
- The earlier CI note above stating that the first run had not yet been inspected is superseded by this completed verification.

## Remaining verification boundary

- Host-side resource generation, UI tests, render tests, and screenshot artifact inspection are now complete and passing on run #3.
- The proprietary JieLi pi32v2 + AC79 firmware build, firmware installation, and physical FM-1 device verification remain unperformed. Do not report the host-side CI as a device build or hardware test.
- Next: continue the interface work on `ui-cleanup`, preserving the approved XOX navigation / LXR-02 four-encoder rules and existing DSP behavior. Re-run this workflow after any subsequent UI changes.


## PERF navigation clarity — 2026-12-12

- Updated the existing PERF title strip in `firmware/src/ui_draw.c`: a left-side `ARP 1/4` … `ARP 4/4` chip identifies the active remembered set; a `SEL` label is placed beside the existing within-set page count/dots.
- Kept the existing page title between the two navigation indicators. This makes the two existing actions discoverable: ARP changes set; SELECT changes page.
- No navigation logic, page memory, parameter mappings, encoder behavior, key/LED meanings, DSP, sequencer, storage, or persistence was changed.
- The change uses the existing title region and redraw path only; the four encoder cards and body layout are untouched.
- Source commit: `8d21c366de75fef53a283b9cfd63e974ab294a5c`; PERF specification commit: `784f95161b2bc702a9725ae8d3e684fe770687bb`.
- Verification is pending: GitHub Actions should run on the source update. Review the new PERF screenshots and both test logs before calling this milestone passed. The JieLi firmware build and physical FM-1 verification remain separate and unperformed.


## PERF indicator visual correction — 2026-12-12

- Run #7 on commit `e7298a2e6614de4de7f1f89b21c3c8be1251c681` completed successfully: resource generation, `ui_test: ok (357 shots)`, and `render_test: ok`.
- Downloaded and inspected artifact `elixir-ui-test-results` (artifact ID `16613855762`). All 357 PPM captures are 240 × 240.
- Screenshot review found that the new PERF set chip displayed `ARP...`: the fixed 33-pixel text-fit width truncated the intended set number. Automated tests did not catch this visual defect.
- Corrected `draw_title()` to size the chip from the actual `AF_S` text width, draw the complete set label, and position the page title after the chip. Navigation behavior and all parameter/DSP paths remain unchanged.
- Source correction commit: `c462647d2007b58c2965cb05574339e0e3d011e9`.
- The correction's UI/render CI and updated PERF screenshots are pending. Do not call the correction verified until its run and artifact are inspected.
- JieLi firmware build, installation, and physical FM-1 verification remain unperformed.


## PERF indicator correction verified — 2026-12-12

- Source commit `c462647d2007b58c2965cb05574339e0e3d011e9` passed GitHub Actions run #8: [run 48985717156](https://github.com/glitch1981-cmyk/elixir/actions/runs/48985717156).
- Resource generation, UI test, render test, and artifact upload all completed successfully.
- Artifact `elixir-ui-test-results` (`16621402602`) contains exactly 357 PPM screenshots plus `ui_test.log` and `render_test.log`; both logs end with `ui_test: ok (357 shots)` and `render_test: ok`.
- Inspected all 13 PERF/PERFORM captures. The set chip now consistently displays the complete `ARP 1/4` label without truncation; the page title and `SEL` indicator remain separated and readable across the captured PERF pages.
- The earlier docs-only push also completed run #9 successfully; source validation is run #8 on the exact UI-fix commit.
- Host-side UI/render verification is complete for this correction. JieLi firmware build, installation, and physical FM-1 verification remain outstanding.


## PERF specification status synchronized — 2026-12-12

- Replaced the stale pending-verification note in `docs/UI_PERF_SCREEN.md` with the verified result from run #8 and the inspection of all 13 PERF/PERFORM screenshots.
- No firmware source changed in this documentation-only update.
- Next UI design gate: audit the panel input event model and the complete button press/release contract before assigning any focused-parameter-view gesture. Encoder press is not available; no existing shortcut may be silently repurposed.


## PERF page-marker wording — 2026-12-12

- Source audit of `firmware/src/panel.c` and `firmware/hal/fm1_input.h` confirmed that SELECT is a rotary encoder role; the physical SEL button is a separate matrix button mapped to SOUND's filter group.
- The previous PERF title marker `SEL` was therefore ambiguous. Changed both PERF title-rendering cases to `PG`, which labels the page counter rather than implying a button action.
- Source commit: `f93bb59dfb000b7878fc299b35b6399f8545a641`.
- No input handling, encoder mapping, button mapping, navigation, parameter data, or DSP changed. CI and screenshots are pending.
- Input hardware audit: the FM-1 HAL defines seven quadrature encoders and a separate debounced key/button matrix; encoder signals are decoded as rotation steps, with no encoder-press event exposed. Focus-view navigation must therefore use an existing panel button only if a collision-free gesture is proven; otherwise retain ordinary four-card editing and do not invent an encoder click.


## PERF page marker verified — 2026-12-12

- Source commit `f93bb59dfb000b7878fc299b35b6399f8545a641` passed GitHub Actions run #14: [run 48988047793](https://github.com/glitch1981-cmyk/elixir/actions/runs/48988047793).
- The run's exact tested SHA matches the source commit. Resource generation, `ui_test`, `render_test`, and artifact upload all completed successfully.
- Artifact `elixir-ui-test-results` (ID `16621978727`) was downloaded. It contains 357 PPM screenshots plus `ui_test.log` and `render_test.log`; both logs end with `ui_test: ok (357 shots)` and `render_test: ok`. All 357 captures are 240 × 240.
- Reviewed all 13 PERF/PERFORM captures, including pages 1–10 and density/LFO3 variants. `PG` is readable beside the within-set page counter; no visible clipping or overlap was found. The page counter and set label remain intact.
- Updated `docs/UI_PERF_SCREEN.md` to record the verified result. No further source change was needed.
- This completes host-side UI/render verification for the `PG` wording change. The proprietary JieLi firmware build, installation, and physical FM-1 verification remain outstanding.
- Next: continue the UI roadmap from the cross-screen review, choosing the next small source-grounded clarity issue. Do not invent encoder-press behavior or repurpose a panel button without a complete collision audit.


## FX/MIX send-page context — verified — 2026-12-12

- Source commit `e909204ca0dec38d13a4cdb035fac3a5a14593dd` passed GitHub Actions run #19: [run 48998342756](https://github.com/glitch1981-cmyk/elixir/actions/runs/48998342756). The run tested the exact source SHA.
- Resource generation, `ui_test`, `render_test`, and artifact upload all completed successfully. Logs report `ui_test: ok (357 shots)` and `render_test: ok`.
- Downloaded artifact `elixir-ui-test-results` (ID `16626298493`): 357 PPM captures plus both logs. Reviewed the FX send, mixer send, and routing captures at 240 × 240; the `MIX:` title is legible without visible clipping or overlap in the reviewed pages.
- No test failure or source correction was required. The UI source change remains title-only; both FX and MIX send access paths remain available.
- Host-side UI/render verification is complete for this change. The proprietary JieLi firmware build, installation, and physical FM-1 verification remain outstanding.


## FX/MIX send-page context — 2026-12-12

- Audited the duplicate send mappings in `P_FX` and `P_MIXER`: both expose the same six per-voice FX, delay, and reverb sends. Their second pages also include the corresponding global wet/level/output controls.
- Kept both access paths. The navigation proposal identifies MIX as the primary channel-level mixing workspace, but removing FX send pages would violate the no-lost-access-path rule until a replacement overview is designed and tested.
- Updated the six FX send-page title strings in `firmware/src/ui_draw.c` to add a `MIX:` prefix. This signals the shared mixing context while preserving their current editability and page order.
- Source commit: `e909204ca0dec38d13a4cdb035fac3a5a14593dd`.
- No parameter arrays, values, routing, DSP, input handling, button assignments, or encoder mappings changed. GitHub Actions UI/render verification and screenshot review are pending.


## MIX navigation and control audit — 2026-12-12

- Completed a second source pass over SELECT page navigation, the four encoder edit path, track selection/mute/solo shortcuts, GLO entry/return behavior, mixer card labels/colors, live volume peak and pan center markers, and the two distinct master-level controls.
- Confirmed SELECT rotation traverses the ten existing MIX pages; the four right encoders edit the exact four `P_MIXER` entries left-to-right; blank `VP_NONE` slots remain blank. No encoder-press behavior is assumed.
- Confirmed existing shortcuts: ALGORITHM selects track; track keys mute in GLO modes; SHIFT+GLO solos; GLO opens MIX from other modes, MIX tap advances to CONFIG, and a held GLO peek returns to the previous mode/page.
- Confirmed `VP_MASTER` (internal master level) and `VP_MVOL` (output volume) are distinct source parameters and must not be merged.
- No evidence-backed UI or input defect was found; no firmware source or behavior changed. Details are in [UI_MIX_SCREEN.md](UI_MIX_SCREEN.md).
- This milestone is source/documentation audit only. It does not claim a new build, test run, artifact inspection, or physical-device verification.


## Cross-mode navigation audit — 2026-12-12

- Audited HOME, SEQ, ARP, FX, EDIT, ENV, SCL, LFO, GLO and SAVE key paths in `firmware/src/ui.c`, including SHIFT variants, mode entry, page-memory restoration, GLO release handling, and the 400 ms peek threshold.
- Recorded the source-verified navigation matrix and five discoverability observations in [UI_CROSS_SCREEN_REVIEW.md](UI_CROSS_SCREEN_REVIEW.md).
- No navigation logic defect was proven. The issue is discoverability: several panel controls are context-sensitive or dual-purpose and are learned rather than explained on-screen.
- No firmware source, button assignment, mode transition, page-memory behavior, SHIFT shortcut, DSP, or sequencer behavior changed. Documentation-only milestone; no new CI/build/device verification is claimed.
- Next: evaluate a compact contextual navigation hint using existing title/breadcrumb/help regions, one mode at a time. Preserve the 240 × 240 layout, encoder cards, and all existing controls.


## Contextual navigation hint design audit — 2026-12-12

- Reviewed HOME, PATTERNS, SEQ, and PERF rendering before adding any new hint UI.
- HOME has no spare help region without covering the sequencer grid or encoder cards; PATTERNS already explains its copy/paste/delete gestures. SEQ has multiple body types, so hints must be page-aware. PERF already carries ARP-set/page indicators and several operation-specific body hints.
- Decision: do not add a generic persistent hint strip. Identify a specific undiscoverable action and reuse existing title/body space only when it can be explained without hiding content. No source or behavior changed.
- Details: [UI_CROSS_SCREEN_REVIEW.md](UI_CROSS_SCREEN_REVIEW.md).
- Source/design audit only; no new CI, firmware build, or physical-device verification is claimed.


## GLOBAL navigation discoverability audit — 2026-12-12

- Rechecked CONFIG's 17-page source map, `P_CONFIG`, breadcrumb grouping, and SELECT rotation path.
- Confirmed that SELECT traverses all 17 pages linearly; breadcrumb labels (SEQ, MIDI, OUT, USB, DEV, SYS) are visual group indicators, not category selectors. The page order and GLO/page-memory behavior are valid, but category switching has no direct path.
- Recorded a candidate for the next UI design stage: a compact GLOBAL category index/jump using only existing controls, with no change to parameter pages, mappings, persistence, or GLO hold/tap behavior. No gesture is assigned yet; button collision and 240 × 240 layout must be audited first.
- Details: [UI_GLOBAL_CONFIG_SCREEN.md](UI_GLOBAL_CONFIG_SCREEN.md).
- Documentation-only source audit. No firmware source, CI, build, screenshot, or physical-device verification changed or is claimed.


## Canonical working repository confirmed — 2026-12-12

- The user confirmed that all Elixir UI analysis and implementation must take place in the user's clean fork, not in the separate Felucca BSP repository.
- Canonical repository: `glitch1981-cmyk/elixir`, fork parent `dmajka/elixir`.
- Canonical working branch: `ui-cleanup`. Its verified HEAD at this checkpoint is `cb44183d0b118f67c80aacd7e3e5bf527e718b38`.
- Fork `main` remains at upstream baseline `e58a672d8c6dbde8c0fe045ea5236f81b97a30cd`. Compare `main...ui-cleanup`: 89 commits ahead, 0 behind. The existing UI branch already contains the screen inventories/proposals, worklog, host UI test workflow, and a small number of UI presentation changes; preserve this work and continue from the latest worklog entry rather than creating a duplicate branch or restarting the audit.
- Current last documented design checkpoint: GLOBAL/CONFIG navigation discoverability audit. SELECT traverses 17 pages linearly; breadcrumbs are visual groups, not direct category selectors. A category index/jump remains only a candidate. No gesture has been approved; first audit every possible control collision and confirm a layout that fits 240×240.
- The UI source branch has prior host-side UI/render CI results recorded in this worklog. Do not confuse those results with a proprietary JieLi firmware build or physical FM-1 verification.
- From this checkpoint onward, all Elixir UI docs, tests and source changes belong in `glitch1981-cmyk/elixir:ui-cleanup`. Keep the original `dmajka/elixir` unchanged and keep Felucca BSP as a separate hardware foundation; do not use its analysis branch as the UI work repository.
- This entry is documentation-only. No firmware source or behavior changed.


## CONFIG category-jump control contract audit — 2026-12-12

- Audited the complete panel role map and the SELECT rotation path in `ui_input()`, including button press/release handling, the 400 ms GLO hold, and CLEAR/browser/dialog precedence.
- Confirmed SELECT is rotation-only (no encoder press); ALGORITHM, PRESETS and K1–K4 have separate existing roles. All physical panel buttons are already assigned; do not assume a free button.
- Found one additive candidate with no existing CONFIG-specific meaning: SHIFT + SELECT rotation. In CONFIG only, it could cycle the six existing breadcrumb groups and land on their first pages (SEQ 0, MIDI 1, OUT 6, USB 9, DEV 11, SYS 15). Ordinary SELECT would continue to traverse all 17 pages. If CLEAR is open, its current SELECT target selection must retain precedence.
- This is a proposal, not an implementation or an approved reassignment. No gesture has been committed to firmware. Await explicit approval of this exact interaction before source changes.
- Full control contract, category boundaries, edge cases and required tests are recorded in [UI_GLOBAL_CONFIG_SCREEN.md](UI_GLOBAL_CONFIG_SCREEN.md).
- Documentation-only change. No source, DSP, sequencer, parameter, settings, MIDI, GLO behavior, or BSP code changed. No new CI/build/device validation is claimed.
