# HOME / PATTERN / SONG screen family — source audit

## Scope

Audit of HOME, PATTERN, SONG, the HOME button state cycle, pattern-bank selection, pattern copy/delete, song-row editing, save/load entry points, and the corresponding display signatures in `firmware/src/ui.c`, `firmware/src/ui_draw.c`, and `firmware/src/seq.c`.

This pass changes only UI clarity and invalidation:
- HOME now identifies itself as `HOME` rather than using the ambiguous title `PATTERN`.
- The PATTERNS screen now explains its tile colors/marker (PLAYING, QUEUED, USED).
- Pattern usage indicators now scan every track and all four bars.
- The PATTERNS body signature now includes each slot's used/not-used state, so the usage markers refresh when pattern contents change.

No pattern/song storage, sequencing, selection, copy, delete, or save/load semantics are changed.

## HOME

HOME is the boot/landing mode. It shows the current pattern's 7-track step grid and four global/track controls in physical encoder order:

1. BPM
2. Shuffle
3. Track Length
4. Track Volume

The title now says `HOME`, distinguishing the landing screen from the dedicated PATTERNS browser. HOME remains the boot destination; no boot behavior is changed.

On HOME, white keys continue to toggle steps on release (or write locks when held while turning a lockable encoder). Black keys select/audition tracks. The four bar keys select the displayed bar. COPY + a different bar copies that bar across all tracks; SHIFT + a bar sets the selected track's length to 16, 32, 48, or 64 steps.

## PATTERNS

PATTERNS is a separate 32-slot browser displayed as two banks of 16. The full 32-slot grid remains visible; the selected bank is underlined. White keys select a pattern within the selected bank. The four black bar keys select bank 1 or 2.

Tile states:
- Theme fill: currently active/playing pattern.
- Accent fill: queued/pending pattern.
- Small dot: pattern contains at least one active step.
- Underline: the slot belongs to the currently selected bank.

The screen now labels PLAYING, QUEUED, and USED directly, while retaining the existing gesture guide:
- Hold OCT+ and tap a pattern: choose the copy source.
- Hold OCT+ and tap the target: paste the source pattern.
- Hold OCT− and tap a pattern: arm deletion; the existing confirmation dialog must still be completed.

The previous `used` marker calculation checked only selected entries from the first two bars, omitting other tracks/bars. It now checks all seven tracks across all four bars. The marker is still strictly an active-step indicator; it does not claim that a pattern contains a generator-only or settings-only configuration.

The previous PATTERNS redraw signature did not include the usage state of all 32 slots, even though the renderer reads those states. The signature now hashes the 32 used/not-used flags in addition to active pattern, pending pattern, selected bank, and active pattern kit context. This keeps partial redraw and ensures changed usage markers are refreshed.

## Pattern selection, copy, delete, and save/load

- Selecting a pattern while stopped activates it immediately.
- Selecting while running queues it for the next pattern boundary; the grid distinguishes the pending slot from the active slot.
- COPY uses the existing OCT+ hold gesture and two white-key taps: source, then target. It copies the pattern and its lock data. If lock capacity prevents the copy, the existing refusal behavior remains.
- DELETE uses OCT−/SHIFT plus a pattern key to arm the existing confirmation flow. The user must confirm; the delete resets the slot to a blank pattern and preserves the existing special handling for a currently active pattern.
- The HOME button from PATTERNS opens the existing LOAD flow. Pattern loading remains on the PATTERNS / LOAD path rather than the generic LOAD type selector.
- SAVE remains the existing SAVE mode and retains same-slot backup behavior, cross-slot copy behavior, and the existing kit/voice ownership rules.

## SONG

There are 64 songs, each with up to 64 rows. Each row stores a pattern number, END, or LOOP, plus a repeat count. Pattern rows can repeat 1, 2, 3, 4, 6, 8, or 16 times.

SONG has three pages:

| Page | Encoder cards, left to right | Purpose |
|---|---|---|
| SONG | Song, Row, Pattern, Repeats | Select song and edit the selected row |
| ROWS | Row, Action, Pattern, Play | Insert/delete rows and select pattern-play versus song-play |
| ROADS | Song, Way, Surprise, Home | Enable chance-based song traversal and configure its variation/home interval |

The row list shows eight rows around the selected row. The active song playhead is marked with an arrow; the selected row has its own highlight. Repeats show the current repetition while playing.

Editing behavior:
- White keys choose a pattern for the selected row and advance the row selection.
- The Pattern encoder on the SONG/ROWS pages can also choose a pattern, END, or LOOP for the selected row.
- The ROWS Action encoder selects INSERT or DELETE. OCT+ executes the selected action. INSERT duplicates the row at the selected position and its repeat setting; DELETE removes that row and shifts following rows up.
- SHIFT+COPY opens the existing clear dialog, defaulting to DELETE SONG ROW; the second confirmation deletes the selected row.
- The Play control selects pattern playback or song playback. SHIFT+PLAY starts song playback from its beginning.
- ROADS can play the song as written or use the existing chance-based traversal; Surprise and Home retain their existing engine meanings.
- SONG's white-key bank selection addresses the 32 patterns in two banks, not four song banks.

## HOME button navigation

The existing HOME-button cycle is retained:
- HOME → PATTERNS.
- PATTERNS → LOAD (the pattern load path).
- LOAD → SONG.
- SONG → HOME.

SHIFT+HOME remains the existing performance reset shortcut. The title and screen explanations do not alter this navigation.

## Redraw and constraints

- HOME's grid continues to use the independently invalidated grid columns and bar strip.
- PATTERNS uses the body-region redraw. Its signature now tracks every visible used marker.
- SONG's body signature already includes selected song/row, playhead row and repeat counter, and all 64 row values. No missing row-data dependency was found in this audit.
- Preserve the existing encoder mappings, button assignments, shortcuts, bank count, pattern/song indices, END/LOOP encoding, row-repeat encoding, queue-at-pattern-boundary behavior, lock-copy behavior, and save/load semantics.
- Do not change the sequencer engine, DSP, project persistence, or pattern/song formats.
- Four encoders rotate only; no encoder-press behavior is introduced.
- No firmware compilation, automated test run, or physical-device verification was performed as part of this source audit.
