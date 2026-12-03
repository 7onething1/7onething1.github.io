# Three ways to build a Girl Talk mashup

Plain-language comparison of the Nov 14 benchmark, the recent regressed method, and the new tools. Facts come from Brandon's project files. Anything unproven is marked unverified.

## Short version
- Original (Nov 14): hand-picked whole sung phrases, tempo and key locked, intentional modal pairings. Brandon liked it.
- Recent: fixed 32-beat windows picked by a pitch tracker. It grabbed flutes and instrumental stretches.
- New: Whisper word timestamps find real sung words, phrases are bar-aligned, no word is cut.
- New repitch and recolor tools are partly tested.

## Comparison table
| Question | 1. Original | 2. Recent | 3. New |
|---|---|---|---|
| Clip choice | Hand-picked phrase from a bar map, edges at breath gaps | Any 32-beat window, ranked by clash | Bar-aligned 4 to 12 bar span, no word cut |
| Vocal detection | Stem loudness plus human read | pYIN pitch, fooled by flutes | Whisper word timestamps |
| Tempo and downbeat | Drum beat grid, per-clip BPM, bar-line start | Per-beat warp markers from grids.json | Same grid kept |
| Key and mode | Bass-led tonic plus per-stem mode, weak margins flagged | Triad templates only | Note collection fit, modal colors allowed |
| Transpose | -2 semitones on the instrumental, vocal untouched | Vocal +2 in Complex Pro (scene 3) | Instrumental moves, vocal stays |
| Fine tuning | +30 ct and +3 ct per song | Dropped, later restored | Restored |
| Warp | Complex | Complex Pro and Re-Pitch scenes | Live modes plus SoundShifter (untested) |
| Clash scoring | Chord-clash index, 0.26 flag | Triad clash only | Collection fit plus clash check |
| Modal pairings | Intentional (C Dorian vs D Ionian) | Penalized | Intentional, color-coded sets planned |
| Renders | APC40 launch set | Mastering only | PITCHMAP Key Transform A/B/C scenes |
| Result | Brandon: good, limited vocal variety | Worse than benchmark | Better word coverage, ear test pending (unverified) |

## A/B result (same instrumental CLIP_010, -2 st, +3 ct; vocal +30 ct; 84.5 BPM; not auditioned)
| Version | Span | Bars | Word coverage | Cut words | Notes in collection | Mode |
|---|---|---|---|---|---|---|
| A benchmark (CLIP_007) | 42.45 to 65.23 s | 8 | 49% | 0 | 79% | C Dorian vs C Ionian |
| B2 phrase pick | 46.02 to 68.85 s | 8 | 61% | 0 | 78% | top C |

## Tool status
- Live Re-Pitch and Complex Pro: used in audition set. Complex warp on live clips shifted renders about 7 points.
- PITCHMAP: MIDI MAP route did not work. Key Transform route works, subtle on Mixolydian, clear recolor on Dorian. Vocal never processed.
- Waves SoundShifter: described as high-quality time and pitch tool. No render recorded. Unverified.
- Serato Sample: pending pass in the checkpoint. No result. Unverified.

## Planned color-coded sets
Inventory folder expansion/ is empty at this writing, so the scheme is proposed and unverified. One color per parent key collection. Relatives share a color.

| Color | Collection | Relatives |
|---|---|---|
| #d62728 | C collection (no sharps or flats) | C Ionian, D Dorian, E Phrygian, F Lydian, G Mixolydian, A Aeolian, B Locrian |
| #ff7f0e | G collection (1 sharp) | G Ionian, A Dorian, B Phrygian, C Lydian, D Mixolydian, E Aeolian, F# Locrian |
| #e8b900 | D collection (2 sharps) | D Ionian, E Dorian, F# Phrygian, G Lydian, A Mixolydian, B Aeolian, C# Locrian |
| #9acd32 | A collection (3 sharps) | A Ionian, B Dorian, C# Phrygian, D Lydian, E Mixolydian, F# Aeolian, G# Locrian |
| #2ca02c | E collection (4 sharps) | E Ionian, F# Dorian, G# Phrygian, A Lydian, B Mixolydian, C# Aeolian, D# Locrian |
| #17a589 | B collection (5 sharps) | B Ionian, C# Dorian, D# Phrygian, E Lydian, F# Mixolydian, G# Aeolian, A# Locrian |
| #1f9bd1 | F# collection (6 sharps) | F# Ionian, G# Dorian, A# Phrygian, B Lydian, C# Mixolydian, D# Aeolian, F Locrian |
| #1f4fd1 | Db collection (5 flats) | Db Ionian, Eb Dorian, F Phrygian, F# Lydian, Ab Mixolydian, Bb Aeolian, C Locrian |
| #6a3dd1 | Ab collection (4 flats) | Ab Ionian, Bb Dorian, C Phrygian, Db Lydian, Eb Mixolydian, F Aeolian, G Locrian |
| #a23dd1 | Eb collection (3 flats) | Eb Ionian, F Dorian, G Phrygian, Ab Lydian, Bb Mixolydian, C Aeolian, D Locrian |
| #d13d9e | Bb collection (2 flats) | Bb Ionian, C Dorian, D Phrygian, Eb Lydian, F Mixolydian, G Aeolian, A Locrian |
| #8c6d4f | F collection (1 flat) | F Ionian, G Dorian, A Phrygian, Bb Lydian, C Mixolydian, D Aeolian, E Locrian |

## The six new key sets (2026-12-03)
Six sets of songs sharing one seven-note collection and tempo, no pitch shift. See keysets.md.
