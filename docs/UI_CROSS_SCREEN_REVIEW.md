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


## Cross-mode navigation audit — 2026-12-12

### Source-verified navigation map

| Control | Current mode / gesture | Result |
|---|---|---|
| HOME | HOME | PATTERNS |
| HOME | PATTERNS | LOAD (pattern-load path) |
| HOME | LOAD | SONG |
| HOME | SONG | HOME |
| HOME | Other modes | HOME |
| SEQ | Normal | Alternates track pages (EUCLID) and STEP pages; page memory can restore the STEP side of the cycle |
| SEQ | SHIFT | PERF → LINKS (page 28) |
| ARP | Outside PERF | Opens PERF at its remembered/current entry page |
| ARP | In PERF | Advances through PERFORM, SPELLS, WANDER, GLOBAL MOD and restores each set's remembered page when enabled |
| ARP | SHIFT | Returns to track EUCLID pages |
| FX | Any mode | Opens FX at its remembered page when page memory is enabled |
| EDIT | Normal | Opens SOUND at MODEL |
| EDIT | SHIFT | Toggles KEYS mode / key-playing state |
| ENV / SCL / LFO | Any mode | Opens SOUND at AMP EG / FILTER / LFO respectively |
| GLO | From a normal mode | Opens MIX; a tap may continue to CONFIG depending on the remembered GLO destination; holding for at least 400 ms peeks MIX/CONFIG and returns to the previous mode and page on release |
| GLO | From MIX | Opens CONFIG |
| GLO | SHIFT | Solos the selected track |
| SAVE | Normal | Opens SAVE; from SAVE/LOAD toggles the opposite operation |
| SAVE | SHIFT | Opens LOAD using the current IO type when available, otherwise KIT |

### Findings

1. The HOME key is a four-state cycle only across HOME → PATTERNS → LOAD → SONG → HOME. From every other mode it jumps directly to HOME. This is valid and documented in the HOME/PATTERN/SONG specification, but the same key therefore has context-dependent behavior and is not a universal one-step Back action.
2. SEQ and ARP are dual-purpose controls: each enters a mode from outside and changes an internal destination while already inside. Their meaning depends on current mode and SHIFT state. PERF now labels its internal set/page levels, but the SEQ two-mode cycle remains discoverable mainly through learned behavior.
3. GLO has the most stateful interaction: tap/hold, current mode, prior GLO destination, page-memory setting, and release timing all affect the final destination. The 400 ms hold is a deliberate peek/return gesture; changing it or its destination logic would risk breaking established behavior.
4. EDIT, ENV, SCL and LFO are direct SOUND entry shortcuts, while EDIT+SHIFT has a different KEYS-mode action. These are consistent source mappings but are not represented by one common on-screen navigation legend.
5. Mode entry uses the existing page-memory setting. A mode can reopen on a remembered page rather than its first page; this is intentional and should not be “fixed” by resetting pages on entry.

### Decision

No navigation logic defect was proven in this pass. The observed issue is discoverability: the panel's multi-purpose buttons and context-sensitive routes are learned rather than explained at the point of use. Do not change button assignments, mode transitions, the 400 ms GLO hold, page memory, or SHIFT shortcuts based on this audit alone.

Next design pass: inspect the existing title/breadcrumb/help regions and determine whether a compact, context-sensitive navigation hint can explain only the active mode's relevant controls without obscuring the 240 × 240 content or replacing the existing parameter cards. Prototype one mode at a time and validate with UI tests and screenshot review before extending it.


## Contextual navigation hints — first design audit — 2026-12-12

- Inspected the shared title renderer, breadcrumb region, body dispatch, and existing screen-specific help before proposing a new hint layer.
- HOME uses the normal sequencer grid as its body; it has no spare dedicated help panel. A persistent instruction block there would obscure the grid or compete with the four encoder cards. Do not add a generic overlay to HOME.
- PATTERNS already contains a compact legend for PLAYING / QUEUED / USED and the existing OCT+ / OCT- copy, paste, and delete gestures. Avoid duplicating those instructions.
- SEQ is split between the EUCLID track pages and the STEP pages; its body can be a grid, a native track visualizer, or the LOCKS list. Any hint must therefore be page/context-specific and must not cover the 16-step grid, visualizer, or lock rows.
- PERF already identifies its remembered ARP set and within-set page position in the title, while its body has page-specific operation text (including conditional OCT+ actions and SHIFT latch guidance). The first candidate is to verify whether any common navigation action remains unexplained, not to add another permanent label.
- Design decision: no shared hint strip and no source change in this pass. Prefer reusing existing title/body help only where a concrete, source-verified action is currently undiscoverable. Prototype one narrow case after reviewing the exact rendered captures and page-specific controls.
- No firmware source, button assignments, navigation, parameter mappings, DSP, or sequencer behavior changed. This is a source/design audit only; no new CI, build, or device verification is claimed.
