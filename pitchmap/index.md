# Zynaptiq PITCHMAP: working reference (from User Manual v1.7.0p, 47 pp)

Real-time POLYPHONIC pitch correction and pitch mapping on full mixes. It splits the signal into sounds by fundamental, keeping harmonics and transients. Drums stay mostly untouched. 44.1/48 kHz only. Internal block is 1024 samples, so set the host buffer to 512-1024. Dropouts, ring-mod, or Logic's "sample rate mismatch" mean CPU overload.

## Mental model
- Lower Keyboard = SOURCE pitches (one mixer channel per pitch). Click toggles Bypass (green) or Xclude (orange) per Key Edit mode. Shift-click plays a sine preview. Ctrl-click resets all.
- Right Keyboard = DESTINATION pitches. Pitch Mapping Sliders work as a patchbay, "this source goes there" (per-pitch transpose). Dragging solos that pitch. Alt-drag moves the whole pitch class.
- Slider heads (shift-click cycles): Square = same octave, exact. Round = nearest octave (least shift, best quality). Down/Up triangle = force octave below/above.
- Display = 3-octave piano roll of detected sounds (color = pitch, width = amplitude).
- Low-Cut / High-Cut on the Upper Keyboard are NOT filters. Outside the range is Bypassed, or Muted (whole sound incl. harmonics) if MUTE is on. Crossing them inverts the range.

## Edit modes
Repeat = all octaves. Visible = the 3 shown octaves (separate bass/harmony/melody voicings). Custom = single key only (Alt temporarily = Repeat).

## MIDI
- Regular MIDI: notes toggle Lower Keyboard keys.
- MIDI MAP: played notes become the allowed target grid (Key Edit = Xclude), so you play the recording like an instrument. With Key Edit = Bypass, only played pitches pass, for de-mixing. Reset sliders and use Repeat first for minimum shift.
- EXT MIDI: AU only, for hosts that can't route MIDI to effects.
- Ableton: audio track hosts PITCHMAP. MIDI track input = keyboard, monitor In, output to PITCHMAP. Preset "02 MIDI Templates / 01 MIDI Map Template - Medium".
- Logic: insert as AU MIDI-controlled FX on an instrument track, set the audio track out to No Output, pick it as sidechain in the GUI.

## Process controls
- THRESHOLD: notes already within this detune are bypassed (high = gentle fixing, saves drums; low = creative). Click the label for Global (also bypasses transposed notes).
- FEEL: re-adds vibrato and micro-pitch after correction (0 = hard tune).
- PURIFY (50% default): above 50 removes noise, sounds resonant/synthetic, catches dense/distorted harmonics, costs CPU. Below 50 keeps transients and noise.
- GLIDE: polyphonic portamento on each new note.
- ELECTRIFY (50%): tracks fewer sounds as it rises (max = 1). High = electric color (pair with low Feel). 60-75% removes "ghost copies" on sparse or vocal stems. Low = better quality, more CPU, odd harmonics.
- ALGORITHM Linear/Medium/Natural: Medium/Natural model voice separately (vocals, isolation).
- STRICT: removes more pitch variation, softens transients.
- XCLUDE ROUND MODE: Up / Down / Nearest (classic tune effect) / Intelligent (least jumping).
- INPUT REF TUNING (A4 Hz): fixes pitch jumping on non-440 sources. OUTPUT TUNING retunes the result (bypassed parts unaffected).
- SNAPSHOTS: store slider map and key states only. Alt-click a slot to save, click to recall, automate per song section. Overwrites without warning.

## Key Transform macro (the gotcha)
It maps from C CHROMATIC, never from your source key (PITCHMAP never detects key). Pick target root and scale, then press the Voicing arrows by the semitones from C to the SOURCE root (D source = right x2), audition, then fix 1-2 sliders or Xclude. 7-note scales over 12 steps give rounding duplicates, which is expected. MIDI MAP avoids the issue. The macro choice is not remembered on reopen.

## Recipes
- Fix tuning in a mix: preset "01 Tuning And Chord Changes / 001 Tighter Pitch". Lower Threshold and Feel for more. Strict if still loose. Protect drums by raising Threshold, lowering Purify, and bypassing lows/highs with the Cut sliders. Bypass keys for an expressive vocal (Custom mode).
- Kill a wrong note: preset "04 Mixing / 03 Suppress Pitched". Repeat + Bypass, click 12 keys (all green). Switch to Custom, un-bypass the offending notes so they mute. Flutter means try Input Ref Tuning or another Algorithm.
- Change key via macro: "002 Much Tighter Pitch", Key Transform, Voicing arrows (hover the display to see shift per slider), slider heads, Xclude to prune.
- Change key by hand: Default preset, Threshold and Feel at min, drag sliders. Or Xclude every pitch except the target notes.
- Rule: quality falls as shift grows. Minimize semitones moved (Round heads, Voicing arrows).
