# Git worklog — Elixir UI cleanup

## Resume point

When the user says **"Гит" / "Git"**, resume this project from this file and the latest commit on `ui-cleanup`.

- Repository: https://github.com/glitch1981-cmyk/elixir
- Working branch: `ui-cleanup`
- Protected branch: `main` — do not modify or merge into it without explicit approval.
- Upstream reference: https://github.com/dmajka/elixir
- Current focus: Elixir-native SOUND visualizations and the XOX/LXR-inspired interface cleanup.
- Latest source-of-truth screen specification: [UI_PART_SOUND_SCREEN.md](UI_PART_SOUND_SCREEN.md).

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

## Verification status

- Source changes were committed to `ui-cleanup`.
- Firmware compilation and physical-device testing have **not** been performed for this change. Do not claim they passed.
- Next step: compile the current `ui-cleanup` branch and run available automated/UI tests. If no suitable build environment is available, record that limitation and proceed to the FX screen-family source audit without claiming build or device verification.

## Working rules

1. Start from the current `ui-cleanup` HEAD; do not create another branch.
2. Do not modify `main`.
3. Fetch current file contents before editing and preserve unrelated changes.
4. Keep commits small and descriptive.
5. Update this worklog and the relevant screen specification after each meaningful milestone.
6. Distinguish source inspection, successful compilation, automated tests, and physical-device verification. Never report one as another.
