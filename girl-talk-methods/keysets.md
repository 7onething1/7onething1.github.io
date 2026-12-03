# Girl Talk key sets (expansion), v1

Built 2026-12-03 by `build_keysets.py` from `groups.json` + `inventory.json`, structure copied read-only from `acapella_pairs/v2/sets/GT_Audition_v1.als` (Live 11.3.30 schema). Clips rendered by `render_keyset_clips.py`. Nobody has listened to any of this.

| Set | Collection | Clip color (Live idx / hex) | Tempo | Songs | Scenes | File |
|---|---|---|---|---|---|---|
| 1 | Db major | 22 / #368CE2 | 129.75 | 4: Beach House - Masquerade; A Perfect Circle - The Noose; A Perfect Circle - The Nurse Who Loved Me; Shiner - The Mutiny | 12 | `/Users/drwu/Projects/_outputs/girl-talk-sets/expansion/sets/GT_KeySet_1_Db-major_130_v1.als` |
| 2 | C major | 14 / #E23636 | 136 | 3: Radiohead - Daydreaming; Radiohead - True Love Waits; Beach House - ESP | 6 | `/Users/drwu/Projects/_outputs/girl-talk-sets/expansion/sets/GT_KeySet_2_C-major_136_v1.als` |
| 3 | F major | 12 / #E2368C | 90.4 | 3: Radiohead - Decks Dark; The Life and Times - Thrill Ride; The Life and Times - Mea Culpa | 6 | `/Users/drwu/Projects/_outputs/girl-talk-sets/expansion/sets/GT_KeySet_3_F-major_90_v1.als` |
| 4 | C major | 14 / #E23636 | 118.2 | 5: Beach House - Only You Know; Beach House - Finale; Smashing Pumpkins - Cherub Rock; A Perfect Circle - Blue; Shiner - My Mirror Hates Me | 20 | `/Users/drwu/Projects/_outputs/girl-talk-sets/expansion/sets/GT_KeySet_4_C-major_118_v1.als` |
| 5 | Eb major | 24 / #8C36E2 | 82.53 | 2: Beach House - New Romance; Smashing Pumpkins - Today | 2 | `/Users/drwu/Projects/_outputs/girl-talk-sets/expansion/sets/GT_KeySet_5_Eb-major_83_v1.als` |
| 6 | G major | 15 / #E28C36 | 83.6 | 3: Radiohead - Bodysnatchers; Radiohead - All I Need; Smashing Pumpkins - Hummer | 6 | `/Users/drwu/Projects/_outputs/girl-talk-sets/expansion/sets/GT_KeySet_6_G-major_84_v1.als` |

## Layout
- Tracks INST (sum of all non-vocal stems incl. drums, peak-limited to -1 dBFS) and ACAP (vocals stem). Each scene k holds song X's INST clip and song Y's ACAP clip (X != Y), scene name `X inst + Y acap`. Every song's INST and ACAP appears in clip slots across its scenes (clips repeat per scene, same wav).
- Clips are 64-beat loop excerpts (about 30 to 47 s), 48 kHz / 24-bit stereo, in `expansion/clips/<id>_<INST|ACAP>_64b.wav`, chosen where the vocal is most active, starting on a detected beat. Source start times and fit stats in `clips/keysets_meta.json`.
- Clip name: `Artist - Song | Mode | Collection | BPM`, plus `(low conf)` when the inventory has key_conf or bpm_conf low. New Romance and Today carry `(half-time, x0.5)` because the inventory band uses 0.5x for them.
- Warp: Complex Pro (WarpMode 6), PitchCoarse 0, PitchFine 0. Warp markers every beat, a constant grid (SecTime = beat x local period) fitted by least squares to librosa-detected beats inside the excerpt, so the clip's own BPM maps to the set tempo. Set tempo is the median of the group's effective inventory BPMs (shown above, scene tempos disabled).
- ACAP clip gain per scene: INST RMS minus 2 dB, clamped to +-12 dB (same rule as the audition builder).

## Color mapping used
Clip `<Color Value>` is the Live 11 clip palette index. I could not verify swatches: the Live app bundle only holds the Live 10 style 16-color theme (`Themes/*.ask`), and the real sets on disk only show indexes (14 etc.), not hues. I used the Live 11 palette as I remember it, saturated row 14 to 26: C = 14 (red), G = 15 (orange), Db = 22 (blue), Eb = 24 (violet), F = 12 (pink, #E553A0). This is different from `INVENTORY.md`'s `ableton_clip_color_index` column (C 0, G 1, Db 7, Eb 9, F 11), which assumed a hue-ordered first row; I did not use that column. Check the picker in Live; the colors are cosmetic.

## Stretch (set tempo vs each clip's measured local BPM)
No clip needs more than 6%. Largest: set 6 radiohead_all_i_need -5.0%, set 1 beach_house_masquerade +4.4%, set 4 shiner_my_mirror_hates_me +3.7%, set 3 radiohead_decks_dark -2.6%, set 4 beach_house_only_you_know -2.2%. Per-clip values are in each clip's Annotation and `sets/keysets_summary.json`.

## Things to know / not verified
- Never opened in Live: Live 11 was already running with the user's own session (pid present), so I did not `open` a set or quit anything. Not checked against Live's Log.txt.
- XML validity, FileRef existence, AutomationTarget/ModulationTarget/Pointee id uniqueness (all 239 ids unique and below NextPointeeId 22425, no ids added) were checked by script for all 6 sets. All 4 media FileRefs per song exist. Return-track device presets (Reverb Default.adv, Dotted Eighth Note.adv) are inherited from the template and were not resolved.
- Bar/downbeat alignment is not known, only beat alignment. Excerpts start on a beat, not necessarily a bar 1, and X inst + Y acap pairings may be offset by whole beats.
- Weak beat fits (RMS residual over 30 ms): The Nurse Who Loved Me 43 ms, Cherub Rock 35 ms (local 117.65 vs inventory 116.1 BPM), Hummer 30 ms (local 83.07 vs 83.5). Thrill Ride locked at 91.13 vs inventory 90.4. Low-conf inventory BPMs are unchanged from INVENTORY.md.
- Key and mode labels are inventory measurements, not auditions; same-collection means no pitch shift, but the tonic can still clash.
- File names use `<n>_<parent>-major_<rounded BPM>`; sets 2 and 4 are both C major, differing by tempo.
