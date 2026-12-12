# Git Worklog — Elixir clean baseline

## 2026-12-12 — Clean upstream baseline established

- Working repository: `glitch1981-cmyk/elixir`.
- Working branch: `main`.
- Upstream reference: `dmajka/elixir`, branch `main`.
- Verified HEAD in both repositories: `e58a672d8c6dbde8c0fe045ea5236f81b97a30cd`.
- The latest commit returned by GitHub for both repositories has the same SHA and commit message.
- Decision: use the user's `main` branch as the clean working baseline. Keep upstream unchanged.
- The previous `ui-cleanup` branch and its changes are not part of this baseline and must not be merged or used implicitly.
- This entry changes documentation only. No firmware source, DSP, sequencer, MIDI, storage, project/kit formats, USB, OTA, bootloader, BSP, hardware mappings, or scheduling were changed.

## Audit rules

1. Inspect the clean source before proposing changes.
2. Record findings and decisions here before implementation.
3. Preserve existing behavior and hardware mappings unless a specific, evidence-backed change is approved.
4. Separate navigation/UI findings from DSP and sequencer behavior.
5. Make small, reviewable Git commits; do not use local-only project changes as the working record.

## Next task

Begin a source-level audit of the original UI architecture on this exact baseline. Identify navigation modes, page definitions, physical input routing, display rendering, and test coverage. Do not modify source during the audit.


## 2026-12-12 — Resume checkpoint: visible UI hints

- Current working point: repository `glitch1981-cmyk/elixir`, branch `main`.
- Audit document: `docs/UI_ARCHITECTURE_AUDIT.md`.
- Completed through pass 3: structural UI map, physical-control/navigation behavior, and first comparison of visible hints against handlers.
- Confirmed finding: MIXER/CONFIG legend displays `VOICE / solo`, but ordinary track-key press toggles MUTE; SOLO requires `OCT- + VOICE`. This is a hint/label defect, not a handler defect.
- Existing test coverage verifies mute/solo behavior but does not directly verify the semantic content of the displayed hint.
- No firmware source or runtime behavior has been changed.
- Next action: continue the mode-by-mode hint audit in `ui_draw.c`, cross-check each displayed control hint against `ui.c` handlers and tests, and record only evidence-backed findings in the audit document.
- Resume rule: when the user says **“Гит”**, continue from this exact checkpoint on `main`; do not restart the audit, switch branches, or revive the deprecated `ui-cleanup` work.


## 2026-12-12 — UI improvement boundary confirmed

- Product direction confirmed by the user: improve clarity, navigation and visual organization as a cosmetic UI pass; do not redesign or replace the firmware's graphics system.
- Reuse the graphics primitives, drawing routines, layout capabilities, display dimensions and partial-redraw mechanisms already present in Elixir.
- Preserve every existing mode, function, parameter, control action, button/encoder mapping and interaction behavior.
- Do not change DSP, sequencer, MIDI, storage/formats, USB, OTA, bootloader, BSP, hardware mappings, timing or scheduling.
- No new heavyweight graphics framework, framebuffer expansion or unnecessary rendering architecture.
- Audit first; prepare a concrete, prioritized UI-only plan; obtain user approval before source changes.
- Validate visible changes with existing UI/render tests and add focused regression coverage where appropriate.
- This checkpoint is documentation-only; firmware source remains unchanged.


## 2026-12-12 — Audit correction recorded

- Rechecked the MIXER/CONFIG `VOICE / solo` label in its actual display context.
- The label appears in the OCT-/SHIFT-held overlay, where SOLO is the correct action. The previous pass-3 claim that this was a confirmed defect is withdrawn pending a separate check of the normal, non-shift screen.
- Clarified that `tests/render_test.c` validates audio rendering, while `tests/ui_test.c` drives the UI and captures framebuffer screenshots.
- No firmware source changes.


## 2026-12-12 — UI hint audit pass 4

- Rechecked the shift overlay in its actual context; MIXER/CONFIG `VOICE / solo` is correct while OCT- is held, so the earlier claim of a confirmed incorrect hint was withdrawn.
- Identified a separate confirmed discoverability gap: the normal MIXER/CONFIG view does not explain that track keys toggle MUTE. The handler is correct and existing UI tests verify it; the normal-state instruction is missing.
- Cosmetic candidate only: add a compact MUTE hint using existing text/help rendering. Preserve the modifier overlay's SOLO hint and all input behavior.
- Corrected the audit's test distinction: `tests/ui_test.c` captures UI framebuffer screenshots; `tests/render_test.c` is an audio-render test.
- Next: continue auditing the remaining mode-specific hints and labels before proposing a prioritized implementation plan.


## 2026-12-12 — UI hint audit pass 5

- Cross-checked visible action hints and labels against handlers for PATTERN, SONG, SAVE/LOAD, KEYS, PERF and inspected CONFIG pages.
- Confirmed those inspected hints are context-sensitive and consistent with the active input paths; no additional confirmed mismatch was found.
- The normal MIXER/CONFIG MUTE discoverability gap remains the only confirmed issue so far. OCT- + VOICE correctly indicates SOLO in the modifier overlay.
- Confirmed the existing renderer already provides the visual components needed for later cosmetic work; no new graphics framework is needed.
- Source files and runtime behavior remain unchanged.
- Next: finish remaining mode/page families and review navigation naming/crumb consistency before preparing the prioritized cosmetic-only change plan.



## 2026-12-12 — UI navigation audit pass 6

- Reviewed HOME/PATTERN, STEP, EUCLID, SOUND and FX page structures against the current UI source.
- Recorded the HOME-to-PATTERN-to-LOAD context-dependent navigation, STEP's four pages and LOCKS exception, and EUCLID's nine-page sequence with conditional generator controls and visualized subpages.
- Confirmed SOUND and FX page lists are intentionally dynamic: SOUND depends on the selected track/model and available sections; FX depends on the active bus and delay/filter configuration.
- No confirmed misleading label or parameter mapping was found in these inspected paths.
- Recorded the findings in `docs/UI_ARCHITECTURE_AUDIT.md`.
- No firmware source or runtime behavior changed.
- Next: finish the remaining navigation/crumb and cross-mode consistency review, then prepare the prioritized cosmetic-only plan for approval.



## 2026-12-12 — Cross-mode navigation audit pass 7

- Reviewed the navigation indicators used by SOUND, FX and CONFIG against the title/page indicators used by the other modes.
- Confirmed that crumb groups correspond to the existing sound-button families, FX page families and CONFIG setting groups; dynamic page counts follow the pages actually available.
- No confirmed crumb/order mismatch found. The different navigation presentations reflect different mode structures and should not be flattened into a single framework.
- Recorded the shared visual-grammar opportunity: make location, group, page and available action easier to read while preserving each mode's existing navigation model.
- The previously recorded normal MIXER/CONFIG MUTE discoverability gap remains the only confirmed actionable hint issue.
- Updated `docs/UI_ARCHITECTURE_AUDIT.md`; no firmware source or runtime behavior changed.
- Next: consolidate the audit findings into a prioritized, cosmetic-only proposal for review before any source edits.



## 2026-12-12 — MUTE hint layout constraint review

- Inspected the actual MIXER and CONFIG body layouts before proposing a location for the missing normal-state MUTE hint.
- MIXER's body is largely occupied by four vertical parameter cards; CONFIG uses its compact body for page-specific help, while LOAD/ABOUT use a full-height layout.
- Left the hint placement undecided. The proposal must compare restrained existing-renderer options and verify screenshots rather than forcing a new permanent help row.
- MUTE/SOLO input behavior remains out of scope and unchanged.
- No firmware source changes.



## 2026-12-12 — Cosmetic UI proposal prepared

- Consolidated the completed UI audit into `docs/UI_COSMETIC_PROPOSAL.md`.
- Priorities: (P1) normal-state MUTE discoverability in MIXER/CONFIG; (P2) clarify the shared meaning of title/group/page indicators without forcing a universal breadcrumb model; (P3) only evidence-backed wording consistency fixes.
- Defined strict UI-only boundaries, screenshot/test acceptance criteria, small reversible implementation steps and an explicit approval gate.
- The proposal is documentation only. No firmware source changes are authorized or made.
- Await user approval before any implementation.
