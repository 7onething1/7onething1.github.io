# Three ways to build a Girl Talk mashup

Plain-language comparison of the Nov 14 benchmark, the recent regressed method, and the new tools. Facts come from Brandon's project files. Anything unproven is marked unverified.

## What changed since this was written (December 27, 2026)
- **This page is a record of the work up to December 4.** Tool results, set counts and anything marked pending below were not rechecked on December 27.
- **How vocals are judged now:** note by note against the chords sounding under them, with judge v2.3. Key labels alone are not enough.
- **Moving a vocal:** change only a few notes per clip. A whole vocal clip moves one half step at most (Brandon's rule, December 21, for new work).
- **MP3 sources are not allowed** (Brandon's rule, December 23). No lossless Hooray For Earth copy has been found, so do not use the Hooray For Earth pairings below.
- **Beds only:** Radiohead, Smashing Pumpkins and A Perfect Circle are used for music, not vocals. Two pairings below use them as vocals and are out of date: rows 6 and 8.
- **In a run:** at most 2 samples per artist, with no repeated samples.
- **Portishead:** the note below that no stems exist is out of date. Run Gb uses a Portishead vocal.

[Current runs to play](https://7onething1.github.io/girl-talk-listen/) | [Which vocals fit which beds](https://7onething1.github.io/girl-talk-keyfit/) | [Set guide](https://7onething1.github.io/girl-talk-set-guide/)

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

## Color legend (updated 2026-12-04)
12 pitch collections. Relative modes share a color, so C Ionian, D Dorian and A Aeolian are all red. Gray marks unpitched clips. Neutral marks an ambiguous key. The mode is written in the clip name, for example "Song | Role | D Dorian", and the color shows only the collection. Caveat: rev1 as built labels clips "X major" or "X minor" only, gray is used by no clip, and colour index order is unchecked in Live (unheard, unseen).

## Ableton sessions inventory (2026-12-03)
63 sets read as XML, Live not opened. Base: MashupPilot_APC40_iMac_relinked. 0 APC40 mappings anywhere (the Control Surface is a Live Preferences setting, currently None). In the base set 14 of 18 clips loop off. No macros, no follow actions, every scene unauditioned. Source: sessions_inventory/SESSIONS.md.

| Session | Role | Tracks / scenes / clips | Media | Problems |
|---|---|---|---|---|
| MashupPilot_APC40_iMac_relinked.als (loose file) | Recommended base | 8+2R / 9 / 18 | 0 of 13 missing | 14 of 18 clips loop off (only the drum clips in scenes 1, 2, 4, 5 loop). Needs Black mounted. All scenes unauditioned. |
| MashupPilot_APC40.als (Nov 14 benchmark) | Original, untouched | 8+2R / 9 / 18 | 13 of 13 missing (points at unmounted Elements) | Cannot open with media here. Same music as the base; only 36 path values differ. |
| iMac_relinked Project copy (1 set) | Derived, saved in Live 11.3.43 | 8+2R / 9 / 18 | 0 of 13 missing | Adds Waves SoundShifter x2 and L4, so it is not portable. |
| MashupPilot_APC40_performance.als | Performance candidate | 8+2R / 9 / 27 | 0 of 22 missing | All 9 renders warp off and one-shot. Each scene fires the render and the source stems together (double playback). Replaced the BASS track with no backup. |
| MashupPilot_ABC_PITCHMAP v1 to v4 (5 sets) | Pitch-variant branches | 10 to 11+2R / 12 to 20 / 24 to 54 | 0 of 13 to 0 of 21 missing | Need the PITCHMAP plugin. Render clips mixed in. 20 to 34 clips loop off. |
| GT_Audition and GT_ABC family (14 sets) | Acapella and instrumental audition rigs | 2 to 5+2R / 9 to 12 / 12 to 22 | 0 missing | PITCHMAP dependency, arrangement render clips, repeated clips. Audition rigs, not a show layout. |
| GT_KeySet_1 to 6 (6 sets, built 12-03) | Key-set expansion | 2+2R / 2 to 20 / 4 to 40 | 0 missing | Clean and looping, but one key and tempo each, with no drum, bass or FX columns. Good material to merge later. |
| Pitch tournament sets (4: pending_live plus PT_live a, b, c) | Live warp test | 2+2R / 9 / 0 to 10 | 0 of 2 missing | Arrangement clips only in the PT_live sets. Absolute paths. |
| Relooper render sets (2) and tune variants (10) | Render experiments | 8+2R / 9 / 27 | 0 of 22 missing | Warp off in v2, 24 clips loop off, render and stems fire together. |
| QC mutants (12) | Validator test fixtures | 8+2R / 5 / 14 | 12 of 12 missing | Deliberate defects. Never use for performance. |
| Autosave backups (4) and retired sets in delete/ (2) | Backups | 4+2R / 12 / 18 to 20 | 0 missing | Not performance candidates. |

## MashupPilot rev1 (offline build)
File: perfection/MashupPilot_APC40_rev1.als. Live not opened, nothing auditioned. Relinked copy differs from the original only in 36 clip path values. Rescue only if a shift within 3 semitones lifts the mean by 0.10 or more and passes both floors; only CLIP_001 and CLIP_004 qualified (scene 10). 66 of 66 offline checks passed. Source: perfection/REV1_REPORT.md.

| Scene | Changes | Rescues | Colour | Remaining issues |
|---|---|---|---|---|
| 01 Intro | Names, colour | None needed | D collection | No drums. Grid confidence is 0.00 with a 136 ms residual. Plays once, then silence. |
| 02 Build | Names, colour | None (clash 0.215, gate 0.26) | C | Doubled drums and bass kept. CLIP_009 collection (F or Bb) is a 3 to 3 vote. |
| 03 Hook | Names, colour | None (rank 1 of 7 shifts) | C | Musically unchanged. One Bb avoid-tone final. Vocal label "D minor?" is low confidence. |
| 04 Drop | CLIP_006 now loops bars 1 to 4 | None | Neutral (F vs Bb tie) | Vocal runs 6 bars over a 4-bar loop. 4 dB level step at the seam. |
| 05 Breakdown | Names, colour | None | D | CLIP_012 transients lead its grid by about 76 ms. |
| 06 Transition | Names, colour | None | F? | Weak key (F 3 votes, Bb 2). |
| 07 Transition | Names, colour | None | G | 2 bars then silence. One detectable beat is 68 ms early. |
| 08 Hook | CLIP_002 pickup "I'm a little" restored, end moved to beat 25.33 | None (passes, marginal) | Eb? | CLIP_005 collection is contested (Eb, Bb or G). Vocal end is still mid-sustain. |
| 09 Finale | CLIP_002 fix | See scene 10 | G | CLIP_001 against the vocal is below the random median (d3 0.057, d4 0.447). CLIP_004 d3 is 0.343. |
| 10 Finale R+3 (new) | CLIP_001 and CLIP_004 added at +3 semitones, vocal untouched | Yes: d3 0.743 and 0.70, d4 0.55 each | Bb | Measured from a stem with high bleed risk. Drums at +3 semitones may have artifacts. |

Needs Live: opens without prompt or missing-media dialog, colours and names display, padded CLIP_002 starts on the bar line, CLIP_006 loop brace, 5/4 and tempo changes on scene launch, track renames, APC40 banks (10 scenes, not 9).

Needs ears (unheard): scene 10 R+3 against the original Finale, drums at +3 semitones, restored "I'm a little" pickup, CLIP_006 loop seam, CLIP_012 and CLIP_013 timing, CLIP_011 start, every "?" key, whether scene 5 is really fine.

## Pitch tournament
Pair: instrument CLIP_010 at -2 st +3 ct, vocal CLIP_007 at +30 ct, 84.5 BPM. Nothing listened to. Sources: pitch_tournament/REPORT.md and REPORT_live.md.

| Method | Pitch error (instrument) | Tempo (inst / vocal) | Formant shift | Status |
|---|---|---|---|---|
| c1 Re-Pitch, tempo locked (offline emulation) | +201 ct (missed -197) | 84.50 / 84.50 | -3 ct | Rendered, cannot reach the pitch |
| c2 Re-Pitch, pitch locked (offline) | +0.1 ct | 75.22 / 86.20 (11 BPM apart) | +22 ct | Rendered, not a usable pair |
| f SampleEpoch (real plugin) | -0.6 ct | 84.47 / 84.47 | +22 ct | Rendered, weakest transients (onset corr 0.715) |
| x1 Rubber Band R3 (control) | -0.1 ct | 84.03 / 84.86 | +5 ct | Rendered, reference point |
| a Live Complex | -2.8 ct | 84.48 / 85.10 | +20 ct | Rendered in Live, moves formants |
| b Live Complex Pro | -2.8 ct | 84.50 / 85.10 | +7 ct | Rendered in Live, mostly keeps formants |
| c Live Re-Pitch | +201 ct (ignores the transpose) | 84.48 / 85.10 | +7 ct | Rendered in Live, cannot do this pair |
| d Waves SoundShifter | none | none | none | PENDING, blocked headless (plugin will not load or hangs) |
| e Serato Sample | none | none | none | PENDING, blocked headless (load timed out at 40 s) |
| g PITCHMAP Key Transform, instrument only | none | none | none | PENDING, needs Live and the GUI |
| h Plain transpose plus selective PITCHMAP | none | none | none | PENDING, needs Live and the GUI |

- Live Re-Pitch ignores the transpose (+201 ct), same as the offline emulation.
- Complex and Complex Pro land within 3 ct. Complex moves vocal formants, Complex Pro mostly keeps them (gauge noise about 5 ct).
- The vocal lands at 85.10 BPM in all three Live renders because of its warp markers.
- No winner. SoundShifter, Serato Sample and PITCHMAP routes (g, h) are pending.
- Transient caveat: SampleEpoch is weakest offline (0.715). Live renders read 0.29 to 0.31 for all three modes, including Re-Pitch which scored 0.99 offline, so the cause is the soft CLIP_010 grid and warp markers, and the number cannot rank Complex against Complex Pro. Unheard.

## Phrase selection v3, MatchEpoch and the stem arsenal
All unheard. Sources: acapella_pairs/v3_phrase/REPORT.md, matchepoch/PAIRS.md and PAIRS_v2.md, expansion/INVENTORY_v2.md.

Phrase selection v3 scores breath, sustain, pickup, lyric, resolution and sync. The v2 pick B2 scored 0.00 on breath and 0.665 combined. The benchmark window A scored 0.903, so v3 mostly confirms the benchmark was already a good phrase. Top v3 picks are 0.90 to 0.92 and the differences are too small to mean anything audible. Whisper is sparse, so many candidates were dropped.

MatchEpoch scores five dimensions and never one gate: d1 shared notes, d2 tonal centre, d3 chord fit, d4 phrase-final landing, d5 groove and phrase alignment. Benchmark reproduced: all three Nov 14 pairs pass all five, each ranking 1 of 7 shifts. v1 covered 3,968 pairs over 65 songs, v2 covers 12,744 pairs over 119 songs.

Top new cross-artist pairs with Hooray For Earth or Tame Impala:

| Instrumental | Acapella | Shift | Instrument after shift | Note |
|---|---|---|---|---|
| 1 Tame Impala, Lost In Yesterday | The Life and Times, The Politics of Driving | +1 | D Ionian | Best Tame Impala pair, 7 of 7 notes |
| 2 Smashing Pumpkins, Today | Tame Impala, Instant Destiny | +2 | Bb Lydian | Lydian over Ionian |
| 3 Tame Impala, Instant Destiny | The Life and Times, Tragic Boogie | -1 | D Lydian | Same collection |
| 4 Goldfrapp, Road to Somewhere | Tame Impala, Borderline | 0 | F Dorian | F Mixolydian vocal |
| 5 Tame Impala, Borderline | Hooray For Earth, Pass | +2 | D Aeolian | Best Hooray For Earth pair as an acapella |
| 6 Hooray For Earth, Pass | Smashing Pumpkins, Quiet | -3 | B Mixolydian | 7 of 7 notes |
| 7 A Perfect Circle, The Nurse Who Loved Me | Hooray For Earth, Hotel | -1 | G Mixolydian | d3 1.00, d4 1.00 |
| 8 Hooray For Earth, Last Minute | Radiohead, House of Cards | +1 | Eb Lydian | Deliberate colour, vocal C Dorian |

Stem arsenal (119 songs):

| Artist | Before | New | Total |
|---|---|---|---|
| Radiohead | 19 | 0 | 19 |
| Beach House | 10 | 0 | 10 |
| Smashing Pumpkins | 6 | 0 | 6 |
| A Perfect Circle | 8 | 0 | 8 |
| The Life and Times | 5 | 16 | 21 |
| Shiner | 10 | 0 | 10 |
| Goldfrapp | 7 | 3 | 10 |
| Hooray For Earth | 0 | 22 | 22 |
| Tame Impala | 0 | 13 | 13 |
| Portishead | 0 | 0 | 0, no stems exist |

Portishead has no stems. Only Ableton sets, racks, drum one-shots and a manuscript were found. They need stem separation first.

## Creative experiments (2026-12-03)
All unheard. Relooper was rendered offline as short fills (stutter, tape stop, reverse with lo-fi, remix with de-rez) on one stem bus at a time, at -16 LUFS. The comparator score barely moved (59.0 before, drum fills down by up to 3 points), which says nothing about musicality. CR8 got two prepared samples and two hand-built presets that were never loaded. COSMOS indexes only the Waves factory pack, and only 9 factory vocals fit the top four key and tempo groups. Source: creative/REPORT.md.
