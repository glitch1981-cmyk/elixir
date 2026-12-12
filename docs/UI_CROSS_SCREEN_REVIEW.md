# UI cross-screen consistency review

## Scope

Final cross-screen review of the Elixir UI after the SOUND, FX, MIX, PERF, GEN, SEQ, HOME/PATTERN/SONG, and GLOBAL/CONFIG screen-family audits.

Reviewed the shared 240 × 240 renderer, screen titles and page context, breadcrumbs, four encoder-card labels and values, partial-redraw signatures, contextual help, page parameter tables, and the documented button/navigation constraints.

## Findings and corrections

The review found that the main body and encoder cards do not share one redraw signature. Several card labels or formatted values depend on context outside the parameter's raw value. The body could redraw correctly while an affected card remained visually stale.

Updated `firmware/src/ui_draw.c` so the encoder-card signature also tracks the display context used by the card formatter:

- Delay type and sync mode, for Grain/Tape/normal delay labels and time/value formatting.
- DJ filter type, for the RING-specific filter label and value formatting.
- Delay/reverb routing, for the `PAR_ECHOREV` card's LOOP indication.
- The selected modulation link and its stored fields, for the link-dependent `VP_LAMT` value.
- The resolved morph-kit name, for the `VP_MKIT` card.
- The selected step's note-lock flag, for the NOTE/LOCKED label.
- The current step's lock-list signature, for the LOCKS page's parameter/value cards.

These are display invalidation changes only. They do not change parameter values, mappings, ranges, DSP, sequencing, persistence, or input behavior.

Clarified two renderer comments to reflect that SOUND, FX, and CONFIG all use the shared breadcrumb region.

## Cross-screen consistency checks

- Screen-family page counts and encoder mappings remain driven by the existing source tables in `ui.c`; no duplicate mapping table was introduced.
- SOUND retains its contextual visualizer and separate step strip.
- FX and CONFIG retain their breadcrumb groups and body-region redraw paths; CONFIG LOAD/About retain their full-body layout and hide the cards.
- MIX and FX send pages continue to use the existing mixer visualization and voice associations.
- PERF, GEN, SEQ, HOME, PATTERNS, and SONG retain their existing page and shortcut semantics.
- Pattern usage markers and their redraw dependency remain aligned across all 32 slots.
- The four encoders remain rotation-only. No encoder-press interaction or button reassignment was added.
- No sound-engine, DSP, sequencer, project-format, preset, lock, automation, save/load, or MIDI behavior was changed.

## Build and test readiness

The repository's documented firmware build requires:

- JieLi pi32v2 toolchain, normally at `~/.jieli/toolchain`.
- JieLi AC79 SDK, normally at `~/fw-AC79_AIoT_SDK`.
- Python 3 with Pillow and fontTools.
- Linux x86-64, or Docker on macOS (the toolchain is Linux x86-64).

The repository build entry point is:

```sh
PYTHON=python3 ./build.sh
```

Expected firmware output: `build/elixir.fwsc`.

The documented UI/render tests are:

```sh
cc -O2 -std=gnu99 -w -I build/gen -I firmware/src -I firmware/hal tests/render_test.c -o build/render_test && build/render_test build/
cc -O1 -std=gnu99 -w -I build/gen -I firmware/src -I firmware/hal tests/ui_test.c -o build/ui_test -lm && build/ui_test build/shots
```

The UI test generates screen captures in `build/shots/`; these should be inspected at the target 240 × 240 resolution. The README also documents library and updater tests, plus DSP comparison tests that require their external reference sources.

After successful build and tests, the firmware can be installed with:

```sh
python3 tools/fm1_install.py build/elixir.fwsc
```

Back up device data before installation and follow the repository's install instructions.

## Verification limits

- Source review and GitHub file/branch verification completed.
- Firmware compilation was not run in this workflow.
- Automated render/UI tests were not run in this workflow.
- No physical FM-1 device was available for verification.
- No GitHub Actions status checks are configured for the reviewed commits. The existing release workflow is tag-triggered; no release tag was created.

## Result

The shared redraw audit found and corrected contextual encoder-card invalidation gaps. The UI source is ready for the next verification stage: reproduce the documented toolchain locally, build the firmware, run render/UI tests, inspect generated screen captures, then perform a controlled device test.
