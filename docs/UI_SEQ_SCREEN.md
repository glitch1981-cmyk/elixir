# SEQ screen family — source audit

## Scope

Audit of the step editor in `firmware/src/ui.c` and `firmware/src/ui_draw.c`, plus the sequencer data and playback paths in `firmware/src/seq.c`. This pass preserves all sequencer algorithms, storage formats, parameter mappings, key assignments, and shortcuts. One source-grounded display correction is included: a step with 0% probability is now drawn as conditional (outlined), not as a fully active step.

## Modes and page structure

SEQ is two related modes, not one flat page family:

- `M_STEP`: four pages for editing the currently selected step.
- `M_EUCLID`: the nine-page track-level family, including TRACK, GENERATOR, ACTION, MELODY, SCALE, GROOVE, BOUNCE, and TIME STRETCH.

The four `M_STEP` pages use `P_STEP` and shared `page_params()`:

| Page | Four encoder cards, left to right | Purpose |
|---|---|---|
| STEP | Note, Length, Velocity, Shift | Pitch/note override, gate length, velocity, microtiming |
| TRIG | Chance, Condition, Flam, unavailable | Probability, trigger condition, flam count |
| RATCHET | Hits, Shape, Rate/Curve, Fade | Even ratchets or bouncing repeats |
| LOCKS | Lock row, Parameter, Value, unavailable | Inspect, add, edit, and delete this step's automation locks |

The title shows the selected step number. SELECT moves between pages; it does not change the selected step.

Track length is a track-level setting, not a per-step field. It is available on the TRACK page in `M_EUCLID` and on HOME's existing track controls. A track can contain 1–64 steps (four bars of 16).

## Step selection and key behavior

- White keys 1–16 address the 16 steps in the currently shown bar.
- In `M_STEP`, tapping the already selected step toggles it on/off; tapping another step selects it. The LED and grid frame identify the selected step.
- Outside `M_STEP`, a short tap toggles the step on release. Holding a step while turning a lockable parameter encoder writes that parameter's lock for the held step. A lock on an off step turns it on; holding without turning does not toggle it.
- In `M_STEP`, step locks are edited on the dedicated LOCKS page instead of the hold-plus-encoder gesture.
- Black keys 1–7 retain track/voice selection and SHIFT mute behavior. Bar keys 8–11 retain bar selection and their existing SHIFT/COPY functions.
- OCT− remains SHIFT/fine adjustment; OCT+ remains COPY/confirm; CLEAR and recording shortcuts retain their current behavior.

Do not change tap/hold timing, page navigation, button chords, or key meanings as part of a UI clarity pass.

## Parameter semantics

### STEP

- Note: note value/override, including the existing locked-note flag.
- Length: AUTO, short note values, long values through 64 bars, INF, and TIE. The encoding is distributed across spare bits in existing step fields; do not repack it.
- Velocity: 0–127, with the active-step bit preserved on edit.
- Shift: stored in the upper nibble of `timing`; 7 is zero, and values on either side shift the event in eighths of a step. The sequencer converts each unit to three ticks on its 24-tick step grid.

### TRIG

- Chance: 0–100%.
- Condition: the existing condition set (FILL/PRE/NEI/1ST variants and A:B conditions).
- Flam: the existing off / x2 / x3 / x4 / x6 / x8 choices.
- Flam and shift share the existing `timing` byte; editing one must preserve the other nibble.

### RATCHET

- Hits: 0 is OFF; otherwise the displayed count is the stored value plus one for even ratchets. In BOUNCE mode, the same selector maps to the existing bounce-hit table.
- Shape: EVEN or BOUNCE.
- Rate: even-ratchet intervals 1/32, 1/48, 1/64, or 1/24. In BOUNCE mode the control selects BALL, TIGHT, SLOW, or DRUNK curve.
- Fade: FLAT, DOWN, or UP.
- The sequencer applies ordinary ratchets on their configured tick interval and velocity curve. Bounce repeats use their existing sample-timed engine path. Preserve both.

### LOCKS

- A step supports up to eight locks. The project lock pool has 8,192 entries shared by patterns; separate capacity is reserved for backup/live/undo copies.
- The list is in the sequencer's lock-code order. Encoder 1 selects the row; encoder 2 selects the parameter (OFF removes the selected lock, or adds a new target on the ADD row); encoder 3 edits its value.
- Adding a lock starts from the current kit/parameter value. Duplicate targets on the same step are skipped.
- CLEAR removes all locks on the selected step. The page shows the current row, lock count/capacity, and the existing full-pool/step-full error messages.
- Outside `M_STEP`, holding a step and turning a lockable parameter writes its automation lock. The existing lock storage and audio-ISR synchronization must remain untouched.

## Grid and redraw audit

The 16-column step grid is independently invalidated per column. Its signature tracks the displayed track/bar, selected step, mute state, active/playhead state, track length, step activation, velocity, probability, flam/shift, condition, ratchet, note length/tail, and lock presence. Bars have a separate signature for selected bar, track length, and playhead bar.

The grid encodes:
- active step and velocity by the filled cell;
- probability below 100% by an outline;
- flam by a notch;
- shift by a small left/right tick;
- lock presence by an accent dot;
- trigger condition by a top-left marker;
- ratchet count by a lower bar;
- long/tied note length by a tail/edge marker;
- current playhead by the cell background and selected step by an accent frame.

The zero-probability correction changes only the probability outline condition. Previously the condition excluded 0%, so a step guaranteed never to fire looked like a normal solid step. Now every value below 100%, including 0%, is outlined. Probability values, playback decisions, and storage are unchanged.

The LOCKS page has a separate body signature covering selected step/track, selected row, lock codes/values, and pool usage. Encoder cards are independently redrawn. Normal step edits therefore continue to use partial redraw; no full-screen redraw was introduced.

## Constraints retained

- Preserve all `P_STEP` mappings, parameter ranges, stored values, and existing parameter formatting.
- Preserve the `M_STEP` versus `M_EUCLID` distinction.
- Preserve key tap/hold behavior, step locks, automation, probability, conditions, flam, ratchets, bounce, shift, length, and track clock.
- Preserve all lock-pool limits and synchronization with the audio ISR.
- Preserve all button/key assignments, shortcuts, and the four rotating encoder mappings.
- Do not change DSP or sequencer algorithms.
- No firmware compilation, automated test run, or physical-device verification was performed as part of this source audit.
