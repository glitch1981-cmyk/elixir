# Cosmetic UI improvement proposal

Status: proposal only — awaiting explicit approval.
Target: `glitch1981-cmyk/elixir`, branch `main`.
Scope: presentation and discoverability only. No source changes are authorized by this document.

## Objective

Make the existing Elixir interface easier to understand during live use while preserving every original function, control mapping, page, parameter, and runtime behavior.

## Non-negotiable boundaries

- Reuse the current renderer, fonts, palette, drawing primitives, layout regions and partial-redraw/signature mechanism.
- Do not add a graphics framework, framebuffer, display mode, or new input abstraction.
- Do not change button/encoder mappings, modifier semantics, navigation behavior, parameter ranges, DSP, sequencing, MIDI, storage, project/kit formats, USB, OTA, bootloader or BSP.
- Do not remove, merge, hide or simplify existing features.
- Keep each approved change small, isolated and reversible.
- No firmware edit until the user explicitly approves this proposal.

## Prioritized proposal

### P1 — Teach the normal-state MUTE action in MIXER and CONFIG

Evidence: ordinary track-key presses toggle MUTE in MIXER/CONFIG; holding OCT- and pressing the same track key performs SOLO. The held-modifier overlay already says SOLO correctly, but the normal screen does not teach MUTE.

Proposal:
- Add a compact, context-specific MUTE instruction to the normal MIXER and CONFIG presentation.
- Preserve the OCT- overlay's SOLO wording exactly in meaning.
- Do not alter the mute/solo handlers or state.
- Choose the final location only after comparing title-area and body-edge treatments against the existing 240x240 screenshots. MIXER's body is already occupied by parameter cards; CONFIG uses its body for explanatory help, so a new permanent help row is not assumed.

Acceptance:
- A user can discover the normal MUTE action without first holding SHIFT.
- The SHIFT-held SOLO instruction remains correct and visible in its current context.
- Existing mute/solo behavior tests continue to pass.
- Add focused UI assertions and before/after screenshots for normal MIXER, normal CONFIG and SHIFT-held overlays.

### P2 — Clarify the shared meaning of navigation indicators

Evidence: SOUND, FX and CONFIG use group crumbs plus page dots; other modes use title text and page dots or a numeric page count. These are intentional mode-specific structures, not a defect.

Proposal:
- Review wording and visual hierarchy so title = current page/context, crumb = page family/group, dots/count = position within the available pages.
- Only adjust existing text, labels, spacing or emphasis where a screenshot demonstrates ambiguity.
- Preserve dynamic page availability in SOUND and FX; do not imply that every track/effect has the same page list.
- Do not force all modes into a universal breadcrumb bar.

Acceptance:
- Current group/page remains understandable when switching tracks, models or FX types.
- Existing page order and dynamic page filtering are unchanged.
- Screenshot checks cover representative static and dynamic page families.

### P3 — Consistency pass for context-sensitive action wording

Evidence: the audited PATTERN, SONG, SAVE/LOAD, KEYS, PERF, STEP and EUCLID labels inspected so far match their corresponding input paths. In particular, STEP's LOCKS page and EUCLID's conditional ACTION page are intentional exceptions.

Proposal:
- Make only evidence-backed wording/spacing adjustments if a screenshot reveals inconsistent terminology or a hidden action.
- Retain correct contextual prompts such as EUCLID's OCT+ action title and PATTERN's confirmation prompts.
- No speculative renaming or broad label rewrite.

Acceptance:
- Every displayed action remains consistent with the active input handler and modifier state.
- No control behavior changes.

## Implementation sequence after approval

1. Capture baseline screenshots and run the existing UI test suite.
2. Implement P1 as one isolated cosmetic commit; run focused assertions and the full UI test suite.
3. Review P2 using representative screenshots; implement only approved, demonstrated improvements.
4. Apply P3 only where a concrete mismatch is demonstrated.
5. Run the repository's full CI checks and inspect the final diff.
6. Update `docs/UI_ARCHITECTURE_AUDIT.md` and `docs/GIT_WORKLOG.md` after each stage.

## Validation and rollback

- Use `tests/ui_test.c` for simulated controls, UI assertions and 240x240 PPM captures.
- Use `tests/render_test.c` only for audio-render regression coverage; it is not a UI screenshot test.
- Run the repository CI workflow and preserve its actual results in the worklog.
- Reject any change that alters input behavior, parameter values, DSP output, sequencer behavior or persistent data.
- Keep each visual change in a separate commit so it can be reverted independently.

## Approval gate

This document records a proposed sequence, not permission to edit firmware. Wait for the user's approval before changing any source file.
