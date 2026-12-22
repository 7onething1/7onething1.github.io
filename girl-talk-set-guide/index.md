# What's in each Girl Talk set

Nobody has opened these versions in Live or listened to them yet. Keys with a question mark are best estimates.

## Since Dec 17

Added Dec 19, 2026. Everything here comes from files on disk. Nobody has opened any of it in Live or listened to it.

### Rap song 1, version 2 (5:11)

GT_RapSong01_v2.als and GT_RapSong01_v2_apc40.als. 114 bars at 88 BPM, 11 vocals (5 verses, 6 hooks), 8 bed songs. Two fixes. Volume jump: the jump from the intro into verse 1 went from +3.91 LU to +2.18 LU (intro music clip gain raised 6.5 dB, plus one new intro bass clip from Not Too Much). Peak 2 now sits 1.55 LU above the verse average. Peak 1 is level with the verses at -17.03 LUFS; it could not be lifted a full LU under the -6 dBFS bed ceiling. Vocal edges: 8 of the 22 edges were cutting into words and were re-cut, the other 14 sit in real gaps and were kept. Balance is unchanged, music 5 LU above the rap. Version 1 is untouched. Folder _outputs/girl-talk-rap-song-01-2026-12-16.

### Song 3, one rap, nine sung (4:41)

GT_Song03.als and GT_Song03_apc40.als. 103 bars at 88 BPM, 10 vocals: 9 sung and 1 rap (Atmosphere, Gotta Lotta Walls, verse 1, bars 46 to 62, not a verse used in rap song 1). Six singers, none with more than two clips: Smashing Pumpkins, Beach House, The Life and Times, Tame Impala, Goldfrapp, Radiohead. 9 bed songs, 17 bed switches, 61 timeline clips, 0 missing samples. Every vocal is 5.0 LU under its bed. Sung vocals move at most 2 semitones; five vocals are stretched 5 to 7.3 percent and are flagged in the song map. Weakest fit by the judge: the Goldfrapp vocal (58.3), over a quiet sparse bed. Folder _outputs/girl-talk-song-03-one-rap-2026-12-16.

### APC40 versions of both songs (Dec 18)

GT_RapSong01_v2_apc40.als and GT_Song03_apc40.als were written on Dec 18. Each copies the song's clips into the APC40 layout from Song 2 (script build_apc40.py), keeping that layout's tracks, racks and returns. Both files carry a Live 11.3.30 header and 8 audio tracks, with 146 and 122 clips (every arrangement clip is mirrored as a session clip). Not opened in Live, and the APC40 itself has not been tried.

### Rap set plan v6 and the Hooray For Earth slots

RAP_SET_PLAN_v6.md and HOORAY_FOR_EARTH_SLOTS_2026-12-17.md. Four slots that plan v2 gave to the two banned artists are now sung Hooray For Earth passages: What'd You Let Go over Instant Destiny, True Loves over Jackie, Hey over Feeling Yourself Disintegrate, and the hook Last, First over Some People. Each has a backup. The judge found no hard fail on any of the eight picks, with composition scores from 66.9 to 79.8. Two caveats stay: two slots play at about 70 BPM instead of the planned 76 and 79, and nobody has listened. No .als was built from v6.

### The 12 key-family sets

No set file has changed since the Dec 17 versions. The file names for all 12 key-family sets on this page match the manifest dated Dec 17. Round 6 results already shown here: every one of the 68 beds has 20 or more different clean vocals, and 48 of 439 old-audio slots were rebuilt.

### Decisions in force

- Rap balance is settled at Music +5: the rap sits 5 LU below the music.
- The next songs have one rap and the rest sung. Song 3 follows that, and later songs should spread across more singers.
- The two banned artists are out of the rap set, and the plan names no replacement from them. Hooray For Earth fills those slots.
- The judge stays frozen at v2.3, so no scorer changed. Every number above is a measurement, and none of it has been heard.

### Waiting on you

- Opening the new sets and songs in Live.
- Plugin activation and the APC40 hookup.
- Listening, and the final say by ear.












## Abandoned and unfinished work

Added Dec 19, 2026 by abandoned_sweep.py (governance folder). 189 prepped songs were checked; 90 are in no current set or lost clips in the Dec 13 repair; the table lists those. Full data: ABANDONED.csv and ABANDONED_ALS.csv (linked below). 20 .als files on the Black drive and 632 older revision .als files in clean_build are not listed on this page.

### Prepped songs

| Song | Stemmed | 48k | Vocal cuts | In a current set | Status |
|---|---|---|---|---|---|
| Archie, Marry Me (Alvvays) | no (2 stems) | 0 of 2 | 2 | yes, but removed in Dec 13 repair (alvvays_archie_marry_me_02) | in a current set |
| Dreams Tonite (Alvvays) | no (2 stems) | 0 of 2 | 35 | yes, but removed in Dec 13 repair (alvvays_dreams_tonite_33) | in a current set |
| Andromeda (single) (Weyes Blood) | no (2 stems) | 0 of 2 | 3 | no | ready: /Users/drwu/Projects/_outputs/girl-talk-sets/clean_build/v1/revival_01/GT_Revival_01.als |
| Andromeda (Weyes Blood) | no (2 stems) | 0 of 2 | 4 | no | ready: /Users/drwu/Projects/_outputs/girl-talk-sets/clean_build/v1/revival_01/GT_Revival_01.als |
| Is This a Cult (HADES) | no (2 stems) | 0 of 2 | 1 | no | rejected: no cut survives the cut filters (8 or more beats, sung share .5 or more, lead-in 2 s or less, 10 or more judged notes, within 8 percent stretch of a bed tempo), or the song has no gridded cut; chord-first pass: 1 cuts on disk, 0 pairs; cut tempo 73.0 BPM, nearest stretch to any of 14 bed tempos (half, normal or double time) 9.6%, limit 8% (data: abandoned_rescue_2026-12-19/work/R8_ALL.pkl, R8_SONGS.json; usability: revival_01/REV_SONGS.json) |
| The Plague (HADES) | no (2 stems) | 0 of 2 | 11 | yes, but removed in Dec 13 repair (hades_the_plague_02) | in a current set |
| Hairy Trees (Goldfrapp) | no (2 stems) | 0 of 2 | 20 | no | ready: /Users/drwu/Projects/_outputs/girl-talk-sets/clean_build/v1/revival_01/GT_Revival_01.als |
| The Day The World Went Away (Nine Inch Nails) | no (0 stems) | 6 of 0 | 2 | no | ready: /Users/drwu/Projects/_outputs/girl-talk-sets/clean_build/v1/revival_01/GT_Revival_01.als |
| We're In This Together (Nine Inch Nails) | no (0 stems) | 6 of 0 | 33 | no | ready: /Users/drwu/Projects/_outputs/girl-talk-sets/clean_build/v1/revival_01/GT_Revival_01.als |
| Into The Void (Nine Inch Nails) | no (0 stems) | 1 of 0 | 10 | no: removed in Dec 13 repair (nine_inch_nails_into_the_void_10) | rejected: every cut that passed the judge failed the usability checks (words x5, speech-like x4); chord-first pass (frozen v2.3, 2 st, 8% stretch): 10 of 10 cuts ranked, 350 pairs over 7 bed rows, 119 clean pairs from 10 cuts, best 0.0 per 100 notes (57 notes, set F row 1) (data: abandoned_rescue_2026-12-19/work/R8_ALL.pkl, R8_SONGS.json; usability: revival_01/REV_SONGS.json) |
| Druun (DIIV) | no (0 stems) | 0 of 0 | 0 | no | stems culled on 2026-12-21, no sung sections (nothing to cut) |
| Wait (DIIV) | yes | 6 of 6 | 3 | no | ready: /Users/drwu/Projects/_outputs/girl-talk-sets/clean_build/v1/revival_01/GT_Revival_01.als (placed (1); LAST12_RESULTS.csv) |
| Oshin Subsume (DIIV) | yes | 6 of 6 | 1 | no | rejected: cut 01 is judge-clean on 8 placements (best 2.6, Db row 44) but fails the words check (14 words, mean probability 0.47 under 0.5). Detail: revival_01/LAST12_RESULTS.csv |
| Diiv-Dopamine (DIIV) | yes | 6 of 6 | 4 | no | ready: /Users/drwu/Projects/_outputs/girl-talk-sets/clean_build/v1/revival_01/GT_Revival_01.als (placed (2); LAST12_RESULTS.csv) |
| Diiv-Incarnate Devil (DIIV) | yes | 6 of 6 | 5 | no | ready: /Users/drwu/Projects/_outputs/girl-talk-sets/clean_build/v1/revival_01/GT_Revival_01.als (placed (1); LAST12_RESULTS.csv) |
| Diiv-Healthy Moon (DIIV) | yes | 6 of 6 | 2 | no | rejected by judge: best 9.3 clashes per 100 notes (Bb row 99, 81 notes), other cut 13.1, limit 4.7. Detail: revival_01/LAST12_RESULTS.csv |
| The Appleseed Cast Confession () | not traced | 0 of 0 | 9 | no | rejected: every cut that passed the judge failed the usability checks (words x9); chord-first pass (frozen v2.3, 2 st, 8% stretch): 9 of 9 cuts ranked, 1210 pairs over 44 bed rows, 536 clean pairs from 9 cuts, best 0.0 per 100 notes (23 notes, set B row 4) (data: abandoned_rescue_2026-12-19/work/R8_ALL.pkl, R8_SONGS.json; usability: revival_01/REV_SONGS.json) |
| The Appleseed Cast Sentence () | not traced | 0 of 0 | 20 | no | ready: /Users/drwu/Projects/_outputs/girl-talk-sets/clean_build/v1/revival_01/GT_Revival_01.als |
| The Appleseed Cast Strings () | not traced | 0 of 0 | 17 | no: removed in Dec 13 repair (strings_02) | ready: /Users/drwu/Projects/_outputs/girl-talk-sets/clean_build/v1/revival_01/GT_Revival_01.als |
| The Appleseed Cast 10 Storms () | not traced | 0 of 0 | 54 | no: removed in Dec 13 repair (10_storms_58) | ready: /Users/drwu/Projects/_outputs/girl-talk-sets/clean_build/v1/revival_01/GT_Revival_01.als |
| The Appleseed Cast Shaking Hands () | not traced | 0 of 0 | 6 | no | rejected: best 11.1 clashes per 100 notes over Bb row 99 (27 notes, +0 st), limit 4.7; chord-first pass (frozen v2.3, 2 st, 8% stretch): 5 of 6 cuts ranked, 50 pairs over 2 bed rows, 0 clean pairs from 0 cuts, best 11.1 per 100 notes (27 notes, set Bb row 99) (data: abandoned_rescue_2026-12-19/work/R8_ALL.pkl, R8_SONGS.json; usability: revival_01/REV_SONGS.json) |
| The Appleseed Cast Barrier Islands Do We Remain () | not traced | 0 of 0 | 1 | no | rejected: no cut survives the cut filters (8 or more beats, sung share .5 or more, lead-in 2 s or less, 10 or more judged notes, within 8 percent stretch of a bed tempo), or the song has no gridded cut; chord-first pass: 1 cuts on disk, 0 pairs; cut tempo 74.0 BPM, nearest stretch to any of 14 bed tempos (half, normal or double time) 8.1%, limit 8% (data: abandoned_rescue_2026-12-19/work/R8_ALL.pkl, R8_SONGS.json; usability: revival_01/REV_SONGS.json) |
| The Appleseed Cast The Argument () | not traced | 0 of 0 | 7 | yes, but removed in Dec 13 repair (the_argument_12) | in a current set |
| The Appleseed Cast 05 Santa Maria () | not traced | 0 of 0 | 16 | no | rejected: every cut that passed the judge failed the usability checks (words x2); chord-first pass (frozen v2.3, 2 st, 8% stretch): 10 of 16 cuts ranked, 100 pairs over 2 bed rows, 5 clean pairs from 3 cuts, best 0.0 per 100 notes (12 notes, set Bb row 99) (data: abandoned_rescue_2026-12-19/work/R8_ALL.pkl, R8_SONGS.json; usability: revival_01/REV_SONGS.json) |
| The Appleseed Cast 09 Kilgore Trout () | not traced | 0 of 0 | 9 | no | rejected: best 14.7 clashes per 100 notes over Bb row 99 (34 notes, -1 st), limit 4.7; chord-first pass (frozen v2.3, 2 st, 8% stretch): 1 of 9 cuts ranked, 10 pairs over 2 bed rows, 0 clean pairs from 0 cuts, best 11.8 per 100 notes (34 notes, set Bb row 138) (data: abandoned_rescue_2026-12-19/work/R8_ALL.pkl, R8_SONGS.json; usability: revival_01/REV_SONGS.json) |
| The Appleseed Cast Flowers Falling From Dying Hands () | not traced | 0 of 0 | 5 | no | rejected: every cut that passed the judge failed the usability checks (words x4); chord-first pass (frozen v2.3, 2 st, 8% stretch): 4 of 5 cuts ranked, 840 pairs over 42 bed rows, 343 clean pairs from 4 cuts, best 0.0 per 100 notes (27 notes, set Ab row 29) (data: abandoned_rescue_2026-12-19/work/R8_ALL.pkl, R8_SONGS.json; usability: revival_01/REV_SONGS.json) |
| The Appleseed Cast 08 Poseidon () | not traced | 0 of 0 | 1 | no | rejected: best 16.4 clashes per 100 notes over Bb row 99 (61 notes, +1 st), limit 4.7; chord-first pass (frozen v2.3, 2 st, 8% stretch): 1 of 1 cuts ranked, 10 pairs over 2 bed rows, 0 clean pairs from 0 cuts, best 14.8 per 100 notes (61 notes, set Bb row 138) (data: abandoned_rescue_2026-12-19/work/R8_ALL.pkl, R8_SONGS.json; usability: revival_01/REV_SONGS.json) |
| The Appleseed Cast And Nothing Less () | not traced | 0 of 0 | 10 | yes, but removed in Dec 13 repair (and_nothing_less_04) | in a current set |
| The Appleseed Cast Sunset Drama King () | not traced | 0 of 0 | 2 | no | rejected: every cut that passed the judge failed the usability checks (words x1); chord-first pass (frozen v2.3, 2 st, 8% stretch): 1 of 2 cuts ranked, 220 pairs over 44 bed rows, 87 clean pairs from 1 cuts, best 0.0 per 100 notes (91 notes, set Ab row 16) (data: abandoned_rescue_2026-12-19/work/R8_ALL.pkl, R8_SONGS.json; usability: revival_01/REV_SONGS.json) |
| The Appleseed Cast Adriatic To Black Sea () | not traced | 0 of 0 | 9 | no: removed in Dec 13 repair (adriatic_to_black_sea_07) | ready: /Users/drwu/Projects/_outputs/girl-talk-sets/clean_build/v1/revival_01/GT_Revival_01.als |
| The Appleseed Cast Decline () | not traced | 0 of 0 | 5 | no | ready: /Users/drwu/Projects/_outputs/girl-talk-sets/clean_build/v1/revival_01/GT_Revival_01.als |
| The Appleseed Cast 04 Mare Mortis () | not traced | 0 of 0 | 2 | no | rejected: every cut that passed the judge failed the usability checks (words x2); chord-first pass (frozen v2.3, 2 st, 8% stretch): 2 of 2 cuts ranked, 420 pairs over 42 bed rows, 126 clean pairs from 2 cuts, best 0.0 per 100 notes (20 notes, set Db row 1) (data: abandoned_rescue_2026-12-19/work/R8_ALL.pkl, R8_SONGS.json; usability: revival_01/REV_SONGS.json) |
| The Appleseed Cast North Star Ordination () | not traced | 0 of 0 | 2 | no | ready: /Users/drwu/Projects/_outputs/girl-talk-sets/clean_build/v1/revival_01/GT_Revival_01.als |
| The Appleseed Cast 01 The Immortal Soul Of Mundo Cani () | not traced | 0 of 0 | 8 | no | rejected: best 14.3 clashes per 100 notes over Bb row 99 (21 notes, -2 st), limit 4.7; chord-first pass (frozen v2.3, 2 st, 8% stretch): 3 of 8 cuts ranked, 30 pairs over 2 bed rows, 0 clean pairs from 0 cuts, best 9.5 per 100 notes (21 notes, set Bb row 138) (data: abandoned_rescue_2026-12-19/work/R8_ALL.pkl, R8_SONGS.json; usability: revival_01/REV_SONGS.json) |
| The Appleseed Cast Clearing Life () | not traced | 0 of 0 | 1 | no | ready: /Users/drwu/Projects/_outputs/girl-talk-sets/clean_build/v1/revival_01/GT_Revival_01.als |
| The Appleseed Cast View Of A Burning City Reprise () | not traced | 0 of 0 | 1 | no: removed in Dec 13 repair (view_of_a_burning_city_reprise_00) | rejected: no cut survives the cut filters (8 or more beats, sung share .5 or more, lead-in 2 s or less, 10 or more judged notes, within 8 percent stretch of a bed tempo), or the song has no gridded cut; chord-first pass (frozen v2.3, 2 st, 8% stretch): 1 of 1 cuts ranked, 110 pairs over 22 bed rows, 35 clean pairs from 1 cuts, best 0.0 per 100 notes (14 notes, set B row 8) (data: abandoned_rescue_2026-12-19/work/R8_ALL.pkl, R8_SONGS.json; usability: revival_01/REV_SONGS.json) |
| The Appleseed Cast The Last In A Line () | not traced | 0 of 0 | 1 | no | rejected: every cut that passed the judge failed the usability checks (words x1); chord-first pass (frozen v2.3, 2 st, 8% stretch): 1 of 1 cuts ranked, 10 pairs over 2 bed rows, 7 clean pairs from 1 cuts, best 0.0 per 100 notes (58 notes, set Bb row 99) (data: abandoned_rescue_2026-12-19/work/R8_ALL.pkl, R8_SONGS.json; usability: revival_01/REV_SONGS.json) |
| Tame Impala On Track () | not traced | 0 of 0 | 9 | yes, but removed in Dec 13 repair (tame_impala_on_track_03) | in a current set |
| Portishead Silence () | not traced | 0 of 0 | 6 | no | ready: /Users/drwu/Projects/_outputs/girl-talk-sets/clean_build/v1/revival_01/GT_Revival_01.als |
| The Life And Times Muscle Cars () | not traced | 0 of 0 | 3 | no | rejected: new FLAC-stem cuts (4); best judge result 3.6 clashes per 100 notes needs -2 st (cap 1.0 st), best within the cap 5.4 (A row 53), limit 4.7; 4th cut has no bed tempo within 8% stretch. Detail: revival_01/LAST12_RESULTS.csv |
| The Life And Times Dull Knives () | not traced | 0 of 0 | 9 | no | ready: /Users/drwu/Projects/_outputs/girl-talk-sets/clean_build/v1/revival_01/GT_Revival_01.als |
| A Perfect Circle Crimes () | not traced | 0 of 0 | 3 | no | ready: /Users/drwu/Projects/_outputs/girl-talk-sets/clean_build/v1/revival_01/GT_Revival_01.als |
| The Life And Times Let It Eat () | not traced | 0 of 0 | 3 | no | ready: /Users/drwu/Projects/_outputs/girl-talk-sets/clean_build/v1/revival_01/GT_Revival_01.als |
| A Perfect Circle Lullaby () | not traced | 0 of 0 | 3 | no | rejected: every cut that passed the judge failed the usability checks (words x2); chord-first pass (frozen v2.3, 2 st, 8% stretch): 2 of 3 cuts ranked, 430 pairs over 44 bed rows, 84 clean pairs from 2 cuts, best 0.0 per 100 notes (15 notes, set Ab row 1) (data: abandoned_rescue_2026-12-19/work/R8_ALL.pkl, R8_SONGS.json; usability: revival_01/REV_SONGS.json) |
| The Life And Times Confetti () | not traced | 0 of 0 | 3 | no | ready: /Users/drwu/Projects/_outputs/girl-talk-sets/clean_build/v1/revival_01/GT_Revival_01.als (placed (2); LAST12_RESULTS.csv) |
| Smashing Pumpkins Disarm () | not traced | 0 of 0 | 7 | yes, but removed in Dec 13 repair (smashing_pumpkins_disarm_04) | in a current set |
| Tame Impala One More Year () | not traced | 0 of 0 | 15 | yes, but removed in Dec 13 repair (tame_impala_one_more_year_00) | in a current set |
| The Life And Times Fall Of The Angry Clowns () | not traced | 0 of 0 | 5 | no | ready: /Users/drwu/Projects/_outputs/girl-talk-sets/clean_build/v1/revival_01/GT_Revival_01.als (placed (2); LAST12_RESULTS.csv) |
| The Life And Times Skateland () | not traced | 0 of 0 | 3 | no | rejected: 3 cuts from new FLAC stems, all 71.7 to 72.9 bpm; no bed tempo within 8% stretch (nearest 131.9 bpm), nothing could be judged. Detail: revival_01/LAST12_RESULTS.csv |
| The Life And Times Coat Of Arms () | not traced | 0 of 0 | 3 | no | ready: /Users/drwu/Projects/_outputs/girl-talk-sets/clean_build/v1/revival_01/GT_Revival_01.als |
| The Life And Times Catching Crumbs () | not traced | 0 of 0 | 3 | no | ready: /Users/drwu/Projects/_outputs/girl-talk-sets/clean_build/v1/revival_01/GT_Revival_01.als (placed (1); LAST12_RESULTS.csv) |
| Portishead Hunter () | not traced | 0 of 0 | 6 | no | ready: /Users/drwu/Projects/_outputs/girl-talk-sets/clean_build/v1/revival_01/GT_Revival_01.als |
| Stray Kids Do It () | not traced | 0 of 0 | 1 | no | rejected: no cut survives the cut filters (8 or more beats, sung share .5 or more, lead-in 2 s or less, 10 or more judged notes, within 8 percent stretch of a bed tempo), or the song has no gridded cut; chord-first pass: 1 cuts on disk, 0 pairs; cut tempo 160.0 BPM, nearest stretch to any of 14 bed tempos (half, normal or double time) 0.0%, limit 8% (data: abandoned_rescue_2026-12-19/work/R8_ALL.pkl, R8_SONGS.json; usability: revival_01/REV_SONGS.json) |
| Stray Kids Lose My Breath () | not traced | 0 of 0 | 3 | no | rejected: every cut that passed the judge failed the usability checks (words x2); chord-first pass (frozen v2.3, 2 st, 8% stretch): 3 of 3 cuts ranked, 30 pairs over 2 bed rows, 6 clean pairs from 3 cuts, best 3.0 per 100 notes (67 notes, set Bb row 138) (data: abandoned_rescue_2026-12-19/work/R8_ALL.pkl, R8_SONGS.json; usability: revival_01/REV_SONGS.json) |
| Stray Kids Ceremony () | not traced | 0 of 0 | 3 | no | rejected: every cut that passed the judge failed the usability checks (speech-like x1, words x2); chord-first pass (frozen v2.3, 2 st, 8% stretch): 3 of 3 cuts ranked, 360 pairs over 24 bed rows, 168 clean pairs from 3 cuts, best 0.0 per 100 notes (126 notes, set C row 10) (data: abandoned_rescue_2026-12-19/work/R8_ALL.pkl, R8_SONGS.json; usability: revival_01/REV_SONGS.json) |
| Brandy Best Friend () | not traced | 0 of 0 | 4 | no | rejected: Brandon removed Brandy and Michael Jackson from every set (REPAIR.md round 5, line 192); not re-added; 4 cuts on disk, none ranked (data: abandoned_rescue_2026-12-19/work/R8_ALL.pkl, R8_SONGS.json; usability: revival_01/REV_SONGS.json) |
| Freeway Tell Me Yeah () | not traced | 0 of 0 | 5 | no | rejected: every cut that passed the judge failed the usability checks (edge x4, speech-like x1); chord-first pass (frozen v2.3, 2 st, 8% stretch): 5 of 5 cuts ranked, 520 pairs over 24 bed rows, 130 clean pairs from 5 cuts, best 0.0 per 100 notes (14 notes, set C row 7) (data: abandoned_rescue_2026-12-19/work/R8_ALL.pkl, R8_SONGS.json; usability: revival_01/REV_SONGS.json) |
| Bilal Fast Lane () | not traced | 0 of 0 | 2 | no | rejected: every cut that passed the judge failed the usability checks (edge x2); chord-first pass (frozen v2.3, 2 st, 8% stretch): 2 of 2 cuts ranked, 200 pairs over 20 bed rows, 97 clean pairs from 2 cuts, best 0.0 per 100 notes (108 notes, set D row 11) (data: abandoned_rescue_2026-12-19/work/R8_ALL.pkl, R8_SONGS.json; usability: revival_01/REV_SONGS.json) |
| The Life And Times Little 4Notes () | not traced | 0 of 0 | 1 | no | rejected: new FLAC stems, but the vocal is one unbroken 191 s sung block (218 beats, limit 160) with no shorter phrase cut possible. Detail: revival_01/LAST12_RESULTS.csv |
| The Life And Times Pain Don T Hurt () | not traced | 0 of 0 | 2 | no | rejected: timing now established directly on the new MP3-source stem (old candidates sit a constant 25 to 30 ms off, no drift); of 5 new cuts 2 have no bed tempo within 8% stretch and 3 are judge-clean (4.7 or less) but fail usability (speech-like, edge, words). Detail: revival_01/LAST12_RESULTS.csv |
| Laufey Second Best () | not traced | 0 of 0 | 4 | no | ready: /Users/drwu/Projects/_outputs/girl-talk-sets/clean_build/v1/revival_01/GT_Revival_01.als |
| Laufey Clockwork () | not traced | 0 of 0 | 2 | no | rejected: every cut that passed the judge failed the usability checks (speech-like x2); chord-first pass (frozen v2.3, 2 st, 8% stretch): 2 of 2 cuts ranked, 440 pairs over 44 bed rows, 176 clean pairs from 2 cuts, best 0.5 per 100 notes (206 notes, set B row 67) (data: abandoned_rescue_2026-12-19/work/R8_ALL.pkl, R8_SONGS.json; usability: revival_01/REV_SONGS.json) |
| Laufey Lover Girl () | not traced | 0 of 0 | 2 | no | ready: /Users/drwu/Projects/_outputs/girl-talk-sets/clean_build/v1/revival_01/GT_Revival_01.als |
| Hooray For Earth Pulling Back () | not traced | 0 of 0 | 1 | no | rejected: every cut that passed the judge failed the usability checks (words x1); chord-first pass (frozen v2.3, 2 st, 8% stretch): 1 of 1 cuts ranked, 40 pairs over 8 bed rows, 16 clean pairs from 1 cuts, best 0.0 per 100 notes (25 notes, set E row 1) (data: abandoned_rescue_2026-12-19/work/R8_ALL.pkl, R8_SONGS.json; usability: revival_01/REV_SONGS.json) |
| Hooray For Earth Black Trees () | not traced | 0 of 0 | 6 | no | ready: /Users/drwu/Projects/_outputs/girl-talk-sets/clean_build/v1/revival_01/GT_Revival_01.als |
| Hooray For Earth Hey () | not traced | 0 of 0 | 5 | no | ready: /Users/drwu/Projects/_outputs/girl-talk-sets/clean_build/v1/revival_01/GT_Revival_01.als |
| Hooray For Earth Airs () | not traced | 0 of 0 | 8 | yes, but removed in Dec 13 repair (hooray_for_earth_airs_05) | in a current set |
| Hooray For Earth What D You Let Go Racy Lost () | not traced | 0 of 0 | 8 | no | ready: /Users/drwu/Projects/_outputs/girl-talk-sets/clean_build/v1/revival_01/GT_Revival_01.als |
| Shiner Jackie () | not traced | 0 of 0 | 4 | no | rejected: no cut survives the cut filters (8 or more beats, sung share .5 or more, lead-in 2 s or less, 10 or more judged notes, within 8 percent stretch of a bed tempo), or the song has no gridded cut; chord-first pass: 4 cuts on disk, 0 pairs; cut tempo 143.7/143.8/144.0 BPM, nearest stretch to any of 14 bed tempos (half, normal or double time) 8.2%, limit 8% (data: abandoned_rescue_2026-12-19/work/R8_ALL.pkl, R8_SONGS.json; usability: revival_01/REV_SONGS.json) |
| Hooray For Earth Happening () | not traced | 0 of 0 | 8 | no | rejected: best 7.7 clashes per 100 notes over Bb row 99 (26 notes, +0 st), limit 4.7; chord-first pass (frozen v2.3, 2 st, 8% stretch): 7 of 8 cuts ranked, 70 pairs over 2 bed rows, 0 clean pairs from 0 cuts, best 7.7 per 100 notes (26 notes, set Bb row 99) (data: abandoned_rescue_2026-12-19/work/R8_ALL.pkl, R8_SONGS.json; usability: revival_01/REV_SONGS.json) |
| Hooray For Earth Realize It S Not The Sun () | not traced | 0 of 0 | 2 | no | rejected: no cut survives the cut filters (8 or more beats, sung share .5 or more, lead-in 2 s or less, 10 or more judged notes, within 8 percent stretch of a bed tempo), or the song has no gridded cut; chord-first pass: 2 cuts on disk, 0 pairs; cut tempo 97.5/99.0 BPM, nearest stretch to any of 14 bed tempos (half, normal or double time) 0.0%, limit 8% (data: abandoned_rescue_2026-12-19/work/R8_ALL.pkl, R8_SONGS.json; usability: revival_01/REV_SONGS.json) |
| Hooray For Earth Wayout Racy Lost () | not traced | 0 of 0 | 7 | no | rejected: no cut survives the cut filters (8 or more beats, sung share .5 or more, lead-in 2 s or less, 10 or more judged notes, within 8 percent stretch of a bed tempo), or the song has no gridded cut; chord-first pass: 7 cuts on disk, 0 pairs; cut tempo 143.5/144.9/145.0 BPM, nearest stretch to any of 14 bed tempos (half, normal or double time) 8.1%, limit 8% (data: abandoned_rescue_2026-12-19/work/R8_ALL.pkl, R8_SONGS.json; usability: revival_01/REV_SONGS.json) |
| Hooray For Earth Pass () | not traced | 0 of 0 | 10 | no | ready: /Users/drwu/Projects/_outputs/girl-talk-sets/clean_build/v1/revival_01/GT_Revival_01.als |
| Hooray For Earth Say Enough () | not traced | 0 of 0 | 7 | no | ready: /Users/drwu/Projects/_outputs/girl-talk-sets/clean_build/v1/revival_01/GT_Revival_01.als |
| Hooray For Earth No Love () | not traced | 0 of 0 | 9 | no | ready: /Users/drwu/Projects/_outputs/girl-talk-sets/clean_build/v1/revival_01/GT_Revival_01.als |
| Hooray For Earth Same () | not traced | 0 of 0 | 5 | no | ready: /Users/drwu/Projects/_outputs/girl-talk-sets/clean_build/v1/revival_01/GT_Revival_01.als |
| Radiohead Decks Dark () | not traced | 0 of 0 | 7 | no | rejected: best 5.9 clashes per 100 notes over Bb row 99 (17 notes, +2 st), limit 4.7; chord-first pass (frozen v2.3, 2 st, 8% stretch): 5 of 7 cuts ranked, 50 pairs over 2 bed rows, 1 clean pairs from 1 cuts, best 4.0 per 100 notes (25 notes, set Bb row 138) (data: abandoned_rescue_2026-12-19/work/R8_ALL.pkl, R8_SONGS.json; usability: revival_01/REV_SONGS.json) |
| Shiner Not Too Much () | not traced | 0 of 0 | 10 | no | ready: /Users/drwu/Projects/_outputs/girl-talk-sets/clean_build/v1/revival_01/GT_Revival_01.als |
| Hooray For Earth 128 Keys Bside () | not traced | 0 of 0 | 7 | no | ready: /Users/drwu/Projects/_outputs/girl-talk-sets/clean_build/v1/revival_01/GT_Revival_01.als |
| Shiner Endless Summer () | not traced | 0 of 0 | 5 | no | ready: /Users/drwu/Projects/_outputs/girl-talk-sets/clean_build/v1/revival_01/GT_Revival_01.als |
| Goldfrapp Eat Yourself () | not traced | 0 of 0 | 11 | no | ready: /Users/drwu/Projects/_outputs/girl-talk-sets/clean_build/v1/revival_01/GT_Revival_01.als |
| Hooray For Earth Keys () | not traced | 0 of 0 | 6 | no | ready: /Users/drwu/Projects/_outputs/girl-talk-sets/clean_build/v1/revival_01/GT_Revival_01.als |
| Goldfrapp Caravan Girl () | not traced | 0 of 0 | 4 | no | ready: /Users/drwu/Projects/_outputs/girl-talk-sets/clean_build/v1/revival_01/GT_Revival_01.als |
| Hooray For Earth Hotel () | not traced | 0 of 0 | 7 | no | rejected: best 6.7 clashes per 100 notes over Bb row 99 (15 notes, -2 st), limit 4.7; chord-first pass (frozen v2.3, 2 st, 8% stretch): 4 of 7 cuts ranked, 40 pairs over 2 bed rows, 0 clean pairs from 0 cuts, best 6.7 per 100 notes (15 notes, set Bb row 99) (data: abandoned_rescue_2026-12-19/work/R8_ALL.pkl, R8_SONGS.json; usability: revival_01/REV_SONGS.json) |
| Shiner Broken Satellites () | not traced | 0 of 0 | 6 | no | ready: /Users/drwu/Projects/_outputs/girl-talk-sets/clean_build/v1/revival_01/GT_Revival_01.als |
| Shiner Lazarus () | not traced | 0 of 0 | 3 | no | ready: /Users/drwu/Projects/_outputs/girl-talk-sets/clean_build/v1/revival_01/GT_Revival_01.als |
| Hooray For Earth True Loves () | not traced | 0 of 0 | 6 | no | rejected: best 0.0 clashes per 100 notes over Bb row 99 (19 notes, +1 st), limit 4.7 |
| Goldfrapp Little Bird () | not traced | 0 of 0 | 4 | no | ready: /Users/drwu/Projects/_outputs/girl-talk-sets/clean_build/v1/revival_01/GT_Revival_01.als |
| Shiner My Mirror Hates Me () | not traced | 0 of 0 | 5 | no | rejected: best 8.9 clashes per 100 notes over Bb row 99 (90 notes, -1 st), limit 4.7; chord-first pass (frozen v2.3, 2 st, 8% stretch): 5 of 5 cuts ranked, 50 pairs over 2 bed rows, 0 clean pairs from 0 cuts, best 8.9 per 100 notes (90 notes, set Bb row 99) (data: abandoned_rescue_2026-12-19/work/R8_ALL.pkl, R8_SONGS.json; usability: revival_01/REV_SONGS.json) |
| Michael Jackson Thriller () | not traced | 0 of 0 | 7 | no | rejected: Brandon removed Brandy and Michael Jackson from every set (REPAIR.md round 5, line 192); not re-added; 7 cuts on disk, none ranked (data: abandoned_rescue_2026-12-19/work/R8_ALL.pkl, R8_SONGS.json; usability: revival_01/REV_SONGS.json) |

### Black drive and rap .als files

| File | Folder | Status | Replaced by or points to |
|---|---|---|---|
| RapSet_Prototype_v1.als | rap-set-plan/prototype_v1 | superseded | RapSet_Prototype_v5_rap_minus5.als |
| RapSet_Prototype_v2.als | rap-set-plan/prototype_v1 | superseded | RapSet_Prototype_v5_rap_minus5.als |
| Run4.als | rap-set-plan/runs_v1 | ready |  |
| Run3.als | rap-set-plan/runs_v1 | ready |  |
| Run2.als | rap-set-plan/runs_v1 | ready |  |
| RapSet_v1_M1only.als | rap-set-plan/set_v1 | superseded | RapSet_v5_rap_minus5.als |
| RapSet_v2.als | rap-set-plan/set_v1 | superseded | RapSet_v5_rap_minus5.als |
| RapSet_v1.als | rap-set-plan/set_v1 | superseded | RapSet_v5_rap_minus5.als |
| RapSet_Prototype_v4_rap_plus4.als | rap-set-plan/raps_up_v1 | superseded | RapSet_Prototype_v5_rap_minus5.als |
| RapSet_v3.als | rap-set-plan/raps_up_v1 | superseded | RapSet_v5_rap_minus5.als |
| RapSet_v4_rap_plus4.als | rap-set-plan/raps_up_v1 | superseded | RapSet_v5_rap_minus5.als |
| RapSet_Prototype_v3.als | rap-set-plan/raps_up_v1 | superseded | RapSet_Prototype_v5_rap_minus5.als |
| RapSet_Prototype_v5_rap_minus5.als | rap-set-plan/raps_up_v1 | ready |  |
| RapSet_v5_rap_minus5.als | rap-set-plan/raps_up_v1 | ready |  |
| GT_RapSong01_v2.als | girl-talk-rap-song-01-2026-12-16 | ready |  |
| GT_RapSong01.als | girl-talk-rap-song-01-2026-12-16 | superseded | GT_RapSong01_v2.als |
| GT_RapSong01_v2_apc40.als | girl-talk-rap-song-01-2026-12-16 | ready |  |
| scratch.als | girl-talk-rap-song-01-2026-12-16/work/fit | superseded | the current set for its key family (manifest_current.json) |
| GT_Song03.als | girl-talk-song-03-one-rap-2026-12-16 | ready |  |
| GT_Song03_apc40.als | girl-talk-song-03-one-rap-2026-12-16 | ready |  |

### Older revisions in clean_build (all superseded by the current set for their key family)

| Folder | .als files |
|---|---|
| /Users/drwu/Projects/_outputs/girl-talk-rap-song-01-2026-12-16 | 1 |
| /Users/drwu/Projects/_outputs/girl-talk-rap-song-01-2026-12-16/work/fit | 1 |
| /Users/drwu/Projects/_outputs/rap-set-plan/prototype_v1 | 2 |
| /Users/drwu/Projects/_outputs/rap-set-plan/raps_up_v1 | 6 |
| /Users/drwu/Projects/_outputs/rap-set-plan/runs_v1 | 3 |
| /Users/drwu/Projects/_outputs/rap-set-plan/set_v1 | 3 |
| clean_build/v1 | 41 |
| clean_build/v1/audition | 12 |
| clean_build/v1/families/A | 46 |
| clean_build/v1/families/Ab | 41 |
| clean_build/v1/families/B | 44 |
| clean_build/v1/families/Bb | 44 |
| clean_build/v1/families/D | 47 |
| clean_build/v1/families/Db | 51 |
| clean_build/v1/families/E | 38 |
| clean_build/v1/families/Eb | 34 |
| clean_build/v1/families/F | 60 |
| clean_build/v1/families/G | 41 |
| clean_build/v1/families/Gb | 33 |
| clean_build/v1/instruments | 2 |
| clean_build/v1/render_test | 12 |
| clean_build/v1/render_test_v2 | 8 |
| clean_build/v1/revival_01 | 1 |
| clean_build/v1/set_repair_2026-12-13/native_A | 1 |
| clean_build/v1/set_repair_2026-12-13/native_all | 15 |
| clean_build/v1/set_repair_2026-12-13/native_keys2 | 4 |
| clean_build/v1/set_repair_2026-12-13/native_r2 | 15 |
| clean_build/v1/set_repair_2026-12-13/native_r3 | 1 |
| clean_build/v1/set_repair_2026-12-13/native_rip | 1 |
| clean_build/v1/set_repair_2026-12-13/native_swap | 4 |
| clean_build/v1/set_repair_2026-12-13/native_tempo | 5 |
| clean_build/v1/top10_set | 11 |
| clean_build/v1/work/drafts | 4 |

<details><summary>/Users/drwu/Projects/_outputs/girl-talk-rap-song-01-2026-12-16 (1)</summary>

- GT_RapSong01.als

</details>

<details><summary>/Users/drwu/Projects/_outputs/girl-talk-rap-song-01-2026-12-16/work/fit (1)</summary>

- scratch.als

</details>

<details><summary>/Users/drwu/Projects/_outputs/rap-set-plan/prototype_v1 (2)</summary>

- RapSet_Prototype_v1.als
- RapSet_Prototype_v2.als

</details>

<details><summary>/Users/drwu/Projects/_outputs/rap-set-plan/raps_up_v1 (6)</summary>

- RapSet_Prototype_v3.als
- RapSet_Prototype_v4_rap_plus4.als
- RapSet_Prototype_v5_rap_minus5.als
- RapSet_v3.als
- RapSet_v4_rap_plus4.als
- RapSet_v5_rap_minus5.als

</details>

<details><summary>/Users/drwu/Projects/_outputs/rap-set-plan/runs_v1 (3)</summary>

- Run2.als
- Run3.als
- Run4.als

</details>

<details><summary>/Users/drwu/Projects/_outputs/rap-set-plan/set_v1 (3)</summary>

- RapSet_v1.als
- RapSet_v1_M1only.als
- RapSet_v2.als

</details>

<details><summary>clean_build/v1 (41)</summary>

- GT_Clean_C_pilot.als
- GT_Clean_C_pilot_keys.als
- GT_Clean_C_pilot_keys_parked.als
- GT_Clean_C_pilot_keys_r2.als
- GT_Clean_C_pilot_keys_r2_parked.als
- GT_Clean_C_pilot_keys_r3.als
- GT_Clean_C_pilot_keys_r3_parked.als
- GT_Clean_C_pilot_keys_rF.als
- GT_Clean_C_pilot_keys_rF_parked.als
- GT_Clean_C_pilot_keys_rK.als
- GT_Clean_C_pilot_keys_rK_parked.als
- GT_Clean_C_pilot_keys_rN.als
- GT_Clean_C_pilot_keys_rN_parked.als
- GT_Clean_C_pilot_keys_rS.als
- GT_Clean_C_pilot_keys_rS_parked.als
- GT_Clean_C_pilot_keys_rT.als
- GT_Clean_C_pilot_keys_rT_parked.als
- GT_Clean_C_pilot_keys_rT_parked_keyfix.als
- GT_Clean_C_pilot_keys_rT_stretchfix.als
- GT_Clean_C_pilot_keys_rT_stretchfix_fix2.als
- GT_Clean_C_pilot_keys_rT_stretchfix_fix2_fix3.als
- GT_Clean_C_pilot_keys_rT_stretchfix_fix2_rescue.als
- GT_Clean_C_pilot_keys_rT_stretchfix_fix2_rescue_fix3.als
- GT_Clean_C_pilot_keys_rT_stretchfix_fix2_rescue_keyfix.als
- GT_Clean_C_pilot_keys_rT_stretchfix_fix2_rescue_keyfix_fix3.als
- GT_Clean_C_pilot_keys_rT_stretchfix_fix2_rescue_keyfix_fix4.als
- GT_Clean_C_pilot_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6.als
- GT_Clean_C_pilot_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox.als
- GT_Clean_C_pilot_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_keys2.als
- GT_Clean_C_pilot_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_keys2_ripcut.als
- GT_Clean_C_pilot_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r10.als
- GT_Clean_C_pilot_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r11.als
- GT_Clean_C_pilot_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r2.als
- GT_Clean_C_pilot_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r3.als
- GT_Clean_C_pilot_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r4.als
- GT_Clean_C_pilot_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r5.als
- GT_Clean_C_pilot_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r6.als
- GT_Clean_C_pilot_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r7.als
- GT_Clean_C_pilot_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r8.als
- GT_Clean_C_pilot_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r9.als
- GT_Clean_C_pilot_tempofix.als

</details>

<details><summary>clean_build/v1/audition (12)</summary>

- GT_Audition_A.als
- GT_Audition_Ab.als
- GT_Audition_B.als
- GT_Audition_Bb.als
- GT_Audition_C.als
- GT_Audition_D.als
- GT_Audition_Db.als
- GT_Audition_E.als
- GT_Audition_Eb.als
- GT_Audition_G.als
- GT_Audition_Gb.als
- GT_Audition_Jigsaw.als

</details>

<details><summary>clean_build/v1/families/A (46)</summary>

- GT_Clean_A.als
- GT_Clean_A_keys.als
- GT_Clean_A_keys_parked.als
- GT_Clean_A_keys_r2.als
- GT_Clean_A_keys_r2_parked.als
- GT_Clean_A_keys_r3.als
- GT_Clean_A_keys_r3_parked.als
- GT_Clean_A_keys_rF.als
- GT_Clean_A_keys_rF_parked.als
- GT_Clean_A_keys_rK.als
- GT_Clean_A_keys_rK_parked.als
- GT_Clean_A_keys_rN.als
- GT_Clean_A_keys_rN_parked.als
- GT_Clean_A_keys_rS.als
- GT_Clean_A_keys_rS_parked.als
- GT_Clean_A_keys_rT.als
- GT_Clean_A_keys_rT_parked.als
- GT_Clean_A_keys_rT_parked_keyfix.als
- GT_Clean_A_keys_rU.als
- GT_Clean_A_keys_rU_stretchfix.als
- GT_Clean_A_keys_rU_stretchfix_fix2.als
- GT_Clean_A_keys_rU_stretchfix_fix2_fix3.als
- GT_Clean_A_keys_rU_stretchfix_fix2_rescue.als
- GT_Clean_A_keys_rU_stretchfix_fix2_rescue_fix3.als
- GT_Clean_A_keys_rU_stretchfix_fix2_rescue_keyfix.als
- GT_Clean_A_keys_rU_stretchfix_fix2_rescue_keyfix_fix3.als
- GT_Clean_A_keys_rU_stretchfix_fix2_rescue_keyfix_fix4.als
- GT_Clean_A_keys_rU_stretchfix_fix2_rescue_keyfix_fix5.als
- GT_Clean_A_keys_rU_stretchfix_fix2_rescue_keyfix_fix5_fix6.als
- GT_Clean_A_keys_rU_stretchfix_fix2_rescue_keyfix_fix5_fix7.als
- GT_Clean_A_keys_rU_stretchfix_fix2_rescue_keyfix_fix5_fix7_fix8.als
- GT_Clean_A_keys_rU_stretchfix_fix2_rescue_keyfix_fix5_fix7_fix8_onevox.als
- GT_Clean_A_keys_rU_stretchfix_fix2_rescue_keyfix_fix5_fix7_fix8_onevox_r10.als
- GT_Clean_A_keys_rU_stretchfix_fix2_rescue_keyfix_fix5_fix7_fix8_onevox_r11.als
- GT_Clean_A_keys_rU_stretchfix_fix2_rescue_keyfix_fix5_fix7_fix8_onevox_r12.als
- GT_Clean_A_keys_rU_stretchfix_fix2_rescue_keyfix_fix5_fix7_fix8_onevox_r2.als
- GT_Clean_A_keys_rU_stretchfix_fix2_rescue_keyfix_fix5_fix7_fix8_onevox_r3.als
- GT_Clean_A_keys_rU_stretchfix_fix2_rescue_keyfix_fix5_fix7_fix8_onevox_r4.als
- GT_Clean_A_keys_rU_stretchfix_fix2_rescue_keyfix_fix5_fix7_fix8_onevox_r5.als
- GT_Clean_A_keys_rU_stretchfix_fix2_rescue_keyfix_fix5_fix7_fix8_onevox_r6.als
- GT_Clean_A_keys_rU_stretchfix_fix2_rescue_keyfix_fix5_fix7_fix8_onevox_r7.als
- GT_Clean_A_keys_rU_stretchfix_fix2_rescue_keyfix_fix5_fix7_fix8_onevox_r8.als
- GT_Clean_A_keys_rU_stretchfix_fix2_rescue_keyfix_fix5_fix7_fix8_onevox_r9.als
- GT_Clean_A_keys_rU_stretchfix_fix2_rescue_keyfix_fix5_fix7_fix8_onevox_tempo.als
- GT_Clean_A_keys_rU_stretchfix_fix2_rescue_keyfix_fix5_fix7_fix8_onevox_tempo_keys2.als
- GT_Clean_A_tempofix.als

</details>

<details><summary>clean_build/v1/families/Ab (41)</summary>

- GT_Clean_Ab.als
- GT_Clean_Ab_keys.als
- GT_Clean_Ab_keys_parked.als
- GT_Clean_Ab_keys_r2.als
- GT_Clean_Ab_keys_r2_parked.als
- GT_Clean_Ab_keys_r3.als
- GT_Clean_Ab_keys_r3_parked.als
- GT_Clean_Ab_keys_rF.als
- GT_Clean_Ab_keys_rF_parked.als
- GT_Clean_Ab_keys_rK.als
- GT_Clean_Ab_keys_rK_parked.als
- GT_Clean_Ab_keys_rN.als
- GT_Clean_Ab_keys_rN_parked.als
- GT_Clean_Ab_keys_rS.als
- GT_Clean_Ab_keys_rS_parked.als
- GT_Clean_Ab_keys_rT.als
- GT_Clean_Ab_keys_rT_parked.als
- GT_Clean_Ab_keys_rT_parked_keyfix.als
- GT_Clean_Ab_keys_rU.als
- GT_Clean_Ab_keys_rU_stretchfix.als
- GT_Clean_Ab_keys_rU_stretchfix_fix2.als
- GT_Clean_Ab_keys_rU_stretchfix_fix2_fix3.als
- GT_Clean_Ab_keys_rU_stretchfix_fix2_rescue.als
- GT_Clean_Ab_keys_rU_stretchfix_fix2_rescue_fix3.als
- GT_Clean_Ab_keys_rU_stretchfix_fix2_rescue_keyfix.als
- GT_Clean_Ab_keys_rU_stretchfix_fix2_rescue_keyfix_fix3.als
- GT_Clean_Ab_keys_rU_stretchfix_fix2_rescue_keyfix_fix4.als
- GT_Clean_Ab_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix6.als
- GT_Clean_Ab_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox.als
- GT_Clean_Ab_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r10.als
- GT_Clean_Ab_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r11.als
- GT_Clean_Ab_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r12.als
- GT_Clean_Ab_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r2.als
- GT_Clean_Ab_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r3.als
- GT_Clean_Ab_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r4.als
- GT_Clean_Ab_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r5.als
- GT_Clean_Ab_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r6.als
- GT_Clean_Ab_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r7.als
- GT_Clean_Ab_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r8.als
- GT_Clean_Ab_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r9.als
- GT_Clean_Ab_tempofix.als

</details>

<details><summary>clean_build/v1/families/B (44)</summary>

- GT_Clean_B.als
- GT_Clean_B_keys.als
- GT_Clean_B_keys_parked.als
- GT_Clean_B_keys_parked_r3.als
- GT_Clean_B_keys_parked_r4.als
- GT_Clean_B_keys_r2.als
- GT_Clean_B_keys_r3.als
- GT_Clean_B_keys_r4.als
- GT_Clean_B_keys_rF.als
- GT_Clean_B_keys_rF_parked.als
- GT_Clean_B_keys_rK.als
- GT_Clean_B_keys_rK_parked.als
- GT_Clean_B_keys_rN.als
- GT_Clean_B_keys_rN_parked.als
- GT_Clean_B_keys_rS.als
- GT_Clean_B_keys_rS_parked.als
- GT_Clean_B_keys_rT.als
- GT_Clean_B_keys_rT_parked.als
- GT_Clean_B_keys_rT_parked_keyfix.als
- GT_Clean_B_keys_rU.als
- GT_Clean_B_keys_rU_stretchfix.als
- GT_Clean_B_keys_rU_stretchfix_fix2.als
- GT_Clean_B_keys_rU_stretchfix_fix2_fix3.als
- GT_Clean_B_keys_rU_stretchfix_fix2_rescue.als
- GT_Clean_B_keys_rU_stretchfix_fix2_rescue_fix3.als
- GT_Clean_B_keys_rU_stretchfix_fix2_rescue_keyfix.als
- GT_Clean_B_keys_rU_stretchfix_fix2_rescue_keyfix_fix3.als
- GT_Clean_B_keys_rU_stretchfix_fix2_rescue_keyfix_fix4.als
- GT_Clean_B_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix6.als
- GT_Clean_B_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix7.als
- GT_Clean_B_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix7_onevox.als
- GT_Clean_B_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix7_onevox_keys2.als
- GT_Clean_B_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix7_onevox_r10.als
- GT_Clean_B_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix7_onevox_r11.als
- GT_Clean_B_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix7_onevox_r12.als
- GT_Clean_B_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix7_onevox_r2.als
- GT_Clean_B_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix7_onevox_r3.als
- GT_Clean_B_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix7_onevox_r4.als
- GT_Clean_B_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix7_onevox_r5.als
- GT_Clean_B_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix7_onevox_r6.als
- GT_Clean_B_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix7_onevox_r7.als
- GT_Clean_B_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix7_onevox_r8.als
- GT_Clean_B_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix7_onevox_r9.als
- GT_Clean_B_tempofix.als

</details>

<details><summary>clean_build/v1/families/Bb (44)</summary>

- GT_Clean_Bb.als
- GT_Clean_Bb_keys.als
- GT_Clean_Bb_keys_r2.als
- GT_Clean_Bb_keys_r2_parked.als
- GT_Clean_Bb_keys_r3.als
- GT_Clean_Bb_keys_rF.als
- GT_Clean_Bb_keys_rF_parked.als
- GT_Clean_Bb_keys_rK.als
- GT_Clean_Bb_keys_rK_parked.als
- GT_Clean_Bb_keys_rN.als
- GT_Clean_Bb_keys_rN_parked.als
- GT_Clean_Bb_keys_rS.als
- GT_Clean_Bb_keys_rS_parked.als
- GT_Clean_Bb_keys_rT.als
- GT_Clean_Bb_keys_rT_parked.als
- GT_Clean_Bb_keys_rT_parked_keyfix.als
- GT_Clean_Bb_keys_rT_stretchfix.als
- GT_Clean_Bb_keys_rT_stretchfix_fix2.als
- GT_Clean_Bb_keys_rT_stretchfix_fix2_fix3.als
- GT_Clean_Bb_keys_rT_stretchfix_fix2_rescue.als
- GT_Clean_Bb_keys_rT_stretchfix_fix2_rescue_fix3.als
- GT_Clean_Bb_keys_rT_stretchfix_fix2_rescue_keyfix.als
- GT_Clean_Bb_keys_rT_stretchfix_fix2_rescue_keyfix_fix3.als
- GT_Clean_Bb_keys_rT_stretchfix_fix2_rescue_keyfix_fix4.als
- GT_Clean_Bb_keys_rT_stretchfix_fix2_rescue_keyfix_fix5.als
- GT_Clean_Bb_keys_rT_stretchfix_fix2_rescue_keyfix_fix5_fix6.als
- GT_Clean_Bb_keys_rT_stretchfix_fix2_rescue_keyfix_fix5_fix7.als
- GT_Clean_Bb_keys_rT_stretchfix_fix2_rescue_keyfix_fix5_fix7_fix8.als
- GT_Clean_Bb_keys_rT_stretchfix_fix2_rescue_keyfix_fix5_fix7_fix8_onevox.als
- GT_Clean_Bb_keys_rT_stretchfix_fix2_rescue_keyfix_fix5_fix7_fix8_onevox_r10.als
- GT_Clean_Bb_keys_rT_stretchfix_fix2_rescue_keyfix_fix5_fix7_fix8_onevox_r11.als
- GT_Clean_Bb_keys_rT_stretchfix_fix2_rescue_keyfix_fix5_fix7_fix8_onevox_r12.als
- GT_Clean_Bb_keys_rT_stretchfix_fix2_rescue_keyfix_fix5_fix7_fix8_onevox_r13.als
- GT_Clean_Bb_keys_rT_stretchfix_fix2_rescue_keyfix_fix5_fix7_fix8_onevox_r2.als
- GT_Clean_Bb_keys_rT_stretchfix_fix2_rescue_keyfix_fix5_fix7_fix8_onevox_r3.als
- GT_Clean_Bb_keys_rT_stretchfix_fix2_rescue_keyfix_fix5_fix7_fix8_onevox_r4.als
- GT_Clean_Bb_keys_rT_stretchfix_fix2_rescue_keyfix_fix5_fix7_fix8_onevox_r5.als
- GT_Clean_Bb_keys_rT_stretchfix_fix2_rescue_keyfix_fix5_fix7_fix8_onevox_r6.als
- GT_Clean_Bb_keys_rT_stretchfix_fix2_rescue_keyfix_fix5_fix7_fix8_onevox_r7.als
- GT_Clean_Bb_keys_rT_stretchfix_fix2_rescue_keyfix_fix5_fix7_fix8_onevox_r8.als
- GT_Clean_Bb_keys_rT_stretchfix_fix2_rescue_keyfix_fix5_fix7_fix8_onevox_r9.als
- GT_Clean_Bb_keys_rT_stretchfix_fix2_rescue_keyfix_fix5_fix7_fix8_onevox_tempo.als
- GT_Clean_Bb_keys_rT_warpfix.als
- GT_Clean_Bb_tempofix.als

</details>

<details><summary>clean_build/v1/families/D (47)</summary>

- GT_Clean_D.als
- GT_Clean_D_keys.als
- GT_Clean_D_keys_r2.als
- GT_Clean_D_keys_r2_parked.als
- GT_Clean_D_keys_r3.als
- GT_Clean_D_keys_r3_parked.als
- GT_Clean_D_keys_rK.als
- GT_Clean_D_keys_rK_parked.als
- GT_Clean_D_keys_rN.als
- GT_Clean_D_keys_rN_parked.als
- GT_Clean_D_keys_rS.als
- GT_Clean_D_keys_rS_parked.als
- GT_Clean_D_keys_rT.als
- GT_Clean_D_keys_rT_parked.als
- GT_Clean_D_keys_rT_parked_keyfix.als
- GT_Clean_D_keys_rT_stretchfix.als
- GT_Clean_D_keys_rT_stretchfix_fix2.als
- GT_Clean_D_keys_rT_stretchfix_fix2_fix3.als
- GT_Clean_D_keys_rT_stretchfix_fix2_rescue.als
- GT_Clean_D_keys_rT_stretchfix_fix2_rescue_fix3.als
- GT_Clean_D_keys_rT_stretchfix_fix2_rescue_keyfix.als
- GT_Clean_D_keys_rT_stretchfix_fix2_rescue_keyfix_fix3.als
- GT_Clean_D_keys_rT_stretchfix_fix2_rescue_keyfix_fix4.als
- GT_Clean_D_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6.als
- GT_Clean_D_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_apc40.als
- GT_Clean_D_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_apc40_onevox.als
- GT_Clean_D_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_apc40_onevox_r10.als
- GT_Clean_D_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_apc40_onevox_r2.als
- GT_Clean_D_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_apc40_onevox_r3.als
- GT_Clean_D_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_apc40_onevox_r4.als
- GT_Clean_D_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_apc40_onevox_r5.als
- GT_Clean_D_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_apc40_onevox_r6.als
- GT_Clean_D_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_apc40_onevox_r7.als
- GT_Clean_D_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_apc40_onevox_r8.als
- GT_Clean_D_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_apc40_onevox_r9.als
- GT_Clean_D_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox.als
- GT_Clean_D_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r2.als
- GT_Clean_D_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r3.als
- GT_Clean_D_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r4.als
- GT_Clean_D_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r5.als
- GT_Clean_D_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r6.als
- GT_Clean_D_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r7.als
- GT_Clean_D_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r8.als
- GT_Clean_D_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r9.als
- GT_Clean_D_t7.als
- GT_Clean_D_t7_tempofix.als
- GT_Clean_D_tempofix.als

</details>

<details><summary>clean_build/v1/families/Db (51)</summary>

- GT_Clean_Db.als
- GT_Clean_Db2_keys.als
- GT_Clean_Db2_keys_parked.als
- GT_Clean_Db2_keys_r2.als
- GT_Clean_Db2_keys_r2_parked.als
- GT_Clean_Db2_keys_r3.als
- GT_Clean_Db2_keys_r3_parked.als
- GT_Clean_Db2_keys_rF.als
- GT_Clean_Db2_keys_rF_parked.als
- GT_Clean_Db2_keys_rK.als
- GT_Clean_Db2_keys_rK_parked.als
- GT_Clean_Db2_keys_rN.als
- GT_Clean_Db2_keys_rN_parked.als
- GT_Clean_Db2_keys_rS.als
- GT_Clean_Db2_keys_rS_parked.als
- GT_Clean_Db2_keys_rT.als
- GT_Clean_Db2_keys_rT_parked.als
- GT_Clean_Db2_keys_rT_parked_keyfix.als
- GT_Clean_Db2_keys_rU.als
- GT_Clean_Db2_keys_rU_stretchfix.als
- GT_Clean_Db2_keys_rU_stretchfix_fix2.als
- GT_Clean_Db2_keys_rU_stretchfix_fix2_fix3.als
- GT_Clean_Db2_keys_rU_stretchfix_fix2_rescue.als
- GT_Clean_Db2_keys_rU_stretchfix_fix2_rescue_fix3.als
- GT_Clean_Db2_keys_rU_stretchfix_fix2_rescue_keyfix.als
- GT_Clean_Db2_keys_rU_stretchfix_fix2_rescue_keyfix_fix3.als
- GT_Clean_Db2_keys_rU_stretchfix_fix2_rescue_keyfix_fix4.als
- GT_Clean_Db2_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix6.als
- GT_Clean_Db2_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix6_apc40.als
- GT_Clean_Db2_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix6_apc40_onevox.als
- GT_Clean_Db2_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix6_apc40_onevox_r10.als
- GT_Clean_Db2_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix6_apc40_onevox_r11.als
- GT_Clean_Db2_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix6_apc40_onevox_r2.als
- GT_Clean_Db2_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix6_apc40_onevox_r3.als
- GT_Clean_Db2_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix6_apc40_onevox_r4.als
- GT_Clean_Db2_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix6_apc40_onevox_r5.als
- GT_Clean_Db2_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix6_apc40_onevox_r6.als
- GT_Clean_Db2_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix6_apc40_onevox_r7.als
- GT_Clean_Db2_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix6_apc40_onevox_r8.als
- GT_Clean_Db2_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix6_apc40_onevox_r9.als
- GT_Clean_Db2_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox.als
- GT_Clean_Db2_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r10.als
- GT_Clean_Db2_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r2.als
- GT_Clean_Db2_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r3.als
- GT_Clean_Db2_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r4.als
- GT_Clean_Db2_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r5.als
- GT_Clean_Db2_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r6.als
- GT_Clean_Db2_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r7.als
- GT_Clean_Db2_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r8.als
- GT_Clean_Db2_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r9.als
- GT_Clean_Db_t7.als

</details>

<details><summary>clean_build/v1/families/E (38)</summary>

- GT_Clean_E.als
- GT_Clean_E_keys.als
- GT_Clean_E_keys_parked.als
- GT_Clean_E_keys_r2.als
- GT_Clean_E_keys_r2_parked.als
- GT_Clean_E_keys_r3.als
- GT_Clean_E_keys_rK.als
- GT_Clean_E_keys_rK_parked.als
- GT_Clean_E_keys_rN.als
- GT_Clean_E_keys_rN_parked.als
- GT_Clean_E_keys_rS.als
- GT_Clean_E_keys_rS_parked.als
- GT_Clean_E_keys_rS_parked_keyfix.als
- GT_Clean_E_keys_rS_stretchfix.als
- GT_Clean_E_keys_rS_stretchfix_fix2.als
- GT_Clean_E_keys_rS_stretchfix_fix2_fix3.als
- GT_Clean_E_keys_rS_stretchfix_fix2_rescue.als
- GT_Clean_E_keys_rS_stretchfix_fix2_rescue_fix3.als
- GT_Clean_E_keys_rS_stretchfix_fix2_rescue_keyfix.als
- GT_Clean_E_keys_rS_stretchfix_fix2_rescue_keyfix_fix3.als
- GT_Clean_E_keys_rS_stretchfix_fix2_rescue_keyfix_fix4.als
- GT_Clean_E_keys_rS_stretchfix_fix2_rescue_keyfix_fix4_fix6.als
- GT_Clean_E_keys_rS_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox.als
- GT_Clean_E_keys_rS_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r10.als
- GT_Clean_E_keys_rS_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r11.als
- GT_Clean_E_keys_rS_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r12.als
- GT_Clean_E_keys_rS_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r13.als
- GT_Clean_E_keys_rS_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r14.als
- GT_Clean_E_keys_rS_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r2.als
- GT_Clean_E_keys_rS_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r3.als
- GT_Clean_E_keys_rS_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r4.als
- GT_Clean_E_keys_rS_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r5.als
- GT_Clean_E_keys_rS_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r6.als
- GT_Clean_E_keys_rS_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r7.als
- GT_Clean_E_keys_rS_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r8.als
- GT_Clean_E_keys_rS_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r9.als
- GT_Clean_E_keys_rS_warpfix.als
- GT_Clean_E_tempofix.als

</details>

<details><summary>clean_build/v1/families/Eb (34)</summary>

- GT_Clean_Eb.als
- GT_Clean_Eb_keys.als
- GT_Clean_Eb_keys_parked.als
- GT_Clean_Eb_keys_r2.als
- GT_Clean_Eb_keys_r2_parked.als
- GT_Clean_Eb_keys_r3.als
- GT_Clean_Eb_keys_r3_parked.als
- GT_Clean_Eb_keys_rN.als
- GT_Clean_Eb_keys_rN_parked.als
- GT_Clean_Eb_keys_rS.als
- GT_Clean_Eb_keys_rS_parked.als
- GT_Clean_Eb_keys_rT.als
- GT_Clean_Eb_keys_rT_parked.als
- GT_Clean_Eb_keys_rT_parked_keyfix.als
- GT_Clean_Eb_keys_rT_stretchfix.als
- GT_Clean_Eb_keys_rT_stretchfix_fix2.als
- GT_Clean_Eb_keys_rT_stretchfix_fix2_fix3.als
- GT_Clean_Eb_keys_rT_stretchfix_fix2_rescue.als
- GT_Clean_Eb_keys_rT_stretchfix_fix2_rescue_fix3.als
- GT_Clean_Eb_keys_rT_stretchfix_fix2_rescue_keyfix.als
- GT_Clean_Eb_keys_rT_stretchfix_fix2_rescue_keyfix_fix3.als
- GT_Clean_Eb_keys_rT_stretchfix_fix2_rescue_keyfix_fix4.als
- GT_Clean_Eb_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6.als
- GT_Clean_Eb_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox.als
- GT_Clean_Eb_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_keys2.als
- GT_Clean_Eb_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r2.als
- GT_Clean_Eb_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r3.als
- GT_Clean_Eb_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r4.als
- GT_Clean_Eb_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r5.als
- GT_Clean_Eb_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r6.als
- GT_Clean_Eb_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r7.als
- GT_Clean_Eb_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r8.als
- GT_Clean_Eb_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r9.als
- GT_Clean_Eb_tempofix.als

</details>

<details><summary>clean_build/v1/families/F (60)</summary>

- GT_Clean_F.als
- GT_Clean_F_keys.als
- GT_Clean_F_keys_parked.als
- GT_Clean_F_keys_r2.als
- GT_Clean_F_keys_r2_parked.als
- GT_Clean_F_keys_r3.als
- GT_Clean_F_keys_r3_parked.als
- GT_Clean_F_keys_r4.als
- GT_Clean_F_keys_r4_parked.als
- GT_Clean_F_keys_rF.als
- GT_Clean_F_keys_rF_parked.als
- GT_Clean_F_keys_rK.als
- GT_Clean_F_keys_rK_parked.als
- GT_Clean_F_keys_rN.als
- GT_Clean_F_keys_rN_parked.als
- GT_Clean_F_keys_rS.als
- GT_Clean_F_keys_rS_parked.als
- GT_Clean_F_keys_rS_parked_keyfix.als
- GT_Clean_F_keys_rS_stretchfix.als
- GT_Clean_F_keys_rS_stretchfix_fix2.als
- GT_Clean_F_keys_rS_stretchfix_fix2_fix3.als
- GT_Clean_F_keys_rS_stretchfix_fix2_rescue.als
- GT_Clean_F_keys_rS_stretchfix_fix2_rescue_fix3.als
- GT_Clean_F_keys_rS_stretchfix_fix2_rescue_keyfix.als
- GT_Clean_F_keys_rS_stretchfix_fix2_rescue_keyfix_fix3.als
- GT_Clean_F_keys_rS_stretchfix_fix2_rescue_keyfix_fix4.als
- GT_Clean_F_keys_rS_stretchfix_fix2_rescue_keyfix_fix5.als
- GT_Clean_F_keys_rS_stretchfix_fix2_rescue_keyfix_fix5_fix6.als
- GT_Clean_F_keys_rS_stretchfix_fix2_rescue_keyfix_fix5_fix6_fix8.als
- GT_Clean_F_keys_rS_stretchfix_fix2_rescue_keyfix_fix5_fix6_fix8_apc40.als
- GT_Clean_F_keys_rS_stretchfix_fix2_rescue_keyfix_fix5_fix6_fix8_apc40_onevox.als
- GT_Clean_F_keys_rS_stretchfix_fix2_rescue_keyfix_fix5_fix6_fix8_apc40_onevox_r10.als
- GT_Clean_F_keys_rS_stretchfix_fix2_rescue_keyfix_fix5_fix6_fix8_apc40_onevox_r11.als
- GT_Clean_F_keys_rS_stretchfix_fix2_rescue_keyfix_fix5_fix6_fix8_apc40_onevox_r12.als
- GT_Clean_F_keys_rS_stretchfix_fix2_rescue_keyfix_fix5_fix6_fix8_apc40_onevox_r13.als
- GT_Clean_F_keys_rS_stretchfix_fix2_rescue_keyfix_fix5_fix6_fix8_apc40_onevox_r14.als
- GT_Clean_F_keys_rS_stretchfix_fix2_rescue_keyfix_fix5_fix6_fix8_apc40_onevox_r2.als
- GT_Clean_F_keys_rS_stretchfix_fix2_rescue_keyfix_fix5_fix6_fix8_apc40_onevox_r3.als
- GT_Clean_F_keys_rS_stretchfix_fix2_rescue_keyfix_fix5_fix6_fix8_apc40_onevox_r4.als
- GT_Clean_F_keys_rS_stretchfix_fix2_rescue_keyfix_fix5_fix6_fix8_apc40_onevox_r5.als
- GT_Clean_F_keys_rS_stretchfix_fix2_rescue_keyfix_fix5_fix6_fix8_apc40_onevox_r6.als
- GT_Clean_F_keys_rS_stretchfix_fix2_rescue_keyfix_fix5_fix6_fix8_apc40_onevox_r7.als
- GT_Clean_F_keys_rS_stretchfix_fix2_rescue_keyfix_fix5_fix6_fix8_apc40_onevox_r8.als
- GT_Clean_F_keys_rS_stretchfix_fix2_rescue_keyfix_fix5_fix6_fix8_apc40_onevox_r9.als
- GT_Clean_F_keys_rS_stretchfix_fix2_rescue_keyfix_fix5_fix6_fix8_apc40_onevox_tempo.als
- GT_Clean_F_keys_rS_stretchfix_fix2_rescue_keyfix_fix5_fix6_fix8_onevox.als
- GT_Clean_F_keys_rS_stretchfix_fix2_rescue_keyfix_fix5_fix6_fix8_onevox_r10.als
- GT_Clean_F_keys_rS_stretchfix_fix2_rescue_keyfix_fix5_fix6_fix8_onevox_r11.als
- GT_Clean_F_keys_rS_stretchfix_fix2_rescue_keyfix_fix5_fix6_fix8_onevox_r12.als
- GT_Clean_F_keys_rS_stretchfix_fix2_rescue_keyfix_fix5_fix6_fix8_onevox_r13.als
- GT_Clean_F_keys_rS_stretchfix_fix2_rescue_keyfix_fix5_fix6_fix8_onevox_r2.als
- GT_Clean_F_keys_rS_stretchfix_fix2_rescue_keyfix_fix5_fix6_fix8_onevox_r3.als
- GT_Clean_F_keys_rS_stretchfix_fix2_rescue_keyfix_fix5_fix6_fix8_onevox_r4.als
- GT_Clean_F_keys_rS_stretchfix_fix2_rescue_keyfix_fix5_fix6_fix8_onevox_r5.als
- GT_Clean_F_keys_rS_stretchfix_fix2_rescue_keyfix_fix5_fix6_fix8_onevox_r6.als
- GT_Clean_F_keys_rS_stretchfix_fix2_rescue_keyfix_fix5_fix6_fix8_onevox_r7.als
- GT_Clean_F_keys_rS_stretchfix_fix2_rescue_keyfix_fix5_fix6_fix8_onevox_r8.als
- GT_Clean_F_keys_rS_stretchfix_fix2_rescue_keyfix_fix5_fix6_fix8_onevox_r9.als
- GT_Clean_F_keys_rS_stretchfix_fix2_rescue_keyfix_fix5_fix6_fix8_onevox_tempo.als
- GT_Clean_F_tempofix.als

</details>

<details><summary>clean_build/v1/families/G (41)</summary>

- GT_Clean_G.als
- GT_Clean_G_keys.als
- GT_Clean_G_keys_parked.als
- GT_Clean_G_keys_r2.als
- GT_Clean_G_keys_r2_parked.als
- GT_Clean_G_keys_r3.als
- GT_Clean_G_keys_r3_parked.als
- GT_Clean_G_keys_rF.als
- GT_Clean_G_keys_rF_parked.als
- GT_Clean_G_keys_rK.als
- GT_Clean_G_keys_rK_parked.als
- GT_Clean_G_keys_rN.als
- GT_Clean_G_keys_rN_parked.als
- GT_Clean_G_keys_rS.als
- GT_Clean_G_keys_rS_parked.als
- GT_Clean_G_keys_rT.als
- GT_Clean_G_keys_rT_parked.als
- GT_Clean_G_keys_rT_parked_keyfix.als
- GT_Clean_G_keys_rT_stretchfix.als
- GT_Clean_G_keys_rT_stretchfix_fix2.als
- GT_Clean_G_keys_rT_stretchfix_fix2_fix3.als
- GT_Clean_G_keys_rT_stretchfix_fix2_rescue.als
- GT_Clean_G_keys_rT_stretchfix_fix2_rescue_fix3.als
- GT_Clean_G_keys_rT_stretchfix_fix2_rescue_keyfix.als
- GT_Clean_G_keys_rT_stretchfix_fix2_rescue_keyfix_fix3.als
- GT_Clean_G_keys_rT_stretchfix_fix2_rescue_keyfix_fix4.als
- GT_Clean_G_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6.als
- GT_Clean_G_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix7.als
- GT_Clean_G_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix7_fix8.als
- GT_Clean_G_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix7_fix8_onevox.als
- GT_Clean_G_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix7_fix8_onevox_r10.als
- GT_Clean_G_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix7_fix8_onevox_r2.als
- GT_Clean_G_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix7_fix8_onevox_r3.als
- GT_Clean_G_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix7_fix8_onevox_r4.als
- GT_Clean_G_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix7_fix8_onevox_r5.als
- GT_Clean_G_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix7_fix8_onevox_r6.als
- GT_Clean_G_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix7_fix8_onevox_r7.als
- GT_Clean_G_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix7_fix8_onevox_r8.als
- GT_Clean_G_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix7_fix8_onevox_r9.als
- GT_Clean_G_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix7_fix8_onevox_tempo.als
- GT_Clean_G_tempofix.als

</details>

<details><summary>clean_build/v1/families/Gb (33)</summary>

- GT_Clean_Gb.als
- GT_Clean_Gb_keys.als
- GT_Clean_Gb_keys_parked.als
- GT_Clean_Gb_keys_r2.als
- GT_Clean_Gb_keys_r2_parked.als
- GT_Clean_Gb_keys_r3.als
- GT_Clean_Gb_keys_r3_parked.als
- GT_Clean_Gb_keys_rN.als
- GT_Clean_Gb_keys_rN_parked.als
- GT_Clean_Gb_keys_rS.als
- GT_Clean_Gb_keys_rS_parked.als
- GT_Clean_Gb_keys_rT.als
- GT_Clean_Gb_keys_rT_parked.als
- GT_Clean_Gb_keys_rT_parked_keyfix.als
- GT_Clean_Gb_keys_rT_stretchfix.als
- GT_Clean_Gb_keys_rT_stretchfix_fix2.als
- GT_Clean_Gb_keys_rT_stretchfix_fix2_fix3.als
- GT_Clean_Gb_keys_rT_stretchfix_fix2_rescue.als
- GT_Clean_Gb_keys_rT_stretchfix_fix2_rescue_fix3.als
- GT_Clean_Gb_keys_rT_stretchfix_fix2_rescue_keyfix.als
- GT_Clean_Gb_keys_rT_stretchfix_fix2_rescue_keyfix_fix3.als
- GT_Clean_Gb_keys_rT_stretchfix_fix2_rescue_keyfix_fix4.als
- GT_Clean_Gb_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6.als
- GT_Clean_Gb_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix7.als
- GT_Clean_Gb_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix7_onevox.als
- GT_Clean_Gb_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix7_onevox_r2.als
- GT_Clean_Gb_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix7_onevox_r3.als
- GT_Clean_Gb_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix7_onevox_r4.als
- GT_Clean_Gb_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix7_onevox_r5.als
- GT_Clean_Gb_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix7_onevox_r6.als
- GT_Clean_Gb_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix7_onevox_r7.als
- GT_Clean_Gb_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix7_onevox_r8.als
- GT_Clean_Gb_tempofix.als

</details>

<details><summary>clean_build/v1/instruments (2)</summary>

- GT_Clean_C_pilot_instruments.als
- GT_Clean_C_pilot_instruments_tempofix.als

</details>

<details><summary>clean_build/v1/render_test (12)</summary>

- GT_RenderTest_A.als
- GT_RenderTest_Ab.als
- GT_RenderTest_B.als
- GT_RenderTest_Bb.als
- GT_RenderTest_C.als
- GT_RenderTest_D.als
- GT_RenderTest_Db.als
- GT_RenderTest_E.als
- GT_RenderTest_Eb.als
- GT_RenderTest_F.als
- GT_RenderTest_G.als
- GT_RenderTest_Gb.als

</details>

<details><summary>clean_build/v1/render_test_v2 (8)</summary>

- GT_RenderTest_v2.als
- GT_RenderTest_v2_part1.als
- GT_RenderTest_v2_part2.als
- GT_RenderTest_v2_part3.als
- GT_RenderTest_v2b.als
- GT_RenderTest_v2b_part1.als
- GT_RenderTest_v2b_part2.als
- GT_RenderTest_v2b_part3.als

</details>

<details><summary>clean_build/v1/revival_01 (1)</summary>

- GT_Revival_01.als

</details>

<details><summary>clean_build/v1/set_repair_2026-12-13/native_A (1)</summary>

- GT_Clean_A_keys_rU_stretchfix_fix2_rescue_keyfix_fix5_fix7_fix8_onevox.als

</details>

<details><summary>clean_build/v1/set_repair_2026-12-13/native_all (15)</summary>

- GT_Clean_A_keys_rU_stretchfix_fix2_rescue_keyfix_fix5_fix7_fix8_onevox.als
- GT_Clean_Ab_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox.als
- GT_Clean_B_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix7_onevox.als
- GT_Clean_Bb_keys_rT_stretchfix_fix2_rescue_keyfix_fix5_fix7_fix8_onevox.als
- GT_Clean_C_pilot_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox.als
- GT_Clean_D_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_apc40_onevox.als
- GT_Clean_D_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox.als
- GT_Clean_Db2_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix6_apc40_onevox.als
- GT_Clean_Db2_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox.als
- GT_Clean_E_keys_rS_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox.als
- GT_Clean_Eb_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox.als
- GT_Clean_F_keys_rS_stretchfix_fix2_rescue_keyfix_fix5_fix6_fix8_apc40_onevox.als
- GT_Clean_F_keys_rS_stretchfix_fix2_rescue_keyfix_fix5_fix6_fix8_onevox.als
- GT_Clean_G_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix7_fix8_onevox.als
- GT_Clean_Gb_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix7_onevox.als

</details>

<details><summary>clean_build/v1/set_repair_2026-12-13/native_keys2 (4)</summary>

- GT_Clean_A_keys_rU_stretchfix_fix2_rescue_keyfix_fix5_fix7_fix8_onevox_tempo_keys2.als
- GT_Clean_B_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix7_onevox_keys2.als
- GT_Clean_C_pilot_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_keys2.als
- GT_Clean_Eb_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_keys2.als

</details>

<details><summary>clean_build/v1/set_repair_2026-12-13/native_r2 (15)</summary>

- GT_Clean_A_keys_rU_stretchfix_fix2_rescue_keyfix_fix5_fix7_fix8_onevox_r2.als
- GT_Clean_Ab_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r2.als
- GT_Clean_B_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix7_onevox_r2.als
- GT_Clean_Bb_keys_rT_stretchfix_fix2_rescue_keyfix_fix5_fix7_fix8_onevox_r2.als
- GT_Clean_C_pilot_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r2.als
- GT_Clean_D_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_apc40_onevox_r2.als
- GT_Clean_D_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r2.als
- GT_Clean_Db2_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix6_apc40_onevox.als
- GT_Clean_Db2_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox.als
- GT_Clean_E_keys_rS_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r2.als
- GT_Clean_Eb_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r2.als
- GT_Clean_F_keys_rS_stretchfix_fix2_rescue_keyfix_fix5_fix6_fix8_apc40_onevox_r2.als
- GT_Clean_F_keys_rS_stretchfix_fix2_rescue_keyfix_fix5_fix6_fix8_onevox_r2.als
- GT_Clean_G_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix7_fix8_onevox_r2.als
- GT_Clean_Gb_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix7_onevox_r2.als

</details>

<details><summary>clean_build/v1/set_repair_2026-12-13/native_r3 (1)</summary>

- GT_Clean_C_pilot_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r3.als

</details>

<details><summary>clean_build/v1/set_repair_2026-12-13/native_rip (1)</summary>

- GT_Clean_C_pilot_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_keys2_ripcut.als

</details>

<details><summary>clean_build/v1/set_repair_2026-12-13/native_swap (4)</summary>

- GT_Clean_B_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix7_onevox_r3.als
- GT_Clean_D_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_apc40_onevox_r3.als
- GT_Clean_D_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r3.als
- GT_Clean_E_keys_rS_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r3.als

</details>

<details><summary>clean_build/v1/set_repair_2026-12-13/native_tempo (5)</summary>

- GT_Clean_A_keys_rU_stretchfix_fix2_rescue_keyfix_fix5_fix7_fix8_onevox_tempo.als
- GT_Clean_Bb_keys_rT_stretchfix_fix2_rescue_keyfix_fix5_fix7_fix8_onevox_tempo.als
- GT_Clean_F_keys_rS_stretchfix_fix2_rescue_keyfix_fix5_fix6_fix8_apc40_onevox_tempo.als
- GT_Clean_F_keys_rS_stretchfix_fix2_rescue_keyfix_fix5_fix6_fix8_onevox_tempo.als
- GT_Clean_G_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix7_fix8_onevox_tempo.als

</details>

<details><summary>clean_build/v1/top10_set (11)</summary>

- GT_Top10.als
- GT_Top10_n10.als
- GT_Top10_n11.als
- GT_Top10_n2.als
- GT_Top10_n3.als
- GT_Top10_n5.als
- GT_Top10_n7.als
- GT_Top10_n9.als
- GT_Top10_v2.als
- GT_Top10_v2b.als
- GT_Top10_v2c.als

</details>

<details><summary>clean_build/v1/work/drafts (4)</summary>

- draft1.als
- draft2.als
- draft3.als
- draft4.als

</details>

Download: [ABANDONED.csv](ABANDONED.csv) and [ABANDONED_ALS.csv](ABANDONED_ALS.csv).

## GT_Revival_01 provenance

GT_Revival_01.als: 65 vocal clips from 42 songs. Every clip was judged note by note against its bed's time-aligned chords and bass (frozen judge v2.3); none was placed from key labels alone. Flat 3rd / flat 7th was requested as the tie-break for every clip; it was done (at least one supported b3/b7 note in the clip's log) for 16 of 65 clips, and 'no' means the judge found none in that clip. No whole clip is transposed more than 1 half step, and no individual note was retuned (NOTE_EDITS.csv is empty). 25 of 65 clips fail the judge's stricter clash gate; they were placed on the clash rate limit of 4.7 per 100 notes and need a listen first. Rules R1221A, R1221B, R1221C. Nobody has listened.

| Song | Clip | Bed | Notes and chords | Chord file | b3/b7 requested | b3/b7 done | b3/b7 notes (share) | Whole-clip shift (st) | Notes retuned | Strict clash gate | Log |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Black Trees (Hooray For Earth) | hooray_for_earth_black_trees_04.wav | A row 19 | run against chord progression | revival_01/chords/A_row19.json | yes | yes | 2 (0.2153) | -0.84 | 0 | FAIL | revival_01/logs/01_hooray_for_earth_black_trees_04.json |
| Sentence (The Appleseed Cast) | the_appleseed_cast_sentence_12.wav | A row 19 | run against chord progression | revival_01/chords/A_row19.json | yes | yes | 2 (0.4773) | 0.03 | 0 | FAIL | revival_01/logs/02_the_appleseed_cast_sentence_12.json |
| Adriatic to Black Sea (The Appleseed Cast) | the_appleseed_cast_adriatic_to_black_sea_01.wav | A row 28 | run against chord progression | revival_01/chords/A_row28.json | yes | no | 0 (0.0906) | 0.12 | 0 | PASS | revival_01/logs/03_the_appleseed_cast_adriatic_to_black_sea_01.json |
| Silence (Portishead) | aca_portishead_silence_05.wav | A row 49 | run against chord progression | revival_01/chords/A_row49.json | yes | no | 0 (0.0127) | 0.28 | 0 | PASS | revival_01/logs/04_aca_portishead_silence_05.json |
| Broken Satellites (Shiner) | shiner_broken_satellites_00.wav | A row 49 | run against chord progression | revival_01/chords/A_row49.json | yes | no | 0 (0.213) | -0.93 | 0 | PASS | revival_01/logs/05_shiner_broken_satellites_00.json |
| Lazarus (Shiner) | shiner_lazarus_00.wav | A row 49 | run against chord progression | revival_01/chords/A_row49.json | yes | no | 0 (0.0954) | 0.01 | 0 | PASS | revival_01/logs/06_shiner_lazarus_00.json |
| Lazarus (Shiner) | shiner_lazarus_01.wav | A row 49 | run against chord progression | revival_01/chords/A_row49.json | yes | no | 0 (0.1094) | 0.04 | 0 | FAIL | revival_01/logs/07_shiner_lazarus_01.json |
| No Love (Hooray For Earth) | hooray_for_earth_no_love_03.wav | A row 53 | run against chord progression | revival_01/chords/A_row53.json | yes | yes | 1 (0.0371) | 0.83 | 0 | PASS | revival_01/logs/08_hooray_for_earth_no_love_03.json |
| Say Enough (Hooray For Earth) | hooray_for_earth_say_enough_04.wav | A row 53 | run against chord progression | revival_01/chords/A_row53.json | yes | no | 0 (0.0) | -0.07 | 0 | FAIL | revival_01/logs/09_hooray_for_earth_say_enough_04.json |
| We're In This Together (Nine Inch Nails) | nine_inch_nails_we_re_in_this_together_14.wav | A row 53 | run against chord progression | revival_01/chords/A_row53.json | yes | no | 0 (0.0378) | 0.8 | 0 | PASS | revival_01/logs/10_nine_inch_nails_we_re_in_this_together_14.json |
| We're In This Together (Nine Inch Nails) | nine_inch_nails_we_re_in_this_together_25.wav | A row 53 | run against chord progression | revival_01/chords/A_row53.json | yes | yes | 1 (0.0) | 0.76 | 0 | FAIL | revival_01/logs/11_nine_inch_nails_we_re_in_this_together_25.json |
| Adriatic to Black Sea (The Appleseed Cast) | the_appleseed_cast_adriatic_to_black_sea_02.wav | Ab row 16 | run against chord progression | revival_01/chords/Ab_row16.json | yes | no | 0 (0.0485) | -0.94 | 0 | FAIL | revival_01/logs/12_the_appleseed_cast_adriatic_to_black_sea_02.json |
| Silence (Portishead) | aca_portishead_silence_04.wav | Ab row 54 | run against chord progression | revival_01/chords/Ab_row54.json | yes | no | 0 (0.0055) | 0.18 | 0 | PASS | revival_01/logs/13_aca_portishead_silence_04.json |
| Same (Hooray For Earth) | hooray_for_earth_same_05.wav | Ab row 54 | run against chord progression | revival_01/chords/Ab_row54.json | yes | no | 0 (0.0136) | 1.0 | 0 | PASS | revival_01/logs/14_hooray_for_earth_same_05.json |
| Broken Satellites (Shiner) | shiner_broken_satellites_05.wav | B row 8 | run against chord progression | revival_01/chords/B_row8.json | yes | no | 0 (0.0889) | -0.98 | 0 | FAIL | revival_01/logs/15_shiner_broken_satellites_05.json |
| Not Too Much (Shiner) | shiner_not_too_much_09.wav | B row 8 | run against chord progression | revival_01/chords/B_row8.json | yes | yes | 1 (0.3866) | -0.71 | 0 | PASS | revival_01/logs/16_shiner_not_too_much_09.json |
| 128 (-Keys- bside) (Hooray For Earth) | hooray_for_earth_128_keys_bside_04.wav | B row 67 | run against chord progression | revival_01/chords/B_row67.json | yes | no | 0 (0.0625) | -0.04 | 0 | PASS | revival_01/logs/17_hooray_for_earth_128_keys_bside_04.json |
| 128 (-Keys- bside) (Hooray For Earth) | hooray_for_earth_128_keys_bside_08.wav | B row 67 | run against chord progression | revival_01/chords/B_row67.json | yes | no | 0 (0.1391) | -0.08 | 0 | PASS | revival_01/logs/18_hooray_for_earth_128_keys_bside_08.json |
| Caravan Girl (Goldfrapp) | goldfrapp_caravan_girl_02.wav | Bb row 99 | run against chord progression | revival_01/chords/Bb_row99.json | yes | no | 0 (0.0195) | -0.98 | 0 | FAIL | revival_01/logs/19_goldfrapp_caravan_girl_02.json |
| Eat Yourself (Goldfrapp) | goldfrapp_eat_yourself_03.wav | Bb row 99 | run against chord progression | revival_01/chords/Bb_row99.json | yes | no | 0 (0.0) | -0.08 | 0 | PASS | revival_01/logs/20_goldfrapp_eat_yourself_03.json |
| Eat Yourself (Goldfrapp) | goldfrapp_eat_yourself_04.wav | Bb row 99 | run against chord progression | revival_01/chords/Bb_row99.json | yes | no | 0 (0.0139) | -0.04 | 0 | PASS | revival_01/logs/21_goldfrapp_eat_yourself_04.json |
| 10 Storms (The Appleseed Cast) | the_appleseed_cast_10_storms_16.wav | Bb row 99 | run against chord progression | revival_01/chords/Bb_row99.json | yes | no | 0 (0.1911) | -0.76 | 0 | PASS | revival_01/logs/22_the_appleseed_cast_10_storms_16.json |
| Clearing Life (The Appleseed Cast) | the_appleseed_cast_clearing_life_00.wav | C row 1 | run against chord progression | revival_01/chords/C_row1.json | yes | no | 0 (0.0) | 0.01 | 0 | FAIL | revival_01/logs/23_the_appleseed_cast_clearing_life_00.json |
| Dull Knives (The Life and Times) | the_life_and_times_dull_knives_14.wav | C row 1 | run against chord progression | revival_01/chords/C_row1.json | yes | no | 0 (0.0) | -0.98 | 0 | PASS | revival_01/logs/24_the_life_and_times_dull_knives_14.json |
| Let It Eat (The Life and Times) | the_life_and_times_let_it_eat_00.wav | C row 1 | run against chord progression | revival_01/chords/C_row1.json | yes | no | 0 (0.0273) | 0.02 | 0 | PASS | revival_01/logs/25_the_life_and_times_let_it_eat_00.json |
| North Star Ordination (The Appleseed Cast) | the_appleseed_cast_north_star_ordination_08.wav | C row 19 | run against chord progression | revival_01/chords/C_row19.json | yes | no | 0 (0.0) | 0.98 | 0 | FAIL | revival_01/logs/26_the_appleseed_cast_north_star_ordination_08.json |
| Dull Knives (The Life and Times) | the_life_and_times_dull_knives_05.wav | C row 19 | run against chord progression | revival_01/chords/C_row19.json | yes | no | 0 (0.0535) | 0.11 | 0 | FAIL | revival_01/logs/27_the_life_and_times_dull_knives_05.json |
| Crimes (A Perfect Circle) | a_perfect_circle_crimes_04.wav | D row 1 | run against chord progression | revival_01/chords/D_row1.json | yes | no | 0 (0.1043) | 0.12 | 0 | FAIL | revival_01/logs/28_a_perfect_circle_crimes_04.json |
| Let It Eat (The Life and Times) | the_life_and_times_let_it_eat_01.wav | D row 11 | run against chord progression | revival_01/chords/D_row11.json | yes | yes | 3 (0.076) | 0.02 | 0 | PASS | revival_01/logs/29_the_life_and_times_let_it_eat_01.json |
| Same (Hooray For Earth) | hooray_for_earth_same_04.wav | Db row 8 | run against chord progression | revival_01/chords/Db_row8.json | yes | no | 0 (0.0) | -1.0 | 0 | FAIL | revival_01/logs/30_hooray_for_earth_same_04.json |
| Hunter (Portishead) | aca_portishead_hunter_03.wav | E row 1 | run against chord progression | revival_01/chords/E_row1.json | yes | no | 0 (0.0) | 0.09 | 0 | PASS | revival_01/logs/31_aca_portishead_hunter_03.json |
| Second Best (Laufey) | aca_laufey_second_best_02.wav | E row 19 | run against chord progression | revival_01/chords/E_row19.json | yes | no | 0 (0.0) | -0.98 | 0 | PASS | revival_01/logs/32_aca_laufey_second_best_02.json |
| Andromeda (Weyes Blood) | weyes_blood_andromeda_03.wav | E row 19 | run against chord progression | revival_01/chords/E_row19.json | yes | no | 0 (0.0) | -0.07 | 0 | PASS | revival_01/logs/33_weyes_blood_andromeda_03.json |
| Andromeda (single) (Weyes Blood) | weyes_blood_andromeda_single_02.wav | E row 19 | run against chord progression | revival_01/chords/E_row19.json | yes | no | 0 (0.0) | -0.03 | 0 | FAIL | revival_01/logs/34_weyes_blood_andromeda_single_02.json |
| Andromeda (single) (Weyes Blood) | weyes_blood_andromeda_single_04.wav | E row 19 | run against chord progression | revival_01/chords/E_row19.json | yes | no | 0 (0.0029) | -0.04 | 0 | PASS | revival_01/logs/35_weyes_blood_andromeda_single_04.json |
| The Day The World Went Away (Nine Inch Nails) | nine_inch_nails_the_day_the_world_went_away_01.wav | E row 22 | run against chord progression | revival_01/chords/E_row22.json | yes | yes | 9 (0.0644) | 0.09 | 0 | FAIL | revival_01/logs/36_nine_inch_nails_the_day_the_world_went_away_01.json |
| Not Too Much (Shiner) | shiner_not_too_much_02.wav | E row 22 | run against chord progression | revival_01/chords/E_row22.json | yes | no | 0 (0.0) | 0.1 | 0 | PASS | revival_01/logs/37_shiner_not_too_much_02.json |
| Strings (The Appleseed Cast) | the_appleseed_cast_strings_14.wav | E row 22 | run against chord progression | revival_01/chords/E_row22.json | yes | yes | 2 (0.1062) | -0.98 | 0 | PASS | revival_01/logs/38_the_appleseed_cast_strings_14.json |
| Strings (The Appleseed Cast) | the_appleseed_cast_strings_18.wav | E row 22 | run against chord progression | revival_01/chords/E_row22.json | yes | no | 0 (0.1846) | -0.94 | 0 | PASS | revival_01/logs/39_the_appleseed_cast_strings_18.json |
| Second Best (Laufey) | aca_laufey_second_best_00.wav | E row 27 | run against chord progression | revival_01/chords/E_row27.json | yes | no | 0 (0.0) | -0.88 | 0 | PASS | revival_01/logs/40_aca_laufey_second_best_00.json |
| Coat of Arms (The Life and Times) | the_life_and_times_coat_of_arms_00.wav | Eb row 18 | run against chord progression | revival_01/chords/Eb_row18.json | yes | no | 0 (0.2497) | 0.93 | 0 | PASS | revival_01/logs/41_the_life_and_times_coat_of_arms_00.json |
| Hey (Hooray For Earth) | hooray_for_earth_hey_01.wav | Eb row 34 | run against chord progression | revival_01/chords/Eb_row34.json | yes | no | 0 (0.0944) | 0.97 | 0 | PASS | revival_01/logs/42_hooray_for_earth_hey_01.json |
| Lover Girl (Laufey) | aca_laufey_lover_girl_01.wav | F row 1 | run against chord progression | revival_01/chords/F_row1.json | yes | yes | 2 (0.0256) | -0.94 | 0 | FAIL | revival_01/logs/43_aca_laufey_lover_girl_01.json |
| Keys (Hooray For Earth) | hooray_for_earth_keys_03.wav | F row 1 | run against chord progression | revival_01/chords/F_row1.json | yes | yes | 1 (0.134) | 1.0 | 0 | PASS | revival_01/logs/44_hooray_for_earth_keys_03.json |
| Keys (Hooray For Earth) | hooray_for_earth_keys_08.wav | F row 1 | run against chord progression | revival_01/chords/F_row1.json | yes | yes | 4 (0.0733) | 0.99 | 0 | PASS | revival_01/logs/45_hooray_for_earth_keys_08.json |
| What'd You Let Go (Racy, Lost) (Hooray For Earth) | hooray_for_earth_what_d_you_let_go_racy_lost_06.wav | F row 1 | run against chord progression | revival_01/chords/F_row1.json | yes | no | 0 (0.0) | -0.99 | 0 | FAIL | revival_01/logs/46_hooray_for_earth_what_d_you_let_go_racy_lost_06.json |
| What'd You Let Go (Racy, Lost) (Hooray For Earth) | hooray_for_earth_what_d_you_let_go_racy_lost_05.wav | F row 5 | run against chord progression | revival_01/chords/F_row5.json | yes | yes | 1 (0.0733) | 0.0 | 0 | PASS | revival_01/logs/47_hooray_for_earth_what_d_you_let_go_racy_lost_05.json |
| Lover Girl (Laufey) | aca_laufey_lover_girl_00.wav | F row 11 | run against chord progression | revival_01/chords/F_row11.json | yes | yes | 6 (0.0637) | -0.91 | 0 | FAIL | revival_01/logs/48_aca_laufey_lover_girl_00.json |
| Endless Summer (Shiner) | shiner_endless_summer_03.wav | F row 11 | run against chord progression | revival_01/chords/F_row11.json | yes | yes | 2 (0.1434) | 0.14 | 0 | FAIL | revival_01/logs/49_shiner_endless_summer_03.json |
| Hairy Trees (Goldfrapp) | goldfrapp_hairy_trees_20.wav | F row 62 | run against chord progression | revival_01/chords/F_row62.json | yes | no | 0 (0.1473) | 1.0 | 0 | PASS | revival_01/logs/50_goldfrapp_hairy_trees_20.json |
| No Love (Hooray For Earth) | hooray_for_earth_no_love_00.wav | F row 62 | run against chord progression | revival_01/chords/F_row62.json | yes | no | 0 (0.0) | -0.02 | 0 | PASS | revival_01/logs/51_hooray_for_earth_no_love_00.json |
| Pass (Hooray For Earth) | hooray_for_earth_pass_05.wav | F row 62 | run against chord progression | revival_01/chords/F_row62.json | yes | no | 0 (0.0965) | 0.02 | 0 | PASS | revival_01/logs/52_hooray_for_earth_pass_05.json |
| Decline (The Appleseed Cast) | the_appleseed_cast_decline_01.wav | F row 62 | run against chord progression | revival_01/chords/F_row62.json | yes | no | 0 (0.0) | -0.24 | 0 | PASS | revival_01/logs/53_the_appleseed_cast_decline_01.json |
| Little Bird (Goldfrapp) | goldfrapp_little_bird_00.wav | Gb row 6 | run against chord progression | revival_01/chords/Gb_row6.json | yes | no | 0 (0.0509) | -0.97 | 0 | FAIL | revival_01/logs/54_goldfrapp_little_bird_00.json |
| Little Bird (Goldfrapp) | goldfrapp_little_bird_02.wav | Gb row 6 | run against chord progression | revival_01/chords/Gb_row6.json | yes | no | 0 (0.0697) | -0.94 | 0 | FAIL | revival_01/logs/55_goldfrapp_little_bird_02.json |
| Sentence (The Appleseed Cast) | the_appleseed_cast_sentence_09.wav | Gb row 6 | run against chord progression | revival_01/chords/Gb_row6.json | yes | no | 0 (0.2977) | -0.04 | 0 | PASS | revival_01/logs/56_the_appleseed_cast_sentence_09.json |
| Confetti (The Life and Times) | the_life_and_times_confetti_04.wav | Bb row 53 | run against chord progression | revival_01/chords/Bb_row53.json | yes | yes | 1 (0.0882) | 0.02 | 0 | FAIL | revival_01/logs/57_the_life_and_times_confetti_04.json |
| Diiv-Dopamine (DIIV) | diiv_diiv_dopamine_04.wav | C row 10 | run against chord progression | revival_01/chords/C_row10.json | yes | yes | 3 (0.0101) | -0.05 | 0 | PASS | revival_01/logs/58_diiv_diiv_dopamine_04.json |
| Wait (DIIV) | diiv_wait_00.wav | C row 10 | run against chord progression | revival_01/chords/C_row10.json | yes | no | 0 (0.0) | -0.48 | 0 | PASS | revival_01/logs/59_diiv_wait_00.json |
| Diiv-Dopamine (DIIV) | diiv_diiv_dopamine_02.wav | C row 13 | run against chord progression | revival_01/chords/C_row13.json | yes | no | 0 (0.137) | -0.02 | 0 | FAIL | revival_01/logs/60_diiv_diiv_dopamine_02.json |
| Diiv-Incarnate Devil (DIIV) | diiv_diiv_incarnate_devil_04.wav | C row 19 | run against chord progression | revival_01/chords/C_row19.json | yes | no | 0 (0.0343) | 0.21 | 0 | PASS | revival_01/logs/61_diiv_diiv_incarnate_devil_04.json |
| Confetti (The Life and Times) | the_life_and_times_confetti_08.wav | Eb row 34 | run against chord progression | revival_01/chords/Eb_row34.json | yes | no | 0 (0.1301) | 0.08 | 0 | PASS | revival_01/logs/62_the_life_and_times_confetti_08.json |
| Catching Crumbs (The Life and Times) | the_life_and_times_catching_crumbs_01.wav | G row 1 | run against chord progression | revival_01/chords/G_row1.json | yes | no | 0 (0.0) | 0.0 | 0 | PASS | revival_01/logs/63_the_life_and_times_catching_crumbs_01.json |
| Fall of the Angry Clowns (The Life and Times) | the_life_and_times_fall_of_the_angry_clowns_03.wav | Gb row 6 | run against chord progression | revival_01/chords/Gb_row6.json | yes | no | 0 (0.1802) | -1.0 | 0 | FAIL | revival_01/logs/64_the_life_and_times_fall_of_the_angry_clowns_03.json |
| Fall of the Angry Clowns (The Life and Times) | the_life_and_times_fall_of_the_angry_clowns_04.wav | Gb row 18 | run against chord progression | revival_01/chords/Gb_row18.json | yes | no | 0 (0.0586) | -1.0 | 0 | FAIL | revival_01/logs/65_the_life_and_times_fall_of_the_angry_clowns_04.json |

Download: [PROVENANCE.csv](PROVENANCE.csv), [NOTE_EDITS.csv](NOTE_EDITS.csv).
## C set, 80.0 BPM

File: GT_Clean_C_pilot_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r12.als

### Row 1 bed: Today (Smashing Pumpkins)

- Row 1: Hummer (Smashing Pumpkins), hook, D Mixolydian?, 10 s
- Row 2: Hummer (Smashing Pumpkins), hook, A Mixolydian?, 10 s
- Row 3: Bodysnatchers (Radiohead), phrase, Db Dorian?, 8 s
- Row 4: All I Need (Radiohead), verse, Gb Aeolian?, 46 s
- Row 5: Burn The Witch (Radiohead), verse, G major?, 38 s
- Row 6: Bodysnatchers (Radiohead), verse, E major?, 47 s
- Also fits, cleanest first: row 49 New Romance verse; row 23 Ful Stop verse; row 13 Some People phrase; row 12 Hummer chorus; row 15 Hummer phrase; row 30 Hummer verse; row 47 Running Redlights verse; row 22 Posthumous Forgiveness verse; row 24 The Numbers verse; row 26 On Track verse; row 31 Posthumous Forgiveness verse; row 17 Forever Longing The Golden Sunsets chorus; row 16 Jigsaw Falling Into Place verse

### Row 7 bed: Instant Destiny (Tame Impala)

- Row 7: Clowns (Goldfrapp), verse, F Ionian?, 19 s
- Row 8: A Chorus of Crickets (The Life and Times), chorus, F Mixolydian / A Phrygian?, 16 s
- Row 9: Old Souls (The Life and Times), phrase, F Lydian?, 8 s
- Also fits, cleanest first: row 29 Videotape verse; row 18 Reaction phrase; row 19 Bodysnatchers phrase; row 1 Hummer hook; row 40 Hummer hook; row 20 A Chorus of Crickets phrase; row 21 Coda phrase; row 39 Posthumous Forgiveness verse; row 47 Running Redlights verse; row 30 Hummer verse; row 27 New Romance verse; row 31 Posthumous Forgiveness verse; row 22 Posthumous Forgiveness verse; row 5 Burn The Witch verse; row 24 The Numbers verse; row 6 Bodysnatchers verse; row 26 On Track verse; row 25 Faust Arp verse; row 23 Ful Stop verse; row 16 Jigsaw Falling Into Place verse

### Row 10 bed: Let It Eat (The Life and Times)

- Row 10: Shift Your Gaze (The Life and Times), verse, C Mixolydian?, 10 s
- Row 11: Charlotte St. (The Life and Times), verse, E Aeolian?, 23 s
- Row 12: Hummer (Smashing Pumpkins), chorus, D Mixolydian?, 10 s
- Also fits, cleanest first: row 26 On Track verse; row 54 Charlotte St. verse; row 18 Reaction phrase; row 8 A Chorus of Crickets chorus; row 13 Some People phrase; row 38 A Chorus of Crickets hook; row 19 Bodysnatchers phrase; row 1 Hummer hook; row 15 Hummer phrase; row 40 Hummer hook; row 21 Coda phrase; row 31 Posthumous Forgiveness verse; row 46 On Track chorus; row 32 On Track chorus; row 47 Running Redlights verse; row 39 Posthumous Forgiveness verse; row 44 New Romance verse; row 59 Posthumous Forgiveness verse; row 25 Faust Arp verse; row 37 Instant Destiny chorus; row 16 Jigsaw Falling Into Place verse; row 52 Tragic Boogie verse; row 27 New Romance verse; row 22 Posthumous Forgiveness verse; row 5 Burn The Witch verse; row 24 The Numbers verse; row 42 Instant Destiny verse; row 17 Forever Longing The Golden Sunsets chorus; row 28 Burn The Witch chorus

### Row 13 bed: Old Souls (The Life and Times)

- Row 13: Some People (Goldfrapp), phrase, B Ionian?, 9 s
- Row 14: Old Souls (The Life and Times), verse, F Lydian?, 20 s
- Row 15: Hummer (Smashing Pumpkins), phrase, E Mixolydian?, 8 s
- Row 16: Jigsaw Falling Into Place (Radiohead), verse, C major?, 51 s
- Row 17: Forever Longing The Golden Sunsets (The Appleseed Cast), chorus, C major?, 16 s
- Row 18: Reaction (The Appleseed Cast), phrase, G major?, 12 s
- Also fits, cleanest first: row 24 The Numbers verse; row 3 Bodysnatchers phrase; row 8 A Chorus of Crickets chorus; row 38 A Chorus of Crickets hook; row 1 Hummer hook; row 2 Hummer hook; row 12 Hummer chorus; row 20 A Chorus of Crickets phrase; row 5 Burn The Witch verse; row 31 Posthumous Forgiveness verse; row 25 Faust Arp verse; row 26 On Track verse; row 23 Ful Stop verse; row 46 On Track chorus; row 28 Burn The Witch chorus; row 32 On Track chorus

### Row 19 bed: Coat of Arms (The Life and Times)

- Row 19: Bodysnatchers (Radiohead), phrase, D Dorian?, 8 s
- Row 20: A Chorus of Crickets (The Life and Times), phrase, E Dorian?, 10 s
- Row 21: Coda (The Life and Times), phrase, G Dorian?, 9 s
- Row 22: Posthumous Forgiveness (Tame Impala), verse, C Lydian?, 51 s
- Row 23: Ful Stop (Radiohead), verse, A major?, 15 s
- Row 24: The Numbers (Radiohead), verse, F major?, 23 s
- Row 25: Faust Arp (Radiohead), verse, G major?, 28 s
- Row 26: On Track (Tame Impala), verse, C major?, 61 s
- Row 27: New Romance (Beach House), verse, C Mixolydian?, 44 s
- Row 28: Burn The Witch (Radiohead), chorus, A major?, 10 s
- Row 29: Videotape (Radiohead), verse, F major?, 15 s
- Row 30: Hummer (Smashing Pumpkins), verse, D major?, 28 s
- Also fits, cleanest first: row 8 A Chorus of Crickets chorus; row 38 A Chorus of Crickets hook; row 40 Hummer hook; row 16 Jigsaw Falling Into Place verse; row 39 Posthumous Forgiveness verse; row 31 Posthumous Forgiveness verse; row 44 New Romance verse; row 47 Running Redlights verse; row 7 Clowns verse; row 59 Posthumous Forgiveness verse; row 5 Burn The Witch verse; row 46 On Track chorus; row 32 On Track chorus

### Vocals for any bed

- Row 31: Posthumous Forgiveness (Tame Impala), verse, E Phrygian?, 64 s
- Row 32: On Track (Tame Impala), chorus, A Aeolian?, 82 s
- Row 33: Weird Fishes / Arpeggi (Radiohead), verse, F Ionian / E Phrygian?, 14 s
- Row 34: Shift Your Gaze (The Life and Times), chorus, E Phrygian?, 29 s
- Row 35: Old Souls (The Life and Times), phrase, A Phrygian / A Aeolian?, 8 s
- Row 36: Weird Fishes / Arpeggi (Radiohead), verse, C Ionian?, 21 s
- Row 37: Instant Destiny (Tame Impala), chorus, E Phrygian?, 70 s
- Row 38: A Chorus of Crickets (The Life and Times), hook, C Mixolydian / E Phrygian?, 16 s
- Row 39: Posthumous Forgiveness (Tame Impala), verse, D Aeolian / A Aeolian?, 74 s
- Row 40: Hummer (Smashing Pumpkins), hook, G Mixolydian?, 10 s
- Row 41: Old Souls (The Life and Times), phrase, E Phrygian?, 8 s
- Row 42: Instant Destiny (Tame Impala), verse, F Lydian?, 33 s
- Row 43: Weird Fishes / Arpeggi (Radiohead), phrase, Db Ionian?, 8 s
- Row 44: New Romance (Beach House), verse, A Aeolian / G major?, 24 s
- Row 45: The Numbers (Radiohead), hook, C Mixolydian?, 17 s
- Row 46: On Track (Tame Impala), chorus, A Aeolian?, 82 s
- Row 47: Running Redlights (The Life and Times), verse, A Aeolian?, 50 s
- Row 48: The Rip (Portishead), chorus, A Ionian / D Ionian?, 36 s
- Row 49: New Romance (Beach House), verse, A Mixolydian?, 20 s
- Row 50: The Rip (Portishead), chorus, A Ionian / D Ionian?, 36 s. New start
- Row 52: Tragic Boogie (The Life and Times), verse, F Dorian?, 40 s
- Row 54: Charlotte St. (The Life and Times), verse, C Ionian?, 28 s
- Row 58: Weird Fishes / Arpeggi (Radiohead), verse, G Mixolydian?, 21 s
- Row 59: Posthumous Forgiveness (Tame Impala), verse, G Dorian / D Phrygian?, 74 s
- Row 60: Weird Fishes / Arpeggi (Radiohead), verse, Gb Ionian / F Phrygian?, 14 s

### Experimental

- Row 62: Gravity (A Perfect Circle), hook, G Aeolian / A Phrygian?, 10 s
- Row 63: Gravity (A Perfect Circle), hook, A Aeolian / A Phrygian?, 14 s
- Row 64: Gravity (A Perfect Circle), chorus, A Aeolian?, 31 s
- Row 65: Let It Happen (Tame Impala), verse, A Aeolian?, 18 s
- Row 66: Tomorrow's Dust (Tame Impala), verse, G Mixolydian?, 54 s
- Row 68: Lost In Yesterday (Tame Impala), verse, G Dorian / E Phrygian?, 29 s
- Row 69: ESP (Beach House), verse, D Dorian?, 26 s
- Row 70: ESP (Beach House), verse, E Phrygian?, 42 s
- Row 71: Weird Fishes / Arpeggi (Radiohead), verse, Gb Ionian / F Phrygian?, 14 s
- Row 72: Weird Fishes / Arpeggi (Radiohead), verse, Gb Ionian?, 14 s

## G set, 84.1 BPM

File: GT_Clean_G_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix7_fix8_onevox_r11.als

### Row 1 bed: All I Need (Radiohead)

- Row 1: Some People (Goldfrapp), phrase, B Ionian?, 8 s
- Row 2: Hummer (Smashing Pumpkins), chorus, D Mixolydian?, 10 s
- Row 3: Bodysnatchers (Radiohead), phrase, E Dorian?, 7 s
- Row 4: Posthumous Forgiveness (Tame Impala), verse, A Dorian / E Phrygian?, 70 s
- Also fits, cleanest first: row 40 Blue verse; row 8 Blue chorus; row 46 Over and Over verse; row 38 New Romance verse; row 43 Coda verse; row 6 Over and Over verse; row 42 A Chorus of Crickets chorus; row 5 Over and Over verse; row 15 Over and Over verse; row 33 A Chorus of Crickets hook; row 37 Cherub Rock chorus; row 39 A Chorus of Crickets hook; row 41 A Chorus of Crickets hook; row 44 A Chorus of Crickets chorus; row 18 Tragic Boogie verse; row 19 Coda verse; row 16 Over and Over hook; row 17 Some People phrase; row 20 Coda verse; row 45 Running Redlights verse; row 13 DEATH verse; row 21 Hummer verse; row 31 Runaway verse; row 9 On Track chorus; row 14 Daydreaming verse; row 11 New Romance verse; row 28 On Track chorus; row 34 Instant Destiny chorus

### Row 5 bed: Over and Over (Beach House)

- Row 5: Over and Over (Beach House), verse, C Lydian?, 11 s
- Row 6: Over and Over (Beach House), verse, C Lydian?, 11 s
- Row 7: Shift Your Gaze (The Life and Times), verse, C Mixolydian?, 10 s
- Row 8: Blue (A Perfect Circle), chorus, G major?, 26 s
- Row 9: On Track (Tame Impala), chorus, D major?, 60 s
- Row 10: All I Need (Radiohead), verse, D Aeolian?, 44 s
- Row 11: New Romance (Beach House), verse, A Mixolydian?, 42 s
- Row 12: Bodysnatchers (Radiohead), phrase, C major?, 9 s
- Row 13: DEATH (Melanie Martinez), verse, C major?, 114 s
- Row 14: Daydreaming (Radiohead), verse, D major?, 20 s
- Also fits, cleanest first: row 40 Blue verse; row 43 Coda verse; row 33 A Chorus of Crickets hook; row 1 Some People phrase; row 3 Bodysnatchers phrase; row 18 Tragic Boogie verse; row 2 Hummer chorus; row 21 Hummer verse; row 4 Posthumous Forgiveness verse; row 38 New Romance verse; row 36 Coda verse; row 45 Running Redlights verse

### Row 15 bed: Hummer (Smashing Pumpkins)

- Row 15: Over and Over (Beach House), verse, C Lydian?, 11 s
- Row 16: Over and Over (Beach House), hook, C Lydian?, 7 s
- Row 17: Some People (Goldfrapp), phrase, D Ionian?, 8 s
- Also fits, cleanest first: row 8 Blue chorus; row 6 Over and Over verse; row 5 Over and Over verse; row 1 Some People phrase; row 28 On Track chorus; row 38 New Romance verse; row 40 Blue verse; row 32 Shift Your Gaze chorus; row 14 Daydreaming verse; row 4 Posthumous Forgiveness verse; row 24 Cherub Rock verse; row 46 Over and Over verse; row 10 All I Need verse; row 9 On Track chorus; row 13 DEATH verse; row 43 Coda verse

### Row 18 bed: Charlotte St. (The Life and Times)

- Row 18: Tragic Boogie (The Life and Times), verse, D Ionian?, 12 s
- Row 19: Coda (The Life and Times), verse, G Ionian?, 11 s
- Row 20: Coda (The Life and Times), verse, G Ionian?, 10 s
- Row 21: Hummer (Smashing Pumpkins), verse, B major?, 34 s
- Row 22: All I Need (Radiohead), chorus, Gb major?, 23 s
- Row 23: Today (Smashing Pumpkins), verse, B Aeolian?, 27 s
- Row 24: Cherub Rock (Smashing Pumpkins), verse, A major?, 30 s
- Row 25: Jigsaw Falling Into Place (Radiohead), verse, D major?, 44 s
- Row 26: Blind Man's Arrow (The Appleseed Cast), verse, C major?, 23 s
- Row 40: Blue (A Perfect Circle), verse, G major?, 56 s
- Also fits, cleanest first: row 8 Blue chorus; row 6 Over and Over verse; row 42 A Chorus of Crickets chorus; row 33 A Chorus of Crickets hook; row 1 Some People phrase; row 39 A Chorus of Crickets hook; row 41 A Chorus of Crickets hook; row 44 A Chorus of Crickets chorus; row 2 Hummer chorus; row 28 On Track chorus; row 46 Over and Over verse; row 38 New Romance verse; row 32 Shift Your Gaze chorus; row 4 Posthumous Forgiveness verse; row 47 Runaway verse; row 13 DEATH verse; row 45 Running Redlights verse

### Row 49 bed: Let It Eat (The Life and Times), 77.1 BPM


### Vocals for any bed

- Row 27: Instant Destiny (Tame Impala), verse, D Mixolydian?, 32 s
- Row 28: On Track (Tame Impala), chorus, E Aeolian?, 78 s
- Row 31: Runaway (Beach House), verse, G Ionian?, 22 s
- Row 32: Shift Your Gaze (The Life and Times), chorus, B Phrygian?, 28 s
- Row 33: A Chorus of Crickets (The Life and Times), hook, G Mixolydian / B Phrygian?, 16 s
- Row 34: Instant Destiny (Tame Impala), chorus, B Phrygian?, 66 s
- Row 35: New Romance (Beach House), verse, G Ionian?, 19 s
- Row 36: Coda (The Life and Times), verse, B Phrygian?, 29 s
- Row 37: Cherub Rock (Smashing Pumpkins), chorus, B Phrygian?, 18 s
- Row 38: New Romance (Beach House), verse, E Aeolian / D major?, 23 s
- Row 39: A Chorus of Crickets (The Life and Times), hook, F Mixolydian / A Phrygian?, 16 s
- Row 41: A Chorus of Crickets (The Life and Times), hook, F Mixolydian / A Phrygian?, 16 s
- Row 42: A Chorus of Crickets (The Life and Times), chorus, F Mixolydian / A Phrygian?, 16 s
- Row 43: Coda (The Life and Times), verse, G Ionian?, 18 s
- Row 44: A Chorus of Crickets (The Life and Times), chorus, F Mixolydian / A Phrygian?, 16 s
- Row 45: Running Redlights (The Life and Times), verse, E Aeolian?, 47 s
- Row 46: Over and Over (Beach House), verse, B Phrygian?, 35 s
- Row 47: Runaway (Beach House), verse, D Ionian?, 16 s

### Experimental

- Row 51: Gravity (A Perfect Circle), hook, E Phrygian / E Aeolian?, 14 s
- Row 52: Posthumous Forgiveness (Tame Impala), verse, B Phrygian?, 61 s
- Row 52: Gravity (A Perfect Circle), hook, G Aeolian / A Aeolian?, 10 s
- Row 52: Masquerade (Beach House), phrase, B Phrygian?, 9 s
- Row 53: Weird Fishes / Arpeggi (Radiohead), verse, D Mixolydian?, 20 s
- Row 53: Through Me (Beach House), chorus, Gb Phrygian / G Ionian?, 44 s
- Row 53: Masquerade (Beach House), hook, C Ionian / B Phrygian?, 14 s
- Row 53: The Lucid Dream (The Life and Times), phrase, D Aeolian / E Aeolian?, 6 s
- Row 54: House of Cards (Radiohead), hook, E Dorian / E Aeolian?, 14 s
- Row 54: The Lucid Dream (The Life and Times), phrase, G Ionian?, 6 s
- Row 55: House of Cards (Radiohead), chorus, E Dorian / E Aeolian?, 30 s
- Row 56: Let It Happen (Tame Impala), verse, E Aeolian?, 17 s
- Row 57: The Rip (Portishead), chorus, G Ionian / C Ionian?, 34 s
- Row 58: The Noose (A Perfect Circle), verse, C Ionian?, 36 s
- Row 59: A Chorus of Crickets (The Life and Times), hook, F Mixolydian / A Phrygian?, 16 s

## D set, 82.0 BPM

File: GT_Clean_D_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r10.als

### Row 1 bed: Weird Fishes / Arpeggi (Radiohead)

- Row 1: Over and Over (Beach House), verse, D Lydian?, 11 s
- Row 2: Some People (Goldfrapp), phrase, Db Ionian?, 8 s
- Row 3: Weird Fishes / Arpeggi (Radiohead), phrase, D Ionian?, 8 s
- Row 4: Blue (A Perfect Circle), chorus, G major?, 26 s
- Row 5: All I Need (Radiohead), phrase, Gb major?, 10 s
- Row 6: All I Need (Radiohead), phrase, Eb Aeolian?, 10 s
- Row 7: Cherub Rock (Smashing Pumpkins), verse, A major?, 20 s
- Row 8: Jigsaw Falling Into Place (Radiohead), verse, C major?, 50 s
- Row 9: Hummer (Smashing Pumpkins), verse, C major?, 27 s
- Row 10: Blue (A Perfect Circle), verse, G major?, 58 s
- Also fits, cleanest first: row 20 Today verse; row 22 Some People verse; row 18 A Chorus of Crickets chorus; row 25 Some People phrase; row 28 Some People phrase; row 50 Tragic Boogie verse; row 21 Over and Over verse; row 33 Shift Your Gaze chorus; row 51 Instant Destiny verse; row 24 The Numbers chorus; row 27 Over and Over verse; row 17 Running Redlights verse; row 32 Instant Destiny verse

### Row 11 bed: Jigsaw Falling Into Place (Radiohead)

- Row 11: Old Souls (The Life and Times), verse, G Lydian?, 19 s
- Row 12: Hummer (Smashing Pumpkins), hook, E Mixolydian?, 10 s
- Row 13: Old Souls (The Life and Times), phrase, Gb Phrygian / Gb Aeolian?, 7 s
- Also fits, cleanest first: row 51 Instant Destiny verse; row 22 Some People verse; row 24 The Numbers chorus; row 1 Over and Over verse; row 25 Some People phrase; row 28 Some People phrase; row 50 Tragic Boogie verse; row 39 Hummer hook; row 38 Posthumous Forgiveness verse; row 35 Instant Destiny chorus; row 32 Instant Destiny verse; row 20 Today verse; row 10 Blue verse; row 33 Shift Your Gaze chorus; row 7 Cherub Rock verse; row 17 Running Redlights verse; row 34 New Romance verse

### Row 14 bed: Tragic Boogie (The Life and Times)

- Row 14: Videotape (Radiohead), verse, B Aeolian?, 12 s
- Row 15: Bodysnatchers (Radiohead), phrase, Eb Dorian?, 7 s
- Row 16: Old Souls (The Life and Times), phrase, G Lydian?, 7 s
- Also fits, cleanest first: row 51 Instant Destiny verse; row 33 Shift Your Gaze chorus; row 1 Over and Over verse; row 11 Old Souls verse; row 25 Some People phrase; row 28 Some People phrase; row 39 Hummer hook; row 2 Some People phrase; row 12 Hummer hook; row 4 Blue chorus; row 21 Over and Over verse; row 9 Hummer verse; row 10 Blue verse; row 22 Some People verse; row 38 Posthumous Forgiveness verse; row 7 Cherub Rock verse; row 17 Running Redlights verse; row 35 Instant Destiny chorus; row 8 Jigsaw Falling Into Place verse; row 27 Over and Over verse; row 31 On Track chorus; row 34 New Romance verse; row 20 Today verse

### Row 17 bed: On Track (Tame Impala)

- Row 17: Running Redlights (The Life and Times), verse, B Aeolian?, 48 s
- Row 18: A Chorus of Crickets (The Life and Times), chorus, G Mixolydian / B Phrygian?, 16 s
- Row 19: A Chorus of Crickets (The Life and Times), hook, Gb Dorian?, 7 s
- Row 20: Today (Smashing Pumpkins), verse, B Aeolian?, 28 s
- Row 21: Over and Over (Beach House), verse, B Phrygian?, 36 s
- Row 22: Some People (Goldfrapp), verse, A Ionian?, 18 s
- Row 23: Posthumous Forgiveness (Tame Impala), verse, C Lydian?, 50 s
- Row 24: The Numbers (Radiohead), chorus, C major?, 16 s
- Row 25: Some People (Goldfrapp), phrase, B Ionian?, 8 s
- Row 26: Rocket (Smashing Pumpkins), verse, Gb major?, 26 s
- Row 27: Over and Over (Beach House), verse, G major?, 36 s
- Also fits, cleanest first: row 6 All I Need phrase; row 51 Instant Destiny verse; row 7 Cherub Rock verse; row 4 Blue chorus; row 10 Blue verse; row 8 Jigsaw Falling Into Place verse; row 9 Hummer verse

### Row 28 bed: Old Souls (The Life and Times)

- Row 28: Some People (Goldfrapp), phrase, Db Ionian?, 9 s
- Row 29: Over and Over (Beach House), chorus, D Lydian?, 22 s
- Row 30: Bodysnatchers (Radiohead), phrase, Db Dorian?, 7 s
- Also fits, cleanest first: row 10 Blue verse; row 22 Some People verse; row 33 Shift Your Gaze chorus; row 1 Over and Over verse; row 14 Videotape verse; row 15 Bodysnatchers phrase; row 18 A Chorus of Crickets chorus; row 36 A Chorus of Crickets hook; row 50 Tragic Boogie verse; row 6 All I Need phrase; row 12 Hummer hook; row 8 Jigsaw Falling Into Place verse; row 26 Rocket verse; row 7 Cherub Rock verse; row 9 Hummer verse; row 51 Instant Destiny verse; row 38 Posthumous Forgiveness verse; row 27 Over and Over verse; row 31 On Track chorus; row 34 New Romance verse; row 17 Running Redlights verse

### Vocals for any bed

- Row 31: On Track (Tame Impala), chorus, G Lydian?, 80 s
- Row 32: Instant Destiny (Tame Impala), verse, D Ionian?, 33 s
- Row 33: Shift Your Gaze (The Life and Times), chorus, Gb Phrygian?, 29 s
- Row 34: New Romance (Beach House), verse, A major / B Mixolydian?, 24 s
- Row 35: Instant Destiny (Tame Impala), chorus, G Lydian?, 68 s
- Row 36: A Chorus of Crickets (The Life and Times), hook, D Ionian?, 16 s
- Row 37: Old Souls (The Life and Times), phrase, Gb Phrygian / Gb Aeolian?, 7 s
- Row 38: Posthumous Forgiveness (Tame Impala), verse, Gb Phrygian?, 72 s
- Row 39: Hummer (Smashing Pumpkins), hook, A Mixolydian?, 10 s
- Row 40: Old Souls (The Life and Times), phrase, Gb Phrygian?, 8 s
- Row 41: Weird Fishes / Arpeggi (Radiohead), verse, D Ionian?, 20 s
- Row 42: Tragic Boogie (The Life and Times), verse, A Mixolydian?, 40 s
- Row 43: Shift Your Gaze (The Life and Times), verse, G Ionian?, 10 s
- Row 50: Tragic Boogie (The Life and Times), verse, D Ionian?, 12 s
- Row 51: Instant Destiny (Tame Impala), verse, D Ionian?, 50 s

### Experimental

- Row 54: Gravity (A Perfect Circle), hook, Gb Aeolian / Gb Phrygian?, 14 s
- Row 54: Sunset (Beach House), phrase, D Ionian?, 8 s
- Row 55: Gravity (A Perfect Circle), hook, E Aeolian / Gb Phrygian?, 10 s
- Row 55: Sunset (Beach House), phrase, A Ionian?, 7 s
- Row 56: Gravity (A Perfect Circle), chorus, B Aeolian?, 30 s
- Row 57: Lost In Yesterday (Tame Impala), verse, A Dorian / Gb Phrygian?, 29 s
- Row 58: Tomorrow's Dust (Tame Impala), verse, C Lydian?, 53 s
- Row 59: Finale (Beach House), verse, D Ionian?, 13 s
- Row 60: ESP (Beach House), verse, Gb Phrygian?, 41 s
- Row 61: ESP (Beach House), verse, Gb Phrygian?, 25 s
- Row 62: Finale (Beach House), verse, E Dorian?, 28 s
- Row 63: Sunset (Beach House), verse, D Ionian?, 37 s

## A set, 118.9 BPM

File: GT_Clean_A_keys_rU_stretchfix_fix2_rescue_keyfix_fix5_fix7_fix8_onevox_r13.als

### Row 1 bed: The Outsider (A Perfect Circle)

- Row 1: Sunset (Beach House), verse, B Mixolydian?, 10 s
- Row 2: Sunset (Beach House), verse, E Ionian?, 10 s
- Row 3: House of Cards (Radiohead), verse, E Mixolydian?, 11 s
- Row 4: Lost In Yesterday (Tame Impala), verse, F Phrygian?, 40 s
- Row 5: It Might Be Time (Tame Impala), chorus, D major?, 20 s
- Row 6: The Nurse Who Loved Me (A Perfect Circle), phrase, E major?, 15 s
- Row 7: Glimmer (Tame Impala), verse, C major?, 11 s
- Row 8: One More Hour (Tame Impala), verse, E major?, 43 s
- Row 9: Disarm (Smashing Pumpkins), phrase, Ab Aeolian?, 9 s
- Row 10: Convict (The Appleseed Cast), phrase, B major?, 15 s
- Row 11: The Argument (The Appleseed Cast), verse, B major?, 23 s
- Row 12: Archie, Marry Me (Alvvays), verse, Gb major?, 51 s
- Row 13: Only You Know (Beach House), phrase, B major?, 14 s
- Row 14: Last Minute (Hooray For Earth), chorus, Ab major?, 16 s
- Also fits, cleanest first: row 23 Lost In Yesterday verse; row 35 Gravity hook; row 17 House of Cards phrase; row 28 Lost In Yesterday phrase; row 33 Lost In Yesterday phrase; row 25 One More Year verse; row 48 Lost In Yesterday verse; row 18 One More Hour verse; row 27 Asleep in the Trunk chorus; row 31 Gravity chorus

### Row 15 bed: Crimes (A Perfect Circle)

- Row 15: Let It Happen (Tame Impala), verse, Db Aeolian?, 24 s
- Row 16: House of Cards (Radiohead), hook, Db Dorian / Db Aeolian?, 10 s
- Row 17: House of Cards (Radiohead), phrase, Gb Mixolydian?, 9 s
- Row 18: One More Hour (Tame Impala), verse, Gb Ionian?, 12 s
- Also fits, cleanest first: row 40 Somewhere Else chorus; row 13 Only You Know phrase; row 9 Disarm phrase; row 21 Gravity hook; row 33 Lost In Yesterday phrase; row 19 Sunset verse; row 24 House of Cards verse; row 48 Lost In Yesterday verse; row 25 One More Year verse; row 26 Finale verse; row 8 One More Hour verse; row 7 Glimmer verse; row 38 Lost In Yesterday verse; row 6 The Nurse Who Loved Me phrase; row 34 Gravity chorus; row 10 Convict phrase; row 4 Lost In Yesterday verse; row 29 Asleep in the Trunk verse; row 50 The Noose verse

### Row 19 bed: Gravity (A Perfect Circle), not in 4/4 (7-beat)

- Row 19: Sunset (Beach House), verse, E Ionian?, 13 s
- Row 20: Gravity (A Perfect Circle), verse, Db Aeolian?, 17 s
- Row 21: Gravity (A Perfect Circle), hook, Gb Mixolydian / Gb Dorian?, 10 s
- Row 22: Through Me (Beach House), chorus, A Ionian?, 63 s
- Also fits, cleanest first: row 29 Asleep in the Trunk verse; row 6 The Nurse Who Loved Me phrase; row 5 It Might Be Time chorus; row 11 The Argument verse; row 13 Only You Know phrase; row 18 One More Hour verse; row 39 House of Cards chorus; row 17 House of Cards phrase; row 1 Sunset verse; row 33 Lost In Yesterday phrase; row 2 Sunset verse; row 32 House of Cards hook; row 48 Lost In Yesterday verse; row 8 One More Hour verse; row 26 Finale verse; row 15 Let It Happen verse; row 38 Lost In Yesterday verse; row 25 One More Year verse; row 4 Lost In Yesterday verse

### Row 23 bed: The Outsider (A Perfect Circle)

- Row 23: Lost In Yesterday (Tame Impala), verse, Db Ionian?, 15 s
- Row 24: House of Cards (Radiohead), verse, Gb Mixolydian?, 13 s
- Row 25: One More Year (Tame Impala), verse, Db major?, 34 s
- Row 26: Finale (Beach House), verse, E Lydian?, 26 s
- Row 27: Asleep in the Trunk (Shiner), chorus, C major?, 32 s
- Also fits, cleanest first: row 35 Gravity hook; row 9 Disarm phrase; row 17 House of Cards phrase; row 1 Sunset verse; row 33 Lost In Yesterday phrase; row 4 Lost In Yesterday verse; row 48 Lost In Yesterday verse; row 38 Lost In Yesterday verse; row 8 One More Hour verse; row 7 Glimmer verse; row 6 The Nurse Who Loved Me phrase; row 5 It Might Be Time chorus; row 13 Only You Know phrase; row 30 Glass Eyes chorus; row 18 One More Hour verse; row 29 Asleep in the Trunk verse; row 51 Racy verse; row 31 Gravity chorus

### Row 28 bed: Crimes (A Perfect Circle)

- Row 28: Lost In Yesterday (Tame Impala), phrase, Db minor / Db Aeolian?, 7 s
- Row 29: Asleep in the Trunk (Shiner), verse, B major?, 47 s
- Row 30: Glass Eyes (Radiohead), chorus, Ab major?, 16 s
- Also fits, cleanest first: row 4 Lost In Yesterday verse; row 6 The Nurse Who Loved Me phrase; row 11 The Argument verse; row 10 Convict phrase; row 18 One More Hour verse; row 14 Last Minute chorus; row 35 Gravity hook; row 9 Disarm phrase; row 17 House of Cards phrase; row 33 Lost In Yesterday phrase; row 3 House of Cards verse; row 8 One More Hour verse; row 26 Finale verse; row 23 Lost In Yesterday verse; row 7 Glimmer verse; row 38 Lost In Yesterday verse; row 25 One More Year verse; row 5 It Might Be Time chorus; row 20 Gravity verse; row 31 Gravity chorus

### Row 49 bed: Crimes (A Perfect Circle, other section, no drums)

- Row 50: The Noose (A Perfect Circle), verse, B Phrygian / B Aeolian?, 50 s
- Row 51: Racy (Hooray For Earth), verse, B Aeolian?, 29 s
- Also fits, cleanest first: row 8 One More Hour verse; row 27 Asleep in the Trunk chorus; row 26 Finale verse; row 7 Glimmer verse; row 40 Somewhere Else chorus; row 6 The Nurse Who Loved Me phrase; row 5 It Might Be Time chorus; row 13 Only You Know phrase; row 10 Convict phrase; row 18 One More Hour verse; row 35 Gravity hook; row 39 House of Cards chorus; row 9 Disarm phrase; row 17 House of Cards phrase; row 1 Sunset verse; row 33 Lost In Yesterday phrase; row 2 Sunset verse; row 19 Sunset verse; row 3 House of Cards verse; row 16 House of Cards hook; row 32 House of Cards hook; row 29 Asleep in the Trunk verse; row 22 Through Me chorus; row 34 Gravity chorus; row 44 It Might Be Time verse; row 14 Last Minute chorus; row 38 Lost In Yesterday verse; row 20 Gravity verse; row 48 Lost In Yesterday verse; row 31 Gravity chorus; row 25 One More Year verse

### Row 52 bed: Quiet (Smashing Pumpkins), 98.4 BPM


### Row 53 bed: Quiet (Smashing Pumpkins), 98.1 BPM

- Row 53: Weak And Powerless (A Perfect Circle), verse, Ab Aeolian?, 40 s
- Row 54: Breathe Deeper (Tame Impala), verse, E Mixolydian / E Ionian?, 11 s
- Row 55: Present Tense (Radiohead), phrase, Gb Aeolian?, 9 s
- Row 56: Borderline (Tame Impala), verse, E Mixolydian?, 39 s
- Row 57: Reckoner (Radiohead), verse, E Aeolian?, 35 s
- Row 58: Breathe Deeper (Tame Impala), verse, Eb Ionian?, 21 s
- Row 59: Masquerade (Beach House), chorus, A Ionian / Ab Phrygian?, 12 s
- Row 60: Breathe Deeper (Tame Impala), verse, E Ionian / Eb Phrygian?, 32 s
- Row 61: VOID (Melanie Martinez), chorus, E major?, 39 s
- Row 62: High School Sweethearts (Melanie Martinez), verse, D major?, 50 s
- Row 63: Tomorrow's Dust (Tame Impala), verse, E major?, 29 s
- Row 64: DEATH (Melanie Martinez), verse, Db major?, 33 s
- Row 65: Road to Somewhere (Goldfrapp), chorus, D major?, 27 s
- Row 66: VOID (Melanie Martinez), phrase, E major?, 9 s
- Row 67: Borderline (Tame Impala), verse, E major?, 27 s
- Row 68: High School Sweethearts (Melanie Martinez), chorus, D major?, 56 s
- Row 69: Tomorrow's Dust (Tame Impala), verse, D major?, 45 s
- Row 70: Road to Somewhere (Goldfrapp), verse, E major?, 51 s
- Row 71: Daydreaming (Radiohead), verse, B major?, 88 s
- Row 72: Masquerade (Beach House), chorus, E major?, 42 s
- Row 73: DEATH (Melanie Martinez), verse, B major?, 59 s

### Vocals for any bed

- Row 31: Gravity (A Perfect Circle), chorus, Gb Aeolian / Ab Aeolian?, 14 s
- Row 32: House of Cards (Radiohead), hook, B Dorian / B Aeolian?, 10 s
- Row 33: Lost In Yesterday (Tame Impala), phrase, Gb minor / Gb Aeolian?, 7 s
- Row 34: Gravity (A Perfect Circle), chorus, Db Phrygian / Db Aeolian?, 19 s
- Row 35: Gravity (A Perfect Circle), hook, B Dorian?, 10 s
- Row 38: Lost In Yesterday (Tame Impala), verse, Gb minor / B Dorian?, 33 s
- Row 39: House of Cards (Radiohead), chorus, B Dorian / B Aeolian?, 21 s
- Row 40: Somewhere Else (Hooray For Earth), chorus, B Dorian?, 19 s
- Row 44: It Might Be Time (Tame Impala), verse, E Mixolydian?, 31 s
- Row 48: Lost In Yesterday (Tame Impala), verse, B Dorian / Ab Phrygian?, 39 s

### Experimental

- Row 75: The Noose (A Perfect Circle), verse, Gb minor / Db Phrygian?, 32 s
- Row 76: Breathe Deeper (Tame Impala), verse, E Mixolydian / E Ionian?, 9 s
- Row 76: Runaway (Beach House), chorus, A Ionian?, 16 s
- Row 76: Masquerade (Beach House), hook, A Ionian / Ab Phrygian?, 10 s
- Row 77: Masquerade (Beach House), phrase, Db Phrygian?, 6 s
- Row 78: Breathe Deeper (Tame Impala), verse, A Ionian?, 18 s
- Row 78: On Track (Tame Impala), chorus, Gb Aeolian?, 56 s
- Row 78: A Chorus of Crickets (The Life and Times), hook, E Mixolydian / Ab Phrygian?, 11 s
- Row 79: Breathe Deeper (Tame Impala), verse, A Ionian / Ab Phrygian?, 26 s
- Row 79: The Numbers (Radiohead), hook, Db Mixolydian?, 12 s
- Row 80: Through Me (Beach House), verse, Db Phrygian?, 27 s
- Row 81: Through Me (Beach House), chorus, Gb Aeolian?, 35 s
- Row 82: Tomorrow's Dust (Tame Impala), verse, E Mixolydian?, 36 s
- Row 83: New Romance (Beach House), verse, E Mixolydian?, 13 s
- Row 84: Cologne Cerrone Houdini (Goldfrapp), chorus, A Mixolydian?, 31 s
- Row 85: Weird Fishes / Arpeggi (Radiohead), verse, A Ionian?, 19 s
- Row 87: Sunset (Beach House), verse, E Ionian?, 13 s. Row 87: with the Gravity bed, looping cleanly every 28 beats

## E set, 124.0 BPM

File: GT_Clean_E_keys_rS_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r15.als

### Row 1 bed: Nude (Radiohead), not in 4/4 (12-beat)

- Row 1: One More Hour (Tame Impala), verse, Gb Ionian?, 12 s
- Row 2: Lost In Yesterday (Tame Impala), verse, B Ionian?, 12 s
- Row 3: One More Hour (Tame Impala), verse, Db Ionian?, 46 s
- Row 4: The Alligator (Shiner), verse, Db major?, 23 s
- Row 5: Is It True (Tame Impala), verse, Db major?, 55 s
- Row 6: Gravity (A Perfect Circle), hook, E Mixolydian / E Dorian?, 10 s
- Row 7: Last Minute (Hooray For Earth), verse, B major?, 27 s
- Row 8: Airs (Hooray For Earth), phrase, Db major?, 12 s
- Row 9: The Nurse Who Loved Me (A Perfect Circle), verse, G Aeolian?, 15 s
- Row 10: Disarm (Smashing Pumpkins), phrase, Db major?, 9 s
- Row 11: The Noose (A Perfect Circle), phrase, F major?, 11 s
- Row 12: A Place In Line (The Appleseed Cast), phrase, Db major?, 12 s
- Row 13: Bringing Us Closer Together (Hooray For Earth), verse, Db major?, 19 s
- Row 14: Rooms And Gardens (The Appleseed Cast), phrase, A major?, 10 s
- Row 15: On Reflection (The Appleseed Cast), phrase, E major?, 12 s
- Row 16: Is It True (Tame Impala), verse, Db major?, 47 s
- Row 17: Airs (Hooray For Earth), phrase, B major?, 9 s
- Row 18: Disarm (Smashing Pumpkins), phrase, G major?, 15 s
- Also fits, cleanest first: row 58 Gravity chorus; row 54 Gravity hook; row 60 Gravity hook; row 69 Gravity chorus; row 73 Gravity chorus; row 50 The Lucid Dream phrase; row 67 Sunset verse; row 75 The Noose verse; row 35 Glimmer verse; row 53 Gravity hook

### Row 19 bed: Sunset (Beach House)

- Row 19: Sunset (Beach House), verse, B Mixolydian?, 9 s
- Row 20: Finale (Beach House), verse, D Ionian?, 17 s
- Row 21: Disarm (Smashing Pumpkins), verse, E Ionian?, 36 s
- Also fits, cleanest first: row 34 Gravity chorus; row 32 Finale verse; row 82 Let It Happen verse; row 83 Let It Happen verse; row 30 Monster Love verse; row 49 Gravity chorus; row 1 One More Hour verse; row 2 Lost In Yesterday verse; row 53 Gravity hook; row 15 On Reflection phrase; row 31 Gravity chorus; row 40 Disarm phrase; row 54 Gravity hook; row 60 Gravity hook; row 73 Gravity chorus; row 23 Lost In Yesterday phrase; row 44 Lost In Yesterday phrase; row 33 The Lucid Dream phrase; row 50 The Lucid Dream phrase; row 14 Rooms And Gardens phrase; row 17 Airs phrase; row 22 One More Hour verse; row 3 One More Hour verse; row 71 Finale verse; row 65 Gravity chorus; row 63 It Might Be Time verse; row 39 Airs chorus; row 51 Let It Happen verse; row 68 Lost In Yesterday verse; row 59 Lost In Yesterday verse; row 81 Let It Happen verse; row 62 Gravity chorus; row 57 Lost In Yesterday verse; row 27 Gravity chorus; row 77 Lost In Yesterday verse; row 42 One More Hour phrase; row 43 Somewhere Else chorus

### Row 22 bed: Gravity (A Perfect Circle), not in 4/4 (7-beat)

- Row 22: One More Hour (Tame Impala), verse, B Ionian?, 62 s
- Row 23: Lost In Yesterday (Tame Impala), phrase, Db minor / Db Aeolian?, 7 s
- Row 24: Only You Know (Beach House), phrase, Eb Phrygian?, 10 s
- Row 25: Through Me (Beach House), chorus, Gb Ionian?, 60 s
- Row 26: Through Me (Beach House), chorus, Db Mixolydian?, 33 s
- Also fits, cleanest first: row 77 Lost In Yesterday verse; row 39 Airs chorus; row 75 The Noose verse; row 81 Let It Happen verse; row 82 Let It Happen verse; row 83 Let It Happen verse; row 35 Glimmer verse; row 13 Bringing Us Closer Together verse; row 1 One More Hour verse; row 2 Lost In Yesterday verse; row 10 Disarm phrase; row 15 On Reflection phrase; row 40 Disarm phrase; row 19 Sunset verse; row 61 Sunset phrase; row 70 The Lucid Dream phrase; row 28 Sunset verse; row 50 The Lucid Dream phrase; row 29 Sunset verse; row 48 Sunset verse; row 14 Rooms And Gardens phrase; row 17 Airs phrase; row 5 Is It True verse; row 16 Is It True verse; row 68 Lost In Yesterday verse; row 74 The Noose verse; row 72 The Noose verse; row 30 Monster Love verse; row 3 One More Hour verse; row 45 The Noose verse; row 59 Lost In Yesterday verse; row 36 The Noose chorus; row 9 The Nurse Who Loved Me verse; row 38 Somewhere Else verse; row 71 Finale verse; row 57 Lost In Yesterday verse; row 51 Let It Happen verse

### Row 27 bed: Let It Happen (Tame Impala)

- Row 27: Gravity (A Perfect Circle), chorus, B Aeolian?, 40 s
- Row 28: Sunset (Beach House), verse, E Ionian?, 13 s
- Row 29: Sunset (Beach House), verse, E Ionian?, 13 s
- Row 30: Monster Love (Goldfrapp), verse, B Mixolydian?, 22 s
- Row 31: Gravity (A Perfect Circle), chorus, Gb Phrygian?, 14 s
- Row 32: Finale (Beach House), verse, G Lydian?, 25 s
- Row 33: The Lucid Dream (The Life and Times), phrase, D Lydian?, 8 s
- Row 34: Gravity (A Perfect Circle), chorus, E Mixolydian?, 36 s
- Row 35: Glimmer (Tame Impala), verse, Bb major?, 11 s
- Row 36: The Noose (A Perfect Circle), chorus, E major?, 27 s
- Row 37: The Nurse Who Loved Me (A Perfect Circle), phrase, D major?, 15 s
- Row 38: Somewhere Else (Hooray For Earth), verse, E major?, 16 s
- Row 39: Airs (Hooray For Earth), chorus, B major?, 28 s
- Row 40: Disarm (Smashing Pumpkins), phrase, Bb Aeolian?, 9 s
- Row 41: So Far So (Shiner), phrase, F major?, 14 s
- Row 42: One More Hour (Tame Impala), phrase, A major?, 15 s
- Row 43: Somewhere Else (Hooray For Earth), chorus, B major?, 40 s
- Row 44: Lost In Yesterday (Tame Impala), phrase, E major?, 10 s
- Also fits, cleanest first: row 62 Gravity chorus; row 20 Finale verse; row 6 Gravity hook; row 65 Gravity chorus; row 68 Lost In Yesterday verse; row 2 Lost In Yesterday verse; row 57 Lost In Yesterday verse

### Vocals for any bed

- Row 45: The Noose (A Perfect Circle), verse, Db minor / Ab Phrygian?, 31 s
- Row 46: Gravity (A Perfect Circle), chorus, Db Aeolian / Eb Aeolian?, 14 s
- Row 47: Only You Know (Beach House), phrase, Ab Aeolian / Gb Dorian?, 10 s
- Row 48: Sunset (Beach House), verse, E Ionian?, 9 s
- Row 49: Gravity (A Perfect Circle), chorus, Ab Phrygian / Ab Aeolian?, 18 s
- Row 50: The Lucid Dream (The Life and Times), phrase, Gb Aeolian / Ab Aeolian?, 8 s
- Row 51: Let It Happen (Tame Impala), verse, E Ionian?, 23 s
- Row 52: True Love Waits (Radiohead), hook, B Ionian?, 11 s
- Row 53: Gravity (A Perfect Circle), hook, Gb Aeolian / Ab Aeolian?, 14 s
- Row 54: Gravity (A Perfect Circle), hook, Gb Aeolian / Ab Phrygian?, 14 s
- Row 55: Nude (Radiohead), phrase, Ab Phrygian?, 8 s
- Row 57: Lost In Yesterday (Tame Impala), verse, Gb minor / B Dorian?, 32 s
- Row 58: Gravity (A Perfect Circle), chorus, Db Aeolian?, 14 s
- Row 59: Lost In Yesterday (Tame Impala), verse, Gb Dorian / Eb Phrygian?, 38 s
- Row 60: Gravity (A Perfect Circle), hook, Gb Aeolian / Ab Phrygian?, 14 s
- Row 61: Sunset (Beach House), phrase, B Ionian?, 9 s
- Row 62: Gravity (A Perfect Circle), chorus, B Aeolian?, 40 s
- Row 63: It Might Be Time (Tame Impala), verse, B Mixolydian?, 30 s
- Row 64: Sunset (Beach House), verse, E Ionian?, 13 s
- Row 65: Gravity (A Perfect Circle), chorus, E Aeolian?, 40 s
- Row 67: Sunset (Beach House), verse, E Ionian?, 12 s
- Row 68: Lost In Yesterday (Tame Impala), verse, Ab Phrygian?, 39 s
- Row 69: Gravity (A Perfect Circle), chorus, Gb Aeolian / Ab Aeolian?, 14 s
- Row 70: The Lucid Dream (The Life and Times), phrase, Eb Ionian?, 8 s
- Row 71: Finale (Beach House), verse, Gb Dorian?, 37 s
- Row 72: The Noose (A Perfect Circle), verse, Ab Phrygian / Ab Aeolian?, 48 s
- Row 73: Gravity (A Perfect Circle), chorus, Gb Aeolian / Ab Phrygian?, 14 s
- Row 74: The Noose (A Perfect Circle), verse, Ab Phrygian / Ab Aeolian?, 48 s
- Row 75: The Noose (A Perfect Circle), verse, Eb Aeolian?, 27 s
- Row 76: The Noose (A Perfect Circle), verse, E Ionian?, 27 s
- Row 77: Lost In Yesterday (Tame Impala), verse, Gb Dorian / Eb Phrygian?, 38 s
- Row 78: Racy (Hooray For Earth), verse, Db Aeolian?, 28 s
- Row 79: The Noose (A Perfect Circle), verse, E minor / B Phrygian?, 31 s
- Row 80: The Noose (A Perfect Circle), verse, E minor / B Phrygian?, 31 s
- Row 81: Let It Happen (Tame Impala), verse, Db Aeolian?, 23 s
- Row 82: Let It Happen (Tame Impala), verse, Db Aeolian?, 24 s
- Row 83: Let It Happen (Tame Impala), verse, Db Aeolian?, 24 s
- Row 84: The Noose (A Perfect Circle), verse, B Aeolian / E minor?, 31 s
- Row 85: Finale (Beach House), verse, E Dorian?, 37 s

### Experimental

- Row 87: Masquerade (Beach House), hook, A Ionian / Ab Phrygian?, 10 s
- Row 88: Quiet (Smashing Pumpkins), hook, Ab Phrygian?, 7 s
- Row 89: Masquerade (Beach House), phrase, Ab Phrygian?, 6 s
- Row 90: Instant Destiny (Tame Impala), verse, E Ionian?, 43 s
- Row 90: A Chorus of Crickets (The Life and Times), chorus, E Mixolydian / Ab Phrygian?, 21 s
- Row 90: Coda (The Life and Times), phrase, Gb Dorian?, 13 s
- Row 91: Through Me (Beach House), verse, Ab Phrygian?, 26 s
- Row 91: Runaway (Beach House), chorus, E Ionian?, 15 s
- Row 92: Weird Fishes / Arpeggi (Radiohead), verse, E Ionian / Eb Phrygian?, 18 s
- Row 93: Shift Your Gaze (The Life and Times), chorus, Ab Phrygian?, 38 s
- Row 94: New Romance (Beach House), verse, E Ionian?, 26 s
- Row 95: Breathe Deeper (Tame Impala), verse, E Mixolydian / E Ionian?, 9 s
- Row 96: Breathe Deeper (Tame Impala), verse, E Ionian / Eb Phrygian?, 25 s
- Row 97: The Noose (A Perfect Circle), verse, E Ionian?, 48 s
- Row 98: The Noose (A Perfect Circle), verse, E Ionian?, 48 s
- Row 99: Let It Happen (Tame Impala), verse, Db Aeolian?, 24 s
- Row 100: One More Hour (Tame Impala), verse, Gb Ionian?, 12 s. Row 100: with the Nude bed, looping cleanly every 24 beats
- Row 101: One More Hour (Tame Impala), verse, B Ionian?, 62 s. Row 101: with the Gravity bed, looping cleanly every 28 beats

## B set, 120.0 BPM

File: GT_Clean_B_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix7_onevox_r13.als

### Row 1 bed: Crimes (A Perfect Circle)

- Row 1: The Politics of Driving (The Life and Times), verse, Ab Ionian?, 22 s
- Row 2: House of Cards (Radiohead), chorus, Gb Mixolydian?, 8 s
- Row 3: Let It Happen (Tame Impala), verse, Eb Aeolian?, 24 s
- Also fits, cleanest first: row 35 It Might Be Time verse; row 25 Lost In Yesterday verse; row 41 Sails chorus; row 14 Let It Happen verse; row 42 Disarm verse; row 59 Somewhere Else chorus; row 18 One More Year verse; row 64 Gravity chorus; row 10 One More Hour verse; row 52 Gravity chorus; row 5 Lost In Yesterday verse; row 13 Gravity chorus; row 29 Is It True verse; row 53 Gravity hook; row 61 Gravity hook; row 70 Gravity hook; row 4 Sunset verse; row 6 Lost In Yesterday phrase; row 15 Sunset phrase; row 54 Lost In Yesterday phrase; row 12 Sunset verse; row 17 House of Cards phrase; row 39 It Might Be Time verse; row 16 Lost In Yesterday verse; row 45 Only You Know verse; row 19 Sails verse; row 31 Glimmer verse; row 65 Finale verse; row 22 Disarm verse; row 40 Steps And Numbers verse; row 30 Last Minute verse; row 34 Happiness verse; row 33 One More Year verse; row 46 One More Year verse; row 23 The Politics of Driving verse

### Row 4 bed: Only You Know (Beach House)

- Row 4: Sunset (Beach House), verse, B Mixolydian?, 10 s
- Row 5: Lost In Yesterday (Tame Impala), verse, B Ionian?, 12 s
- Row 6: Lost In Yesterday (Tame Impala), phrase, Db minor / Db Aeolian?, 7 s
- Row 7: True Love Waits (Radiohead), hook, B Ionian?, 11 s
- Also fits, cleanest first: row 8 One More Hour verse; row 59 Somewhere Else chorus; row 32 The Nurse Who Loved Me phrase; row 40 Steps And Numbers verse; row 10 One More Hour verse; row 63 Gravity hook; row 15 Sunset phrase; row 54 Lost In Yesterday phrase; row 17 House of Cards phrase; row 55 Lost In Yesterday verse; row 33 One More Year verse; row 16 Lost In Yesterday verse; row 14 Let It Happen verse; row 48 Let It Happen verse; row 21 Glimmer verse; row 62 Lost In Yesterday verse; row 22 Disarm verse; row 36 Asleep in the Trunk chorus; row 64 Gravity chorus; row 30 Last Minute verse; row 52 Gravity chorus; row 69 Sunset verse; row 13 Gravity chorus; row 58 House of Cards chorus; row 20 So Far So verse; row 25 Lost In Yesterday verse

### Row 8 bed: Finale (Beach House)

- Row 8: One More Hour (Tame Impala), verse, Db Ionian?, 48 s
- Row 9: House of Cards (Radiohead), verse, Gb Mixolydian?, 8 s
- Row 10: One More Hour (Tame Impala), verse, Gb Ionian?, 12 s
- Row 11: The Noose (A Perfect Circle), verse, G Ionian?, 50 s
- Also fits, cleanest first: row 16 Lost In Yesterday verse; row 33 One More Year verse; row 27 Gravity chorus; row 19 Sails verse; row 31 Glimmer verse; row 59 Somewhere Else chorus; row 32 The Nurse Who Loved Me phrase; row 36 Asleep in the Trunk chorus; row 30 Last Minute verse; row 5 Lost In Yesterday verse; row 13 Gravity chorus; row 56 Is It True verse; row 63 Gravity hook; row 53 Gravity hook; row 61 Gravity hook; row 70 Gravity hook; row 4 Sunset verse; row 15 Sunset phrase; row 69 Sunset verse; row 48 Let It Happen verse; row 21 Glimmer verse; row 62 Lost In Yesterday verse; row 22 Disarm verse; row 64 Gravity chorus; row 55 Lost In Yesterday verse; row 52 Gravity chorus; row 25 Lost In Yesterday verse

### Row 12 bed: Is It True (Tame Impala)

- Row 12: Sunset (Beach House), verse, Gb Ionian?, 13 s
- Row 13: Gravity (A Perfect Circle), chorus, Gb Aeolian / Ab Phrygian?, 14 s
- Row 14: Let It Happen (Tame Impala), verse, Eb Aeolian?, 24 s
- Also fits, cleanest first: row 16 Lost In Yesterday verse; row 62 Lost In Yesterday verse; row 19 Sails verse; row 18 One More Year verse; row 10 One More Hour verse; row 5 Lost In Yesterday verse; row 6 Lost In Yesterday phrase; row 54 Lost In Yesterday phrase; row 33 One More Year verse; row 8 One More Hour verse; row 31 Glimmer verse; row 32 The Nurse Who Loved Me phrase; row 11 The Noose verse; row 64 Gravity chorus; row 30 Last Minute verse; row 55 Lost In Yesterday verse; row 58 House of Cards chorus; row 65 Finale verse; row 25 Lost In Yesterday verse

### Row 15 bed: Lost In Yesterday (Tame Impala)

- Row 15: Sunset (Beach House), phrase, E Ionian?, 10 s
- Row 16: Lost In Yesterday (Tame Impala), verse, Eb Phrygian?, 40 s
- Row 17: House of Cards (Radiohead), phrase, Db Aeolian?, 8 s
- Row 18: One More Year (Tame Impala), verse, Db major?, 19 s
- Row 19: Sails (Hooray For Earth), verse, Gb major?, 22 s
- Row 20: So Far So (Shiner), verse, E major?, 84 s
- Row 21: Glimmer (Tame Impala), verse, Gb major?, 42 s
- Also fits, cleanest first: row 27 Gravity chorus; row 32 The Nurse Who Loved Me phrase; row 30 Last Minute verse; row 63 Gravity hook; row 4 Sunset verse; row 8 One More Hour verse; row 48 Let It Happen verse; row 33 One More Year verse; row 31 Glimmer verse; row 64 Gravity chorus; row 10 One More Hour verse; row 13 Gravity chorus; row 11 The Noose verse

### Row 22 bed: The Outsider (A Perfect Circle)

- Row 22: Disarm (Smashing Pumpkins), verse, Db Ionian?, 35 s
- Row 23: The Politics of Driving (The Life and Times), verse, Bb Aeolian?, 19 s
- Row 24: House of Cards (Radiohead), verse, Gb Mixolydian?, 10 s
- Row 25: Lost In Yesterday (Tame Impala), verse, Gb Ionian?, 18 s
- Row 26: The Nurse Who Loved Me (A Perfect Circle), verse, F Aeolian?, 16 s
- Row 27: Gravity (A Perfect Circle), chorus, Gb Mixolydian?, 37 s
- Row 28: Disarm (Smashing Pumpkins), phrase, A Aeolian?, 9 s
- Row 29: Is It True (Tame Impala), verse, Db Mixolydian?, 14 s
- Row 30: Last Minute (Hooray For Earth), verse, A major?, 17 s
- Row 31: Glimmer (Tame Impala), verse, Bb major?, 11 s
- Row 32: The Nurse Who Loved Me (A Perfect Circle), phrase, E major?, 15 s
- Row 33: One More Year (Tame Impala), verse, A major?, 50 s
- Row 34: Happiness (Goldfrapp), verse, Db major?, 65 s
- Row 35: It Might Be Time (Tame Impala), verse, Db major?, 36 s
- Row 36: Asleep in the Trunk (Shiner), chorus, A major?, 24 s
- Row 37: Airs (Hooray For Earth), phrase, Db major?, 12 s
- Row 38: View Of A Burning City (The Appleseed Cast), verse, Bb major?, 70 s
- Row 39: It Might Be Time (Tame Impala), verse, Ab major?, 10 s
- Row 40: Steps And Numbers (The Appleseed Cast), verse, Ab major?, 16 s
- Row 41: Sails (Hooray For Earth), chorus, Db major?, 30 s
- Row 42: Disarm (Smashing Pumpkins), verse, Gb major?, 21 s
- Row 43: Airs (Hooray For Earth), phrase, Eb major?, 12 s
- Row 44: The Alligator (Shiner), chorus, Eb major?, 18 s
- Row 45: Only You Know (Beach House), verse, Gb major?, 31 s
- Row 46: One More Year (Tame Impala), verse, Db major?, 46 s
- Row 47: Archie, Marry Me (Alvvays), verse, Ab major?, 50 s
- Also fits, cleanest first: row 49 Gravity chorus; row 10 One More Hour verse

### Row 67 bed: Crimes (A Perfect Circle, other section, no drums)

- Row 68: True Love Waits (Radiohead), phrase, E Ionian / Eb Phrygian?, 8 s
- Also fits, cleanest first: row 16 Lost In Yesterday verse; row 34 Happiness verse; row 33 One More Year verse; row 8 One More Hour verse; row 62 Lost In Yesterday verse; row 22 Disarm verse; row 27 Gravity chorus; row 42 Disarm verse; row 21 Glimmer verse; row 59 Somewhere Else chorus; row 18 One More Year verse; row 32 The Nurse Who Loved Me phrase; row 36 Asleep in the Trunk chorus; row 64 Gravity chorus; row 30 Last Minute verse; row 37 Airs phrase; row 10 One More Hour verse; row 52 Gravity chorus; row 5 Lost In Yesterday verse; row 44 The Alligator chorus; row 58 House of Cards chorus; row 23 The Politics of Driving verse; row 28 Disarm phrase; row 56 Is It True verse; row 63 Gravity hook; row 53 Gravity hook; row 61 Gravity hook; row 70 Gravity hook; row 4 Sunset verse; row 6 Lost In Yesterday phrase; row 15 Sunset phrase; row 54 Lost In Yesterday phrase; row 12 Sunset verse; row 50 Only You Know phrase; row 24 House of Cards verse; row 2 House of Cards chorus; row 20 So Far So verse; row 11 The Noose verse; row 65 Finale verse; row 57 Finale verse; row 45 Only You Know verse; row 19 Sails verse; row 14 Let It Happen verse; row 48 Let It Happen verse; row 51 Let It Happen verse; row 69 Sunset verse; row 40 Steps And Numbers verse; row 55 Lost In Yesterday verse; row 46 One More Year verse; row 13 Gravity chorus

### Vocals for any bed

- Row 48: Let It Happen (Tame Impala), verse, Ab Aeolian?, 24 s
- Row 49: Gravity (A Perfect Circle), chorus, Ab Aeolian / Bb Phrygian?, 14 s
- Row 50: Only You Know (Beach House), phrase, Eb Phrygian?, 10 s
- Row 51: Let It Happen (Tame Impala), verse, Ab Aeolian?, 24 s
- Row 52: Gravity (A Perfect Circle), chorus, Ab Aeolian / Ab Phrygian?, 19 s
- Row 53: Gravity (A Perfect Circle), hook, Gb Mixolydian / Gb Dorian?, 10 s
- Row 54: Lost In Yesterday (Tame Impala), phrase, Db minor / Db Aeolian?, 7 s
- Row 55: Lost In Yesterday (Tame Impala), verse, E Lydian / E Ionian?, 39 s
- Row 56: Is It True (Tame Impala), verse, Gb Mixolydian?, 14 s
- Row 57: Finale (Beach House), verse, Db Dorian?, 38 s
- Row 58: House of Cards (Radiohead), chorus, Db Dorian / Db Aeolian?, 21 s
- Row 59: Somewhere Else (Hooray For Earth), chorus, Db Dorian?, 19 s
- Row 61: Gravity (A Perfect Circle), hook, Gb Mixolydian / Gb Dorian?, 10 s
- Row 62: Lost In Yesterday (Tame Impala), verse, Db minor / Gb Dorian?, 33 s
- Row 63: Gravity (A Perfect Circle), hook, Gb Aeolian / Ab Aeolian?, 14 s
- Row 64: Gravity (A Perfect Circle), chorus, Ab Phrygian / Ab Aeolian?, 19 s
- Row 65: Finale (Beach House), verse, Db Dorian?, 46 s
- Row 66: Sunset (Beach House), phrase, E Ionian?, 11 s
- Row 69: Sunset (Beach House), verse, E Ionian?, 51 s
- Row 70: Gravity (A Perfect Circle), hook, Gb Mixolydian / Gb Dorian?, 10 s
- Row 71: Sunset (Beach House), verse, B Mixolydian?, 12 s

### Experimental

- Row 74: Masquerade (Beach House), hook, B Ionian / Bb Phrygian?, 10 s
- Row 75: Last, First (Hooray For Earth), phrase, B Ionian?, 6 s
- Row 76: The Noose (A Perfect Circle), verse, Eb minor / Bb Phrygian?, 32 s
- Row 76: Through Me (Beach House), chorus, Eb Phrygian / E Ionian?, 62 s
- Row 77: A Chorus of Crickets (The Life and Times), hook, Gb Mixolydian / Bb Phrygian?, 11 s
- Row 78: The Rip (Portishead), chorus, B Ionian / E Ionian?, 48 s
- Row 78: Quiet (Smashing Pumpkins), hook, Eb Phrygian?, 8 s
- Row 79: Instant Destiny (Tame Impala), verse, Gb Mixolydian?, 44 s
- Row 80: Through Me (Beach House), verse, Eb Phrygian?, 27 s
- Row 80: Through Me (Beach House), chorus, Ab Aeolian?, 34 s
- Row 81: The Noose (A Perfect Circle), verse, Ab Aeolian?, 28 s
- Row 82: Cologne Cerrone Houdini (Goldfrapp), chorus, E Mixolydian?, 31 s
- Row 84: Tomorrow's Dust (Tame Impala), verse, Gb Mixolydian?, 36 s

## Gb set, 122.3 BPM

File: GT_Clean_Gb_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix7_onevox_r9.als

### Row 1 bed: Let It Happen (Tame Impala)

- Row 1: Sunset (Beach House), verse, Db Mixolydian?, 9 s
- Row 2: Gravity (A Perfect Circle), chorus, Ab Aeolian / Bb Phrygian?, 14 s
- Row 3: The Lucid Dream (The Life and Times), phrase, Db Lydian?, 7 s
- Row 4: The Nurse Who Loved Me (A Perfect Circle), phrase, E major?, 15 s
- Row 5: One More Hour (Tame Impala), phrase, E major?, 13 s
- Also fits, cleanest first: row 52 Lost In Yesterday verse; row 36 Lost In Yesterday verse; row 21 Finale verse; row 12 Finale verse; row 19 The Alligator chorus; row 27 Gravity chorus; row 13 Lost In Yesterday phrase; row 15 Sunset verse; row 23 Sunset verse; row 35 The Lucid Dream phrase; row 24 Sunset verse; row 33 Lost In Yesterday verse; row 22 Sunset verse; row 43 Finale verse; row 34 Somewhere Else chorus; row 38 It Might Be Time verse; row 41 Gravity hook; row 20 One More Hour verse; row 11 Lost In Yesterday verse

### Row 6 bed: The Noose (A Perfect Circle)

- Row 6: The Lucid Dream (The Life and Times), verse, Db Lydian?, 20 s
- Row 7: Disarm (Smashing Pumpkins), verse, Eb Ionian?, 36 s
- Row 8: Gravity (A Perfect Circle), hook, Ab Mixolydian / Ab Dorian?, 10 s
- Row 9: Through Me (Beach House), verse, Bb Phrygian?, 19 s
- Row 10: True Love Waits (Radiohead), phrase, F Phrygian?, 8 s
- Also fits, cleanest first: row 52 Lost In Yesterday verse; row 43 Finale verse; row 21 Finale verse; row 12 Finale verse; row 34 Somewhere Else chorus; row 42 Gravity hook; row 30 Gravity chorus; row 41 Gravity hook; row 20 One More Hour verse; row 45 Gravity chorus; row 47 Gravity hook; row 50 Gravity hook; row 11 Lost In Yesterday verse; row 19 The Alligator chorus; row 2 Gravity chorus; row 25 Only You Know verse; row 16 Is It True verse; row 27 Gravity chorus; row 28 Only You Know phrase; row 1 Sunset verse; row 13 Lost In Yesterday phrase; row 32 Gravity hook; row 15 Sunset verse; row 23 Sunset verse; row 35 The Lucid Dream phrase; row 46 The Lucid Dream phrase; row 48 The Lucid Dream phrase; row 24 Sunset verse; row 44 The Lucid Dream phrase; row 3 The Lucid Dream phrase; row 31 Let It Happen verse; row 14 Through Me chorus; row 36 Lost In Yesterday verse; row 5 One More Hour phrase; row 51 Finale verse

### Row 11 bed: The Outsider (A Perfect Circle)

- Row 11: Lost In Yesterday (Tame Impala), verse, Db Ionian?, 12 s
- Row 12: Finale (Beach House), verse, B Ionian?, 18 s
- Row 13: Lost In Yesterday (Tame Impala), phrase, Eb minor / Eb Aeolian?, 7 s
- Row 14: Through Me (Beach House), chorus, Gb Ionian?, 61 s
- Also fits, cleanest first: row 52 Lost In Yesterday verse; row 43 Finale verse; row 21 Finale verse; row 19 The Alligator chorus; row 2 Gravity chorus; row 16 Is It True verse; row 27 Gravity chorus; row 8 Gravity hook; row 1 Sunset verse; row 32 Gravity hook; row 17 Only You Know phrase; row 35 The Lucid Dream phrase; row 46 The Lucid Dream phrase; row 48 The Lucid Dream phrase; row 24 Sunset verse; row 44 The Lucid Dream phrase; row 22 Sunset verse; row 51 Finale verse; row 37 The Noose verse; row 40 Finale verse; row 34 Somewhere Else chorus; row 4 The Nurse Who Loved Me phrase; row 5 One More Hour phrase; row 42 Gravity hook; row 30 Gravity chorus; row 33 Lost In Yesterday verse; row 45 Gravity chorus; row 47 Gravity hook; row 50 Gravity hook; row 6 The Lucid Dream verse; row 49 The Noose verse; row 36 Lost In Yesterday verse; row 9 Through Me verse; row 25 Only You Know verse

### Row 15 bed: Only You Know (Beach House)

- Row 15: Sunset (Beach House), verse, Gb Ionian?, 13 s
- Row 16: Is It True (Tame Impala), verse, Db Mixolydian?, 14 s
- Row 17: Only You Know (Beach House), phrase, F Phrygian?, 10 s
- Also fits, cleanest first: row 52 Lost In Yesterday verse; row 38 It Might Be Time verse; row 31 Let It Happen verse; row 42 Gravity hook; row 30 Gravity chorus; row 41 Gravity hook; row 45 Gravity chorus; row 47 Gravity hook; row 50 Gravity hook; row 11 Lost In Yesterday verse; row 2 Gravity chorus; row 27 Gravity chorus; row 1 Sunset verse; row 13 Lost In Yesterday phrase; row 35 The Lucid Dream phrase; row 24 Sunset verse; row 3 The Lucid Dream phrase; row 29 Let It Happen verse; row 12 Finale verse; row 36 Lost In Yesterday verse; row 43 Finale verse; row 5 One More Hour phrase; row 33 Lost In Yesterday verse; row 20 One More Hour verse; row 22 Sunset verse; row 51 Finale verse; row 19 The Alligator chorus; row 21 Finale verse

### Row 18 bed: Gravity (A Perfect Circle), not in 4/4 (7-beat)

- Row 19: The Alligator (Shiner), chorus, Db major?, 18 s
- Row 20: One More Hour (Tame Impala), verse, Gb Ionian?, 12 s
- Row 21: Finale (Beach House), verse, E Lydian?, 25 s
- Row 22: Sunset (Beach House), verse, Gb Ionian?, 50 s
- Also fits, cleanest first: row 52 Lost In Yesterday verse; row 36 Lost In Yesterday verse; row 37 The Noose verse; row 12 Finale verse; row 11 Lost In Yesterday verse; row 1 Sunset verse; row 13 Lost In Yesterday phrase; row 35 The Lucid Dream phrase; row 24 Sunset verse; row 40 Finale verse; row 38 It Might Be Time verse; row 33 Lost In Yesterday verse; row 49 The Noose verse; row 34 Somewhere Else chorus; row 6 The Lucid Dream verse; row 14 Through Me chorus; row 51 Finale verse

### Row 23 bed: Happiness (Goldfrapp)

- Row 23: Sunset (Beach House), verse, Gb Ionian?, 13 s
- Row 24: Sunset (Beach House), verse, Gb Ionian?, 13 s
- Row 25: Only You Know (Beach House), verse, Db Mixolydian?, 16 s
- Also fits, cleanest first: row 20 One More Hour verse; row 11 Lost In Yesterday verse; row 27 Gravity chorus; row 32 Gravity hook; row 15 Sunset verse; row 35 The Lucid Dream phrase; row 3 The Lucid Dream phrase; row 22 Sunset verse; row 49 The Noose verse; row 29 Let It Happen verse; row 21 Finale verse; row 51 Finale verse; row 12 Finale verse; row 4 The Nurse Who Loved Me phrase; row 52 Lost In Yesterday verse; row 42 Gravity hook; row 41 Gravity hook; row 33 Lost In Yesterday verse; row 6 The Lucid Dream verse; row 19 The Alligator chorus; row 2 Gravity chorus; row 43 Finale verse

### Vocals for any bed

- Row 26: The Noose (A Perfect Circle), verse, Eb minor / Bb Phrygian?, 31 s
- Row 27: Gravity (A Perfect Circle), chorus, Db Aeolian / Eb Phrygian?, 14 s
- Row 28: Only You Know (Beach House), phrase, Bb Aeolian / Ab Dorian?, 10 s
- Row 29: Let It Happen (Tame Impala), verse, Ab Dorian?, 24 s
- Row 30: Gravity (A Perfect Circle), chorus, Bb Phrygian / Bb Aeolian?, 19 s
- Row 31: Let It Happen (Tame Impala), verse, Eb Aeolian?, 24 s
- Row 32: Gravity (A Perfect Circle), hook, Ab Dorian?, 10 s
- Row 33: Lost In Yesterday (Tame Impala), verse, Gb Lydian / Gb Ionian?, 38 s
- Row 34: Somewhere Else (Hooray For Earth), chorus, Ab Dorian?, 19 s
- Row 35: The Lucid Dream (The Life and Times), phrase, Db Aeolian / Eb Aeolian?, 8 s
- Row 36: Lost In Yesterday (Tame Impala), verse, Eb minor?, 32 s
- Row 37: The Noose (A Perfect Circle), verse, Eb minor?, 27 s
- Row 38: It Might Be Time (Tame Impala), verse, Db Mixolydian?, 30 s
- Row 40: Finale (Beach House), verse, Ab Dorian?, 45 s
- Row 41: Gravity (A Perfect Circle), hook, Bb Phrygian / Bb Aeolian?, 19 s
- Row 42: Gravity (A Perfect Circle), hook, Eb Aeolian?, 19 s
- Row 43: Finale (Beach House), verse, Db Dorian?, 38 s
- Row 44: The Lucid Dream (The Life and Times), phrase, F Aeolian?, 8 s
- Row 45: Gravity (A Perfect Circle), chorus, Bb Aeolian / Bb Phrygian?, 19 s
- Row 46: The Lucid Dream (The Life and Times), phrase, Eb Aeolian / F Aeolian?, 8 s
- Row 47: Gravity (A Perfect Circle), hook, Bb Aeolian / Bb Phrygian?, 19 s
- Row 48: The Lucid Dream (The Life and Times), phrase, Eb Aeolian / F Aeolian?, 8 s
- Row 49: The Noose (A Perfect Circle), verse, Bb Phrygian / Bb Aeolian?, 49 s
- Row 50: Gravity (A Perfect Circle), hook, Bb Aeolian / Bb Phrygian?, 19 s
- Row 51: Finale (Beach House), verse, Ab Dorian?, 38 s
- Row 52: Lost In Yesterday (Tame Impala), verse, Eb minor / Db Ionian?, 39 s

### Experimental

- Row 54: House of Cards (Radiohead), hook, Eb Dorian / Eb Aeolian?, 9 s
- Row 55: Masquerade (Beach House), hook, F Phrygian?, 10 s
- Row 56: Last, First (Hooray For Earth), phrase, Gb Ionian?, 6 s
- Row 57: Quiet (Smashing Pumpkins), hook, Bb Phrygian?, 7 s
- Row 58: Through Me (Beach House), chorus, Eb Aeolian?, 34 s
- Row 59: A Chorus of Crickets (The Life and Times), chorus, Db Mixolydian / F Phrygian?, 22 s
- Row 60: Instant Destiny (Tame Impala), verse, Db Mixolydian?, 44 s
- Row 60: House of Cards (Radiohead), chorus, Eb Dorian / Eb Aeolian?, 21 s
- Row 62: Finale (Beach House), verse, B Ionian?, 18 s. Row 62: with the Gravity bed, looping cleanly every 28 beats

## Db set, 117.0 BPM

File: GT_Clean_Db2_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r11.als

### Row 1 bed: Lullaby (A Perfect Circle) + One More Year (Tame Impala)

- Row 2: Let It Happen (Tame Impala), verse, C Aeolian?, 25 s
- Row 3: Lost In Yesterday (Tame Impala), verse, Db Ionian?, 12 s
- Row 4: Disarm (Smashing Pumpkins), verse, Db major?, 22 s
- Row 5: Nude (Radiohead), phrase, Ab Phrygian?, 8 s. Silent: the PHRASE track is off
- Row 6: Convict (The Appleseed Cast), phrase, Bb major?, 16 s. Silent: the PHRASE track is off
- Row 7: Be Sweet (Japanese Breakfast), verse, Eb major?, 76 s
- Also fits, cleanest first: row 29 Let It Happen verse; row 32 It Might Be Time verse; row 13 One More Hour verse; row 50 Gravity chorus; row 27 It Might Be Time verse; row 35 Lost In Yesterday verse; row 41 Lost In Yesterday verse; row 23 Lost In Yesterday verse; row 28 Glimmer verse; row 31 Desert Island Disk verse; row 11 Sails chorus; row 25 The Alligator chorus; row 9 Gravity chorus; row 20 Gravity chorus

### Row 8 bed: Lost In Yesterday (Tame Impala)

- Row 8: House of Cards (Radiohead), verse, Eb Mixolydian?, 9 s
- Row 9: Gravity (A Perfect Circle), chorus, Ab Aeolian / Bb Phrygian?, 14 s
- Row 10: Finale (Beach House), verse, B Ionian?, 18 s
- Row 11: Sails (Hooray For Earth), chorus, Db major?, 41 s
- Row 12: Is It True (Tame Impala), verse, Db major?, 50 s
- Also fits, cleanest first: row 29 Let It Happen verse; row 28 Glimmer verse; row 31 Desert Island Disk verse; row 26 Desert Island Disk verse; row 25 The Alligator chorus; row 20 Gravity chorus; row 17 Sunset verse; row 15 House of Cards hook; row 37 House of Cards hook; row 40 Gravity chorus; row 48 House of Cards verse; row 13 One More Hour verse

### Row 13 bed: One More Year (Tame Impala)

- Row 13: One More Hour (Tame Impala), verse, Ab Ionian?, 12 s
- Row 14: Monster Love (Goldfrapp), verse, Bb Mixolydian?, 24 s
- Row 15: House of Cards (Radiohead), hook, Bb Dorian / Bb Aeolian?, 10 s
- Also fits, cleanest first: row 40 Gravity chorus; row 27 It Might Be Time verse; row 29 Let It Happen verse; row 32 It Might Be Time verse; row 3 Lost In Yesterday verse; row 36 Gravity chorus; row 50 Gravity chorus; row 2 Let It Happen verse; row 23 Lost In Yesterday verse; row 28 Glimmer verse; row 11 Sails chorus; row 7 Be Sweet verse; row 41 Lost In Yesterday verse; row 25 The Alligator chorus; row 9 Gravity chorus; row 20 Gravity chorus

### Row 16 bed: Lullaby (A Perfect Circle, second loop) + Lost In Yesterday (Tame Impala, second loop)

- Also fits, cleanest first: row 29 Let It Happen verse; row 26 Desert Island Disk verse; row 9 Gravity chorus; row 20 Gravity chorus; row 17 Sunset verse; row 15 House of Cards hook; row 37 House of Cards hook; row 40 Gravity chorus; row 27 It Might Be Time verse; row 48 House of Cards verse; row 10 Finale verse; row 28 Glimmer verse; row 31 Desert Island Disk verse; row 33 Bringing Us Closer Together verse; row 32 It Might Be Time verse; row 34 Last Minute verse; row 13 One More Hour verse; row 25 The Alligator chorus

### Row 17 bed: Lost In Yesterday (Tame Impala, second loop)

- Row 17: Sunset (Beach House), verse, Db Mixolydian?, 10 s
- Row 18: The Nurse Who Loved Me (A Perfect Circle), verse, F Aeolian?, 16 s
- Row 19: The Politics of Driving (The Life and Times), verse, Ab Ionian?, 40 s
- Also fits, cleanest first: row 29 Let It Happen verse; row 26 Desert Island Disk verse; row 32 It Might Be Time verse; row 9 Gravity chorus; row 20 Gravity chorus; row 45 House of Cards hook; row 55 House of Cards chorus; row 57 House of Cards hook; row 58 House of Cards hook; row 60 House of Cards hook; row 40 Gravity chorus; row 27 It Might Be Time verse; row 4 Disarm verse; row 10 Finale verse; row 28 Glimmer verse; row 31 Desert Island Disk verse; row 13 One More Hour verse; row 25 The Alligator chorus; row 7 Be Sweet verse

### Row 20 bed: One More Year (Tame Impala, second loop)

- Row 20: Gravity (A Perfect Circle), chorus, Ab Aeolian?, 14 s
- Row 21: House of Cards (Radiohead), hook, F Mixolydian?, 9 s
- Row 22: House of Cards (Radiohead), phrase, Bb Aeolian?, 8 s. Silent: the PHRASE track is off
- Row 23: Lost In Yesterday (Tame Impala), verse, Db Ionian?, 15 s
- Row 24: Disarm (Smashing Pumpkins), phrase, G Aeolian?, 9 s. Silent: the PHRASE track is off
- Row 25: The Alligator (Shiner), chorus, Db major?, 19 s
- Row 26: Desert Island Disk (Radiohead), verse, Db major?, 21 s
- Row 27: It Might Be Time (Tame Impala), verse, Db major?, 28 s
- Row 28: Glimmer (Tame Impala), verse, Bb major?, 11 s
- Row 29: Let It Happen (Tame Impala), verse, Ab major?, 50 s
- Row 30: The Nurse Who Loved Me (A Perfect Circle), phrase, Db major?, 15 s. Silent: the PHRASE track is off
- Row 31: Desert Island Disk (Radiohead), verse, Db major?, 21 s
- Row 32: It Might Be Time (Tame Impala), verse, Gb major?, 21 s
- Row 33: Bringing Us Closer Together (Hooray For Earth), verse, Db major?, 21 s
- Row 34: Last Minute (Hooray For Earth), verse, B major?, 17 s
- Also fits, cleanest first: row 41 Lost In Yesterday verse; row 10 Finale verse; row 39 Lost In Yesterday verse; row 40 Gravity chorus; row 13 One More Hour verse; row 18 The Nurse Who Loved Me verse

### Vocals for any bed

- Row 35: Lost In Yesterday (Tame Impala), verse, Db Ionian?, 18 s
- Row 36: Gravity (A Perfect Circle), chorus, F Phrygian?, 14 s
- Row 37: House of Cards (Radiohead), hook, Bb Aeolian?, 10 s
- Row 38: Lost In Yesterday (Tame Impala), phrase, Bb minor?, 7 s. Silent: the PHRASE track is off
- Row 39: Lost In Yesterday (Tame Impala), verse, Eb minor / Db Ionian?, 47 s
- Row 40: Gravity (A Perfect Circle), chorus, Ab Mixolydian?, 38 s
- Row 41: Lost In Yesterday (Tame Impala), verse, Bb minor?, 41 s
- Row 42: Gravity (A Perfect Circle), chorus, Bb Aeolian?, 19 s
- Row 43: House of Cards (Radiohead), phrase, Bb Aeolian?, 8 s. Silent: the PHRASE track is off
- Row 44: Finale (Beach House), verse, Gb Lydian?, 26 s. Drums and bass only from here: the music part is a nearly silent clip
- Row 45: House of Cards (Radiohead), hook, Db Dorian / Db Aeolian?, 10 s
- Row 46: Is It True (Tame Impala), verse, Ab Mixolydian?, 24 s. Drums and bass only from here: the music part is a nearly silent clip
- Row 47: House of Cards (Radiohead), chorus, Ab Mixolydian?, 22 s. Loops
- Row 48: House of Cards (Radiohead), verse, Db Mixolydian?, 36 s
- Row 49: Finale (Beach House), verse, Eb Dorian?, 33 s
- Row 50: Gravity (A Perfect Circle), chorus, Bb Aeolian?, 42 s
- Row 51: Finale (Beach House), verse, Eb Dorian?, 36 s
- Row 52: House of Cards (Radiohead), chorus, C Dorian / C Aeolian?, 22 s
- Row 53: Is It True (Tame Impala), verse, Ab Mixolydian?, 14 s
- Row 54: House of Cards (Radiohead), chorus, F Mixolydian?, 22 s
- Row 55: House of Cards (Radiohead), chorus, Db Dorian / Db Aeolian?, 10 s
- Row 56: House of Cards (Radiohead), chorus, C Dorian / C Aeolian?, 22 s
- Row 57: House of Cards (Radiohead), hook, Db Dorian / Db Aeolian?, 10 s
- Row 58: House of Cards (Radiohead), hook, Db Dorian / Db Aeolian?, 10 s
- Row 59: House of Cards (Radiohead), chorus, C Dorian / C Aeolian?, 22 s
- Row 60: House of Cards (Radiohead), hook, Db Dorian / Db Aeolian?, 10 s

### Experimental

- Row 63: Through Me (Beach House), chorus, F Phrygian?, 64 s
- Row 64: High School Sweethearts (Melanie Martinez), chorus, Eb Dorian?, 57 s
- Row 65: High School Sweethearts (Melanie Martinez), verse, Eb Dorian?, 33 s
- Row 66: Through Me (Beach House), chorus, Bb Aeolian?, 35 s
- Row 67: Through Me (Beach House), verse, Db Ionian?, 19 s
- Row 68: High School Sweethearts (Melanie Martinez), verse, Eb Dorian?, 48 s
- Row 69: House of Cards (Radiohead), chorus, Ab Mixolydian?, 33 s. Loops. Row 69: comes back every 64 beats

## Ab set, 118.8 BPM

File: GT_Clean_Ab_keys_rU_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r13.als

### Row 1 bed: Gravity (A Perfect Circle), not in 4/4 (7-beat)

- Row 1: Disarm (Smashing Pumpkins), verse, Db major?, 21 s
- Row 2: Gravity (A Perfect Circle), verse, C Aeolian?, 17 s
- Row 3: Gravity (A Perfect Circle), hook, F Mixolydian / F Dorian?, 10 s
- Row 4: Through Me (Beach House), chorus, Ab Ionian?, 63 s
- Also fits, cleanest first: row 8 Lost In Yesterday verse; row 10 One More Year verse; row 38 Let It Happen verse; row 56 Let It Happen verse; row 21 Monster Love verse; row 15 Only You Know verse; row 57 Finale verse; row 35 One More Year verse; row 11 Somewhere Else verse; row 9 One More Hour verse; row 16 Lost In Yesterday verse; row 20 The Alligator chorus; row 34 Rooms And Gardens verse; row 37 Somewhere Else verse; row 48 Is It True verse; row 24 House of Cards phrase; row 5 Sunset verse; row 18 Lost In Yesterday phrase; row 44 Lost In Yesterday phrase; row 53 Sunset verse; row 29 Sunset verse; row 40 House of Cards hook; row 28 Is It True verse; row 58 Lost In Yesterday verse; row 55 Through Me chorus; row 6 The Politics of Driving verse; row 22 Let It Happen verse; row 47 Lost In Yesterday verse; row 49 Finale verse; row 19 The Nurse Who Loved Me phrase; row 13 It Might Be Time verse; row 31 House of Cards verse

### Row 5 bed: Glimmer (Tame Impala)

- Row 5: Sunset (Beach House), verse, Bb Mixolydian?, 10 s
- Row 6: The Politics of Driving (The Life and Times), verse, Bb Ionian?, 39 s
- Row 7: House of Cards (Radiohead), hook, F Mixolydian?, 9 s
- Row 8: Lost In Yesterday (Tame Impala), verse, G Phrygian?, 40 s
- Row 9: One More Hour (Tame Impala), verse, F Ionian?, 12 s
- Row 10: One More Year (Tame Impala), verse, Eb major?, 34 s
- Row 11: Somewhere Else (Hooray For Earth), verse, Eb major?, 38 s
- Row 12: Let It Happen (Tame Impala), verse, Bb major?, 49 s
- Row 13: It Might Be Time (Tame Impala), verse, Eb major?, 27 s
- Row 14: Somewhere Else (Hooray For Earth), verse, Db major?, 41 s
- Row 15: Only You Know (Beach House), verse, Db major?, 17 s
- Also fits, cleanest first: row 43 Gravity chorus; row 16 Lost In Yesterday verse; row 18 Lost In Yesterday phrase; row 44 Lost In Yesterday phrase; row 45 House of Cards chorus; row 53 Sunset verse; row 29 Sunset verse; row 21 Monster Love verse; row 19 The Nurse Who Loved Me phrase; row 31 House of Cards verse; row 20 The Alligator chorus; row 28 Is It True verse; row 55 Through Me chorus

### Row 16 bed: Cherub Rock (Smashing Pumpkins)

- Row 16: Lost In Yesterday (Tame Impala), verse, Eb Ionian?, 12 s
- Row 17: House of Cards (Radiohead), verse, F Mixolydian?, 9 s
- Row 18: Lost In Yesterday (Tame Impala), phrase, F minor / F Aeolian?, 7 s
- Row 19: The Nurse Who Loved Me (A Perfect Circle), phrase, Db major?, 15 s
- Row 20: The Alligator (Shiner), chorus, Eb major?, 19 s
- Row 21: Monster Love (Goldfrapp), verse, Bb Mixolydian?, 23 s
- Also fits, cleanest first: row 8 Lost In Yesterday verse; row 47 Lost In Yesterday verse; row 57 Finale verse; row 11 Somewhere Else verse; row 48 Is It True verse; row 5 Sunset verse; row 44 Lost In Yesterday phrase; row 29 Sunset verse; row 30 House of Cards verse; row 10 One More Year verse; row 13 It Might Be Time verse; row 55 Through Me chorus; row 58 Lost In Yesterday verse; row 12 Let It Happen verse; row 1 Disarm verse; row 14 Somewhere Else verse; row 31 House of Cards verse; row 28 Is It True verse

### Row 22 bed: Crimes (A Perfect Circle)

- Row 22: Let It Happen (Tame Impala), verse, C Aeolian?, 24 s
- Row 23: House of Cards (Radiohead), hook, C Dorian / C Aeolian?, 10 s
- Row 24: House of Cards (Radiohead), phrase, F Mixolydian?, 9 s
- Row 25: Through Me (Beach House), verse, C Phrygian?, 27 s
- Also fits, cleanest first: row 12 Let It Happen verse; row 57 Finale verse; row 16 Lost In Yesterday verse; row 20 The Alligator chorus; row 32 Convict verse; row 3 Gravity hook; row 18 Lost In Yesterday phrase; row 44 Lost In Yesterday phrase; row 26 Nude verse; row 8 Lost In Yesterday verse; row 58 Lost In Yesterday verse; row 13 It Might Be Time verse; row 21 Monster Love verse; row 36 A Place In Line verse; row 47 Lost In Yesterday verse; row 10 One More Year verse; row 43 Gravity chorus; row 28 Is It True verse; row 61 Lost In Yesterday verse; row 9 One More Hour verse; row 31 House of Cards verse; row 49 Finale verse; row 37 Somewhere Else verse

### Row 26 bed: Blue (A Perfect Circle)

- Row 26: Nude (Radiohead), verse, Eb major?, 17 s
- Row 27: Disarm (Smashing Pumpkins), phrase, A Aeolian?, 9 s
- Row 28: Is It True (Tame Impala), verse, Bb major?, 57 s
- Also fits, cleanest first: row 12 Let It Happen verse; row 38 Let It Happen verse; row 11 Somewhere Else verse; row 9 One More Hour verse; row 16 Lost In Yesterday verse; row 23 House of Cards hook; row 58 Lost In Yesterday verse; row 22 Let It Happen verse; row 56 Let It Happen verse; row 21 Monster Love verse; row 19 The Nurse Who Loved Me phrase; row 10 One More Year verse; row 8 Lost In Yesterday verse; row 43 Gravity chorus; row 61 Lost In Yesterday verse; row 13 It Might Be Time verse; row 31 House of Cards verse; row 20 The Alligator chorus; row 32 Convict verse; row 50 Gravity chorus

### Row 29 bed: The Outsider (A Perfect Circle)

- Row 29: Sunset (Beach House), verse, Eb Ionian?, 10 s
- Row 30: House of Cards (Radiohead), verse, Eb Mixolydian?, 11 s
- Row 31: House of Cards (Radiohead), verse, Eb Mixolydian?, 12 s
- Row 32: Convict (The Appleseed Cast), verse, Eb major?, 17 s
- Row 33: Glass Eyes (Radiohead), chorus, Eb major?, 12 s
- Row 34: Rooms And Gardens (The Appleseed Cast), verse, D major?, 21 s
- Row 35: One More Year (Tame Impala), verse, B major?, 21 s
- Row 36: A Place In Line (The Appleseed Cast), verse, Bb major?, 22 s
- Row 37: Somewhere Else (Hooray For Earth), verse, C major?, 13 s
- Also fits, cleanest first: row 16 Lost In Yesterday verse; row 39 Gravity chorus; row 24 House of Cards phrase; row 18 Lost In Yesterday phrase; row 44 Lost In Yesterday phrase; row 10 One More Year verse; row 8 Lost In Yesterday verse; row 28 Is It True verse; row 19 The Nurse Who Loved Me phrase; row 43 Gravity chorus; row 58 Lost In Yesterday verse; row 9 One More Hour verse; row 13 It Might Be Time verse

### Row 54 bed: Crimes (A Perfect Circle, other section, no drums)

- Row 55: Through Me (Beach House), chorus, F Aeolian?, 35 s
- Also fits, cleanest first: row 8 Lost In Yesterday verse; row 50 Gravity chorus; row 12 Let It Happen verse; row 14 Somewhere Else verse; row 15 Only You Know verse; row 57 Finale verse; row 19 The Nurse Who Loved Me phrase; row 43 Gravity chorus; row 25 Through Me verse; row 9 One More Hour verse; row 16 Lost In Yesterday verse; row 31 House of Cards verse; row 34 Rooms And Gardens verse; row 48 Is It True verse; row 24 House of Cards phrase; row 5 Sunset verse; row 18 Lost In Yesterday phrase; row 44 Lost In Yesterday phrase; row 45 House of Cards chorus; row 53 Sunset verse; row 29 Sunset verse; row 41 Only You Know phrase; row 30 House of Cards verse; row 23 House of Cards hook; row 40 House of Cards hook; row 4 Through Me chorus; row 49 Finale verse; row 10 One More Year verse; row 38 Let It Happen verse; row 56 Let It Happen verse; row 1 Disarm verse; row 28 Is It True verse; row 42 It Might Be Time verse; row 32 Convict verse; row 47 Lost In Yesterday verse; row 2 Gravity verse; row 37 Somewhere Else verse; row 58 Lost In Yesterday verse; row 61 Lost In Yesterday verse

### Vocals for any bed

- Row 38: Let It Happen (Tame Impala), verse, F Aeolian?, 25 s
- Row 39: Gravity (A Perfect Circle), chorus, F Aeolian / G Phrygian?, 14 s
- Row 40: House of Cards (Radiohead), hook, Bb Dorian / Bb Aeolian?, 10 s
- Row 41: Only You Know (Beach House), phrase, C Phrygian?, 10 s
- Row 42: It Might Be Time (Tame Impala), verse, Eb Mixolydian?, 31 s
- Row 43: Gravity (A Perfect Circle), chorus, C Phrygian / C Aeolian?, 19 s
- Row 44: Lost In Yesterday (Tame Impala), phrase, F minor / F Aeolian?, 7 s
- Row 45: House of Cards (Radiohead), chorus, F Dorian / F Aeolian?, 21 s
- Row 47: Lost In Yesterday (Tame Impala), verse, F minor / Bb Dorian?, 33 s
- Row 48: Is It True (Tame Impala), verse, Eb Mixolydian?, 14 s
- Row 49: Finale (Beach House), verse, Bb Dorian?, 39 s
- Row 50: Gravity (A Perfect Circle), chorus, F Aeolian?, 41 s
- Row 51: Sunset (Beach House), verse, Ab Ionian?, 11 s
- Row 53: Sunset (Beach House), verse, Eb Mixolydian?, 10 s
- Row 56: Let It Happen (Tame Impala), verse, F Aeolian?, 24 s
- Row 57: Finale (Beach House), verse, Db Ionian?, 18 s
- Row 58: Lost In Yesterday (Tame Impala), verse, Bb Dorian / G Phrygian?, 39 s
- Row 59: Sunset (Beach House), verse, Eb Mixolydian?, 12 s
- Row 61: Lost In Yesterday (Tame Impala), verse, Ab Dorian / F Phrygian?, 39 s

### Experimental

- Row 63: Masquerade (Beach House), hook, Ab Ionian / G Phrygian?, 10 s
- Row 64: The Noose (A Perfect Circle), verse, F Aeolian / Bb minor?, 32 s
- Row 64: A Chorus of Crickets (The Life and Times), hook, Eb Mixolydian / G Phrygian?, 11 s
- Row 64: The Lucid Dream (The Life and Times), phrase, F Aeolian / G Aeolian?, 8 s
- Row 65: Breathe Deeper (Tame Impala), verse, Eb Mixolydian / Eb Ionian?, 9 s
- Row 65: Quiet (Smashing Pumpkins), hook, C Phrygian?, 8 s
- Row 67: Shift Your Gaze (The Life and Times), chorus, C Phrygian?, 39 s
- Row 69: Tomorrow's Dust (Tame Impala), verse, Eb Mixolydian?, 36 s
- Row 70: Finale (Beach House), verse, Db Ionian?, 18 s. Row 70: with the Gravity bed, looping cleanly every 28 beats

## Eb set, 80.0 BPM

File: GT_Clean_Eb_keys_rT_stretchfix_fix2_rescue_keyfix_fix4_fix6_onevox_r10.als

### Row 1 bed: New Romance (Beach House)


### Row 2 bed: Today (Smashing Pumpkins)

- Row 3: Some People (Goldfrapp), verse, Ab Ionian?, 19 s
- Row 4: Some People (Goldfrapp), phrase, C Ionian?, 8 s
- Row 5: Instant Destiny (Tame Impala), verse, Bb Ionian?, 52 s
- Row 6: New Romance (Beach House), verse, B Mixolydian?, 20 s
- Row 7: On Track (Tame Impala), chorus, C Aeolian?, 82 s
- Row 8: A Chorus of Crickets (The Life and Times), hook, E Dorian?, 8 s
- Row 9: On Track (Tame Impala), chorus, Eb major?, 63 s
- Row 10: Faust Arp (Radiohead), verse, G major?, 17 s
- Row 11: Ful Stop (Radiohead), phrase, Eb major?, 12 s
- Row 12: Identikit (Radiohead), verse, Bb major?, 111 s
- Row 13: Cherub Rock (Smashing Pumpkins), verse, C major?, 20 s
- Row 14: Ful Stop (Radiohead), phrase, E major?, 10 s
- Row 15: The Numbers (Radiohead), verse, Db major?, 25 s
- Row 16: Reaction (The Appleseed Cast), verse, Ab major?, 19 s
- Row 17: 30 Degrees 3 AM (The Appleseed Cast), chorus, Bb major?, 10 s
- Also fits, cleanest first: row 22 Bodysnatchers verse; row 40 Old Souls phrase; row 21 Faust Arp verse; row 24 On Track verse; row 23 The Outsider verse; row 39 Posthumous Forgiveness verse; row 62 Posthumous Forgiveness verse; row 43 New Romance verse

### Row 18 bed: Dull Knives (The Life and Times)

- Row 18: Bodysnatchers (Radiohead), phrase, D Dorian?, 8 s
- Row 19: Hummer (Smashing Pumpkins), chorus, Eb Mixolydian?, 10 s
- Row 20: Old Souls (The Life and Times), phrase, F Phrygian / F Aeolian?, 8 s
- Row 21: Faust Arp (Radiohead), verse, F major?, 28 s
- Row 22: Bodysnatchers (Radiohead), verse, F major?, 28 s
- Row 23: The Outsider (A Perfect Circle), verse, Ab major?, 33 s
- Row 24: On Track (Tame Impala), verse, Eb major?, 34 s
- Also fits, cleanest first: row 53 Shift Your Gaze chorus; row 11 Ful Stop phrase; row 57 Cologne Cerrone Houdini chorus; row 48 Cologne Cerrone Houdini chorus; row 38 Weird Fishes / Arpeggi verse; row 4 Some People phrase; row 47 Hummer hook; row 5 Instant Destiny verse; row 41 Posthumous Forgiveness verse; row 51 New Romance verse; row 15 The Numbers verse; row 16 Reaction verse; row 49 Shift Your Gaze chorus; row 58 Shift Your Gaze chorus; row 12 Identikit verse; row 9 On Track chorus; row 17 30 Degrees 3 AM chorus; row 46 Instant Destiny chorus; row 7 On Track chorus

### Row 25 bed: Charlotte St. (The Life and Times)

- Row 25: Posthumous Forgiveness (Tame Impala), verse, Eb Phrygian?, 10 s
- Row 26: Tragic Boogie (The Life and Times), verse, Eb Ionian?, 13 s
- Row 27: Bodysnatchers (Radiohead), phrase, C Dorian?, 9 s
- Row 28: Today (Smashing Pumpkins), verse, Db Aeolian?, 28 s
- Row 29: Over and Over (Beach House), verse, Bb Phrygian?, 37 s
- Row 30: The Numbers (Radiohead), verse, Ab major?, 14 s
- Row 31: Weird Fishes / Arpeggi (Radiohead), chorus, Db major?, 22 s
- Row 32: The Numbers (Radiohead), chorus, A major?, 16 s
- Row 33: Weird Fishes / Arpeggi (Radiohead), chorus, Db major?, 35 s
- Also fits, cleanest first: row 3 Some People verse; row 14 Ful Stop phrase; row 4 Some People phrase; row 40 Old Souls phrase; row 9 On Track chorus; row 52 Running Redlights verse; row 54 Tragic Boogie verse; row 10 Faust Arp verse; row 53 Shift Your Gaze chorus; row 11 Ful Stop phrase; row 16 Reaction verse; row 17 30 Degrees 3 AM chorus

### Row 34 bed: Shift Your Gaze (The Life and Times)

- Row 34: Shift Your Gaze (The Life and Times), verse, C Mixolydian?, 10 s
- Row 35: Shift Your Gaze (The Life and Times), verse, G Ionian?, 10 s
- Row 36: Old Souls (The Life and Times), phrase, Ab Lydian?, 8 s
- Row 37: Cherub Rock (Smashing Pumpkins), verse, Ab major?, 32 s
- Also fits, cleanest first: row 22 Bodysnatchers verse; row 31 Weird Fishes / Arpeggi chorus; row 4 Some People phrase; row 18 Bodysnatchers phrase; row 40 Old Souls phrase; row 5 Instant Destiny verse; row 10 Faust Arp verse; row 43 New Romance verse; row 3 Some People verse; row 52 Running Redlights verse; row 21 Faust Arp verse; row 13 Cherub Rock verse; row 11 Ful Stop phrase; row 30 The Numbers verse; row 9 On Track chorus; row 12 Identikit verse; row 17 30 Degrees 3 AM chorus

### Vocals for any bed

- Row 38: Weird Fishes / Arpeggi (Radiohead), verse, F Aeolian?, 14 s
- Row 39: Posthumous Forgiveness (Tame Impala), verse, G Phrygian?, 64 s
- Row 40: Old Souls (The Life and Times), phrase, C Aeolian?, 8 s
- Row 41: Posthumous Forgiveness (Tame Impala), verse, C Aeolian / G Aeolian?, 74 s
- Row 42: Shift Your Gaze (The Life and Times), chorus, G Phrygian?, 29 s
- Row 43: New Romance (Beach House), verse, Bb Ionian?, 24 s
- Row 44: A Chorus of Crickets (The Life and Times), hook, Eb Mixolydian / G Phrygian?, 16 s
- Row 45: Old Souls (The Life and Times), phrase, C Aeolian?, 8 s
- Row 46: Instant Destiny (Tame Impala), chorus, G Phrygian?, 70 s
- Row 47: Hummer (Smashing Pumpkins), hook, Bb Mixolydian?, 10 s
- Row 48: Cologne Cerrone Houdini (Goldfrapp), chorus, Db Mixolydian?, 23 s
- Row 49: Shift Your Gaze (The Life and Times), chorus, C Phrygian?, 29 s
- Row 50: Posthumous Forgiveness (Tame Impala), verse, Ab Lydian?, 51 s
- Row 51: New Romance (Beach House), verse, Bb Mixolydian?, 44 s
- Row 52: Running Redlights (The Life and Times), verse, C Aeolian?, 50 s
- Row 53: Shift Your Gaze (The Life and Times), chorus, C Phrygian?, 29 s
- Row 54: Tragic Boogie (The Life and Times), verse, Ab Dorian?, 40 s
- Row 56: Charlotte St. (The Life and Times), verse, Ab Ionian?, 28 s
- Row 57: Cologne Cerrone Houdini (Goldfrapp), chorus, Db Mixolydian?, 23 s
- Row 58: Shift Your Gaze (The Life and Times), chorus, C Phrygian?, 29 s
- Row 62: Posthumous Forgiveness (Tame Impala), verse, G Phrygian?, 64 s

### Experimental

- Row 64: Gravity (A Perfect Circle), hook, Bb Aeolian / C Aeolian?, 10 s
- Row 65: Through Me (Beach House), chorus, G Phrygian?, 46 s
- Row 65: Gravity (A Perfect Circle), hook, C Aeolian?, 14 s
- Row 66: House of Cards (Radiohead), hook, C Dorian / C Aeolian?, 14 s
- Row 66: Sunset (Beach House), phrase, Eb Ionian?, 7 s
- Row 67: House of Cards (Radiohead), chorus, Bb Mixolydian?, 32 s
- Row 68: Let It Happen (Tame Impala), verse, C Aeolian?, 18 s
- Row 69: Gravity (A Perfect Circle), chorus, C Aeolian?, 31 s
- Row 70: Through Me (Beach House), chorus, Eb Ionian?, 26 s
- Row 71: Tomorrow's Dust (Tame Impala), verse, Db Lydian?, 54 s
- Row 73: ESP (Beach House), verse, F Dorian?, 26 s
- Row 74: Finale (Beach House), verse, F Dorian?, 29 s
- Row 75: Posthumous Forgiveness (Tame Impala), verse, G Phrygian?, 64 s

## Bb set, 165.0 BPM

File: GT_Clean_Bb_keys_rT_stretchfix_fix2_rescue_keyfix_fix5_fix7_fix8_onevox_r14.als

### Row 1 bed: Coat of Arms (The Life and Times)

- Row 1: Shift Your Gaze (The Life and Times), verse, Bb Mixolydian?, 10 s
- Row 2: Shift Your Gaze (The Life and Times), verse, F Ionian?, 10 s
- Row 3: Some People (Goldfrapp), phrase, D Ionian?, 8 s
- Row 4: New Romance (Beach House), verse, F Ionian?, 19 s
- Row 5: Hummer (Smashing Pumpkins), phrase, G Ionian?, 9 s
- Row 6: All I Need (Radiohead), phrase, D Aeolian?, 10 s
- Row 7: Charlotte St. (The Life and Times), verse, G Ionian?, 28 s
- Row 8: Cologne Cerrone Houdini (Goldfrapp), chorus, D Mixolydian?, 23 s
- Row 9: Cherub Rock (Smashing Pumpkins), chorus, Gb Phrygian?, 18 s
- Row 10: Some People (Goldfrapp), phrase, C Ionian?, 9 s
- Row 11: Rocket (Smashing Pumpkins), verse, C major?, 16 s
- Row 12: Tragic Boogie (The Life and Times), verse, C major?, 14 s
- Row 13: DEATH (Melanie Martinez), verse, G major?, 15 s
- Row 14: Jigsaw Falling Into Place (Radiohead), verse, Bb major?, 54 s
- Row 15: Cathedral Rings (The Appleseed Cast), chorus, Bb major?, 8 s
- Row 16: Secret (The Appleseed Cast), phrase, Bb major?, 9 s
- Row 17: Dreams Tonite (Alvvays), phrase, Eb major?, 12 s
- Row 18: A Tree For Trials (The Appleseed Cast), phrase, B major?, 11 s
- Row 19: Reaction (The Appleseed Cast), phrase, F major?, 8 s
- Row 20: Dreams Tonite (Alvvays), verse, Bb major?, 18 s
- Row 21: Cathedral Rings (The Appleseed Cast), phrase, Bb major?, 11 s
- Row 22: Dreams Tonite (Alvvays), phrase, Eb major?, 6 s
- Row 23: Cathedral Rings (The Appleseed Cast), phrase, Eb major?, 7 s
- Row 24: Dreams Tonite (Alvvays), phrase, Eb major?, 12 s
- Row 25: Secret (The Appleseed Cast), verse, F major?, 25 s
- Row 26: Instant Destiny (Tame Impala), verse, C Ionian?, 50 s
- Row 27: Secret (The Appleseed Cast), chorus, G major?, 20 s

### Row 28 bed: Instant Destiny (Tame Impala)

- Row 28: Today (Smashing Pumpkins), verse, C Aeolian?, 28 s
- Row 29: Hummer (Smashing Pumpkins), hook, Db Mixolydian?, 9 s
- Row 30: Hummer (Smashing Pumpkins), phrase, Eb Mixolydian?, 7 s
- Row 31: A Chorus of Crickets (The Life and Times), phrase, F Dorian?, 10 s
- Row 32: Old Souls (The Life and Times), phrase, Gb Lydian?, 7 s
- Row 33: Runaway (Beach House), chorus, Bb Ionian?, 23 s
- Row 34: On Track (Tame Impala), verse, Bb major?, 12 s
- Also fits, cleanest first: row 61 Hummer phrase; row 77 Posthumous Forgiveness verse; row 5 Hummer phrase; row 48 And Nothing Less phrase; row 67 30 Degrees 3 AM chorus; row 24 Dreams Tonite phrase; row 17 Dreams Tonite phrase; row 39 Blue verse; row 80 A Chorus of Crickets chorus; row 45 Blue verse; row 11 Rocket verse; row 16 Secret phrase; row 47 Fishing The Sky verse; row 78 Some People verse

### Row 35 bed: Posthumous Forgiveness (Tame Impala)

- Row 35: Bodysnatchers (Radiohead), phrase, D Dorian?, 9 s
- Row 36: Shift Your Gaze (The Life and Times), chorus, D Phrygian?, 28 s
- Row 37: Some People (Goldfrapp), phrase, C Ionian?, 8 s
- Row 38: Over and Over (Beach House), hook, B Lydian?, 7 s
- Row 39: Blue (A Perfect Circle), verse, F major?, 57 s
- Row 40: Videotape (Radiohead), verse, F major?, 15 s
- Row 41: Jigsaw Falling Into Place (Radiohead), verse, Db major?, 49 s
- Row 42: The Numbers (Radiohead), verse, B major?, 23 s
- Row 43: Thrill Ride (The Life and Times), verse, Eb major?, 16 s
- Row 44: All I Need (Radiohead), phrase, A major?, 10 s
- Row 45: Blue (A Perfect Circle), verse, Ab major?, 47 s
- Row 46: Over and Over (Beach House), chorus, B major?, 7 s
- Row 47: Fishing The Sky (The Appleseed Cast), verse, Bb major?, 52 s
- Row 48: And Nothing Less (The Appleseed Cast), phrase, Bb major?, 11 s
- Row 49: Mile Marker (The Appleseed Cast), phrase, A major?, 9 s
- Row 50: 30 Degrees 3 AM (The Appleseed Cast), chorus, C major?, 9 s
- Row 51: A Tree For Trials (The Appleseed Cast), phrase, C major?, 9 s
- Row 52: Dreams Tonite (Alvvays), phrase, F major?, 9 s
- Also fits, cleanest first: row 18 A Tree For Trials phrase; row 15 Cathedral Rings chorus; row 21 Cathedral Rings phrase; row 16 Secret phrase

### Row 53 bed: New Romance (Beach House)

- Row 53: Shift Your Gaze (The Life and Times), chorus, D Phrygian?, 10 s
- Row 54: Hummer (Smashing Pumpkins), chorus, Eb Mixolydian?, 10 s
- Row 55: Hummer (Smashing Pumpkins), phrase, Eb Mixolydian?, 9 s
- Row 56: Old Souls (The Life and Times), verse, Ab Lydian?, 19 s
- Row 57: Posthumous Forgiveness (Tame Impala), verse, C Phrygian?, 71 s
- Row 58: Coda (The Life and Times), phrase, F Dorian?, 9 s
- Row 59: Over and Over (Beach House), chorus, Db Lydian?, 22 s
- Row 60: Posthumous Forgiveness (Tame Impala), verse, G Phrygian?, 62 s
- Row 61: Hummer (Smashing Pumpkins), phrase, Ab major?, 7 s
- Row 62: On Track (Tame Impala), chorus, C major?, 61 s
- Row 63: The Outsider (A Perfect Circle), verse, Bb major?, 39 s
- Row 64: Videotape (Radiohead), verse, F major?, 15 s
- Row 65: Blue (A Perfect Circle), chorus, Ab major?, 26 s
- Row 66: Over and Over (Beach House), verse, Db Lydian?, 11 s
- Row 67: 30 Degrees 3 AM (The Appleseed Cast), chorus, Eb major?, 6 s
- Row 68: The Numbers (Radiohead), verse, Eb major?, 27 s
- Also fits, cleanest first: row 20 Dreams Tonite verse; row 5 Hummer phrase; row 37 Some People phrase; row 22 Dreams Tonite phrase; row 29 Hummer hook; row 71 Hummer hook; row 19 Reaction phrase; row 17 Dreams Tonite phrase; row 15 Cathedral Rings chorus; row 23 Cathedral Rings phrase

### Row 69 bed: Coat of Arms (The Life and Times)

- Row 70: Instant Destiny (Tame Impala), verse, C Ionian?, 32 s
- Row 71: Hummer (Smashing Pumpkins), hook, Bb Mixolydian?, 10 s
- Row 72: Cherub Rock (Smashing Pumpkins), verse, Bb major?, 28 s
- Row 73: Bodysnatchers (Radiohead), verse, F major?, 27 s
- Row 74: Rocket (Smashing Pumpkins), verse, F major?, 29 s
- Row 75: Hummer (Smashing Pumpkins), verse, D major?, 25 s
- Row 76: Hummer (Smashing Pumpkins), phrase, G major?, 12 s
- Also fits, cleanest first: row 15 Cathedral Rings chorus; row 12 Tragic Boogie verse; row 82 A Chorus of Crickets chorus; row 61 Hummer phrase; row 77 Posthumous Forgiveness verse; row 5 Hummer phrase; row 52 Dreams Tonite phrase; row 43 Thrill Ride verse; row 54 Hummer chorus; row 19 Reaction phrase; row 6 All I Need phrase; row 14 Jigsaw Falling Into Place verse; row 78 Some People verse; row 39 Blue verse; row 24 Dreams Tonite phrase; row 18 A Tree For Trials phrase; row 62 On Track chorus; row 50 30 Degrees 3 AM chorus; row 20 Dreams Tonite verse; row 11 Rocket verse; row 16 Secret phrase

### Row 77 bed: Instant Destiny (Tame Impala)

- Row 77: Posthumous Forgiveness (Tame Impala), verse, D Phrygian?, 9 s
- Row 78: Some People (Goldfrapp), verse, Bb Ionian?, 18 s
- Row 79: A Chorus of Crickets (The Life and Times), hook, G Dorian?, 7 s
- Row 80: A Chorus of Crickets (The Life and Times), chorus, Eb Mixolydian / G Phrygian?, 16 s
- Also fits, cleanest first: row 92 New Romance verse; row 40 Videotape verse; row 37 Some People phrase; row 34 On Track verse; row 43 Thrill Ride verse; row 53 Shift Your Gaze chorus; row 55 Hummer phrase; row 31 A Chorus of Crickets phrase; row 48 And Nothing Less phrase; row 86 Old Souls phrase; row 73 Bodysnatchers verse; row 14 Jigsaw Falling Into Place verse; row 20 Dreams Tonite verse; row 47 Fishing The Sky verse; row 72 Cherub Rock verse; row 39 Blue verse; row 18 A Tree For Trials phrase; row 76 Hummer phrase; row 23 Cathedral Rings phrase; row 75 Hummer verse; row 11 Rocket verse

### Row 99 bed: The Lucid Dream (The Life and Times), 131.9 BPM, not in 4/4 (12-beat?)

- Row 99: ESP (Beach House), verse, D Phrygian?, 20 s
- Row 100: Nude (Radiohead), verse, C major?, 15 s
- Row 101: The Lucid Dream (The Life and Times), phrase, F Lydian?, 7 s
- Row 102: Through Me (Beach House), chorus, F Aeolian?, 31 s
- Row 103: The Nurse Who Loved Me (A Perfect Circle), verse, G Aeolian?, 15 s
- Row 104: Gravity (A Perfect Circle), chorus, F Aeolian / G Aeolian?, 13 s
- Row 105: One More Hour (Tame Impala), verse, F Ionian?, 11 s
- Row 106: High School Sweethearts (Melanie Martinez), verse, F Dorian?, 42 s
- Row 107: Disarm (Smashing Pumpkins), phrase, B Aeolian?, 8 s
- Row 108: Through Me (Beach House), chorus, F Aeolian?, 31 s
- Row 109: Gravity (A Perfect Circle), chorus, F Aeolian?, 13 s
- Row 110: Gravity (A Perfect Circle), chorus, G Phrygian?, 13 s
- Row 111: So Far So (Shiner), phrase, G major?, 13 s
- Row 112: Airs (Hooray For Earth), phrase, Db major?, 11 s
- Row 113: Somewhere Else (Hooray For Earth), verse, F major?, 34 s
- Row 114: The Nurse Who Loved Me (A Perfect Circle), phrase, Eb major?, 14 s
- Row 115: One More Hour (Tame Impala), phrase, Eb major?, 12 s
- Row 116: True Love Waits (Radiohead), phrase, Bb major?, 7 s
- Row 117: One More Hour (Tame Impala), phrase, Bb major?, 14 s
- Row 118: Great Lake Derelict (The Appleseed Cast), phrase, Bb major?, 14 s
- Row 119: Signal (The Appleseed Cast), phrase, Db major?, 14 s
- Row 120: The Plague (HADES), phrase, F major?, 15 s
- Row 121: On Reflection (The Appleseed Cast), phrase, F major?, 11 s
- Row 122: The Wretched (Nine Inch Nails), phrase, F major?, 11 s
- Row 123: The Plague (HADES), verse, Db major?, 53 s

### Vocals for any bed

- Row 81: Instant Destiny (Tame Impala), verse, Bb Ionian?, 32 s
- Row 82: A Chorus of Crickets (The Life and Times), chorus, Bb Mixolydian / D Phrygian?, 16 s
- Row 83: Over and Over (Beach House), hook, Eb Lydian?, 7 s
- Row 84: Weird Fishes / Arpeggi (Radiohead), phrase, Bb Ionian?, 8 s
- Row 85: Weird Fishes / Arpeggi (Radiohead), verse, F Mixolydian?, 20 s
- Row 86: Old Souls (The Life and Times), phrase, G Aeolian?, 7 s
- Row 87: Weird Fishes / Arpeggi (Radiohead), verse, Bb Ionian / A Phrygian?, 14 s
- Row 88: Shift Your Gaze (The Life and Times), verse, Bb Ionian?, 10 s
- Row 89: New Romance (Beach House), verse, Bb Ionian?, 19 s
- Row 92: New Romance (Beach House), verse, Eb major / F Mixolydian?, 24 s
- Row 97: Over and Over (Beach House), verse, D Phrygian?, 36 s
- Row 98: New Romance (Beach House), verse, Eb Ionian?, 19 s

### Experimental

- Row 125: Gravity (A Perfect Circle), chorus, F Aeolian / G Aeolian?, 10 s
- Row 125: Gravity (A Perfect Circle), hook, C Mixolydian / C Dorian?, 7 s
- Row 126: The Noose (A Perfect Circle), verse, G Aeolian / C minor?, 23 s
- Row 126: The Lucid Dream (The Life and Times), phrase, G Aeolian?, 6 s
- Row 127: Let It Happen (Tame Impala), verse, G Aeolian?, 18 s
- Row 128: Gravity (A Perfect Circle), chorus, G Phrygian / G Aeolian?, 14 s
- Row 129: Through Me (Beach House), chorus, D Phrygian?, 45 s
- Row 130: Through Me (Beach House), chorus, G Aeolian?, 25 s
- Row 131: Masquerade (Beach House), chorus, Bb Ionian / A Phrygian?, 15 s
- Row 132: Borderline (Tame Impala), verse, F Mixolydian?, 47 s
- Row 132: House of Cards (Radiohead), chorus, G Dorian / G Aeolian?, 14 s
- Row 133: Let It Happen (Tame Impala), verse, G Aeolian?, 17 s
- Row 134: The Noose (A Perfect Circle), verse, Bb Ionian?, 20 s
- Row 135: The Noose (A Perfect Circle), verse, G Phrygian / G Aeolian?, 36 s
- Row 136: Runaway (Beach House), verse, Bb Ionian?, 23 s
- Row 137: Through Me (Beach House), verse, D Phrygian?, 20 s
- Row 138: The Lucid Dream (The Life and Times), phrase, F Lydian?, 7 s. Row 138: with the The Lucid Dream bed, looping cleanly every 24 beats

## F set, 87.2 BPM

File: GT_Clean_F_keys_rS_stretchfix_fix2_rescue_keyfix_fix5_fix6_fix8_onevox_r14.als

### Row 1 bed: Thrill Ride (The Life and Times)

- Row 1: Over and Over (Beach House), verse, C Lydian?, 10 s
- Row 2: Hummer (Smashing Pumpkins), hook, C Mixolydian?, 9 s
- Row 3: Some People (Goldfrapp), phrase, B Ionian?, 8 s
- Row 4: DEATH (Melanie Martinez), verse, C major?, 37 s
- Also fits, cleanest first: row 18 Jigsaw Falling Into Place verse; row 12 Some People verse; row 36 Mea Culpa verse; row 50 Coda verse; row 9 Some People phrase; row 11 Some People phrase; row 24 Bodysnatchers phrase; row 51 Masquerade hook; row 8 All I Need verse; row 25 All I Need phrase; row 33 Hummer phrase; row 41 Masquerade hook; row 47 Masquerade hook; row 49 Masquerade hook; row 54 Masquerade hook; row 59 Masquerade chorus; row 10 All I Need phrase; row 42 Coda phrase; row 19 Instant Destiny verse; row 20 Blue verse; row 17 DEATH verse; row 13 DEATH verse; row 43 Over and Over verse; row 53 Over and Over verse; row 58 New Romance verse; row 15 Blue verse; row 29 On Track chorus; row 28 Instant Destiny verse; row 61 Runaway verse; row 21 Daydreaming verse; row 45 New Romance verse; row 40 Instant Destiny chorus; row 14 Daydreaming verse

### Row 5 bed: Mea Culpa (The Life and Times)

- Row 5: A Chorus of Crickets (The Life and Times), chorus, F Mixolydian / A Phrygian?, 15 s
- Row 6: Hummer (Smashing Pumpkins), chorus, Eb Mixolydian?, 10 s
- Row 7: Hummer (Smashing Pumpkins), phrase, D Mixolydian?, 7 s
- Also fits, cleanest first: row 4 DEATH verse; row 43 Over and Over verse; row 53 Over and Over verse; row 45 New Romance verse; row 50 Coda verse; row 9 Some People phrase; row 11 Some People phrase; row 31 A Chorus of Crickets hook; row 8 All I Need verse; row 25 All I Need phrase; row 10 All I Need phrase; row 19 Instant Destiny verse; row 13 DEATH verse; row 17 DEATH verse; row 16 Rocket verse; row 18 Jigsaw Falling Into Place verse; row 39 New Romance verse; row 15 Blue verse; row 32 Coda verse; row 29 On Track chorus; row 40 Instant Destiny chorus; row 20 Blue verse; row 28 Instant Destiny verse

### Row 8 bed: Tragic Boogie (The Life and Times)

- Row 8: All I Need (Radiohead), verse, D Aeolian?, 10 s
- Row 9: Some People (Goldfrapp), phrase, C Ionian?, 8 s
- Row 10: All I Need (Radiohead), phrase, D Aeolian?, 10 s
- Also fits, cleanest first: row 19 Instant Destiny verse; row 18 Jigsaw Falling Into Place verse; row 58 New Romance verse; row 16 Rocket verse; row 55 All I Need verse; row 60 All I Need verse; row 39 New Romance verse; row 45 New Romance verse; row 36 Mea Culpa verse; row 50 Coda verse; row 5 A Chorus of Crickets chorus; row 11 Some People phrase; row 31 A Chorus of Crickets hook; row 51 Masquerade hook; row 2 Hummer hook; row 6 Hummer chorus; row 7 Hummer phrase; row 52 Masquerade phrase; row 42 Coda phrase; row 17 DEATH verse; row 4 DEATH verse; row 13 DEATH verse; row 29 On Track chorus; row 28 Instant Destiny verse; row 20 Blue verse; row 40 Instant Destiny chorus; row 15 Blue verse; row 22 Runaway chorus; row 46 Runaway chorus; row 61 Runaway verse; row 21 Daydreaming verse; row 14 Daydreaming verse; row 56 Runaway chorus; row 43 Over and Over verse; row 53 Over and Over verse; row 1 Over and Over verse; row 57 Runaway chorus

### Row 11 bed: Bodysnatchers (Radiohead)

- Row 11: Some People (Goldfrapp), phrase, D Ionian?, 8 s
- Row 12: Some People (Goldfrapp), verse, A Ionian?, 17 s
- Row 13: DEATH (Melanie Martinez), verse, C major?, 67 s
- Row 14: Daydreaming (Radiohead), verse, G major?, 19 s
- Row 15: Blue (A Perfect Circle), verse, G major?, 54 s
- Row 16: Rocket (Smashing Pumpkins), verse, F major?, 28 s
- Row 17: DEATH (Melanie Martinez), verse, C major?, 110 s
- Row 18: Jigsaw Falling Into Place (Radiohead), verse, Bb major?, 51 s
- Row 19: Instant Destiny (Tame Impala), verse, C Ionian?, 47 s
- Row 20: Blue (A Perfect Circle), verse, F major?, 45 s
- Row 21: Daydreaming (Radiohead), verse, C major?, 19 s
- Row 22: Runaway (Beach House), chorus, Bb major?, 32 s
- Also fits, cleanest first: row 39 New Romance verse; row 46 Runaway chorus; row 56 Runaway chorus; row 57 Runaway chorus; row 9 Some People phrase; row 2 Hummer hook; row 7 Hummer phrase; row 4 DEATH verse; row 43 Over and Over verse; row 53 Over and Over verse; row 36 Mea Culpa verse

### Row 23 bed: Coda (The Life and Times)

- Row 23: Coda (The Life and Times), phrase, Eb Ionian?, 10 s
- Row 24: Bodysnatchers (Radiohead), phrase, C Dorian?, 7 s
- Row 25: All I Need (Radiohead), phrase, D Aeolian?, 9 s
- Row 26: Mile Marker (The Appleseed Cast), verse, Ab major?, 19 s
- Row 27: On Track (Tame Impala), verse, Eb major?, 58 s
- Also fits, cleanest first: row 4 DEATH verse; row 9 Some People phrase; row 11 Some People phrase; row 51 Masquerade hook; row 6 Hummer chorus; row 10 All I Need phrase; row 16 Rocket verse; row 55 All I Need verse; row 60 All I Need verse; row 19 Instant Destiny verse; row 18 Jigsaw Falling Into Place verse; row 61 Runaway verse; row 17 DEATH verse; row 13 DEATH verse; row 20 Blue verse

### Row 62 bed: Tomorrow's Dust (Tame Impala), 99.0 BPM

- Row 62: Quiet (Smashing Pumpkins), hook, C Aeolian?, 9 s
- Row 63: Reckoner (Radiohead), verse, E Aeolian?, 35 s
- Row 64: Quiet (Smashing Pumpkins), hook, A Phrygian?, 9 s
- Row 65: Present Tense (Radiohead), phrase, Gb Aeolian?, 9 s
- Row 66: Breathe Deeper (Tame Impala), verse, D Mixolydian / D Ionian?, 11 s
- Row 67: Borderline (Tame Impala), verse, G Mixolydian?, 39 s
- Row 68: Weak And Powerless (A Perfect Circle), verse, A Aeolian?, 40 s
- Row 69: Breathe Deeper (Tame Impala), verse, Eb Ionian?, 21 s
- Row 70: VOID (Melanie Martinez), verse, A major?, 22 s
- Row 71: Road to Somewhere (Goldfrapp), verse, Ab major?, 18 s
- Row 72: High School Sweethearts (Melanie Martinez), verse, C major?, 20 s
- Row 73: A&E (Goldfrapp), chorus, G major?, 36 s
- Row 74: Weak And Powerless (A Perfect Circle), verse, F major?, 34 s
- Row 75: VOID (Melanie Martinez), verse, Eb major?, 18 s
- Row 76: Road to Somewhere (Goldfrapp), verse, G major?, 16 s
- Row 77: VOID (Melanie Martinez), chorus, D major?, 21 s
- Row 78: Quiet (Smashing Pumpkins), verse, C major?, 21 s
- Row 79: Present Tense (Radiohead), verse, C major?, 24 s
- Row 80: Weak And Powerless (A Perfect Circle), verse, F major?, 70 s
- Row 81: Breathe Deeper (Tame Impala), verse, G major?, 23 s
- Row 82: Road to Somewhere (Goldfrapp), verse, C major?, 27 s

### Vocals for any bed

- Row 28: Instant Destiny (Tame Impala), verse, C Mixolydian?, 31 s
- Row 29: On Track (Tame Impala), chorus, D Aeolian?, 76 s
- Row 30: Coda (The Life and Times), phrase, G Dorian?, 9 s
- Row 31: A Chorus of Crickets (The Life and Times), hook, F Mixolydian / A Phrygian?, 15 s
- Row 32: Coda (The Life and Times), verse, Bb Lydian?, 28 s
- Row 33: Hummer (Smashing Pumpkins), phrase, F Ionian?, 9 s
- Row 34: Over and Over (Beach House), hook, Bb Lydian?, 6 s
- Row 35: Masquerade (Beach House), phrase, A Phrygian?, 8 s
- Row 36: Mea Culpa (The Life and Times), verse, C Mixolydian?, 39 s
- Row 37: Masquerade (Beach House), phrase, A Phrygian?, 8 s
- Row 39: New Romance (Beach House), verse, D Aeolian / C major?, 22 s
- Row 40: Instant Destiny (Tame Impala), chorus, C Mixolydian?, 64 s
- Row 41: Masquerade (Beach House), hook, Bb Ionian / A Phrygian?, 14 s
- Row 42: Coda (The Life and Times), phrase, F Dorian?, 9 s
- Row 43: Over and Over (Beach House), verse, A Phrygian?, 34 s
- Row 44: Last, First (Hooray For Earth), phrase, G Ionian?, 9 s
- Row 45: New Romance (Beach House), verse, C Mixolydian?, 18 s
- Row 46: Runaway (Beach House), chorus, Bb Ionian?, 21 s
- Row 47: Masquerade (Beach House), hook, Bb Ionian / A Phrygian?, 14 s
- Row 48: Last, First (Hooray For Earth), phrase, G Ionian?, 9 s
- Row 49: Masquerade (Beach House), hook, Bb Ionian / A Phrygian?, 14 s
- Row 50: Coda (The Life and Times), verse, F Ionian?, 17 s
- Row 51: Masquerade (Beach House), hook, A Phrygian?, 14 s
- Row 52: Masquerade (Beach House), phrase, A Phrygian?, 8 s
- Row 53: Over and Over (Beach House), verse, A Phrygian?, 34 s
- Row 54: Masquerade (Beach House), hook, Bb Ionian / A Phrygian?, 14 s
- Row 55: All I Need (Radiohead), verse, D Aeolian?, 42 s
- Row 56: Runaway (Beach House), chorus, Bb Ionian?, 21 s
- Row 57: Runaway (Beach House), chorus, Bb Ionian?, 21 s
- Row 58: New Romance (Beach House), verse, C Mixolydian?, 40 s
- Row 59: Masquerade (Beach House), chorus, Bb Ionian / A Phrygian?, 14 s
- Row 60: All I Need (Radiohead), verse, D Aeolian?, 42 s
- Row 61: Runaway (Beach House), verse, C Ionian?, 21 s

### Experimental

- Row 84: House of Cards (Radiohead), hook, D Dorian / D Aeolian?, 13 s
- Row 85: Posthumous Forgiveness (Tame Impala), verse, A Phrygian?, 58 s
- Row 85: Weird Fishes / Arpeggi (Radiohead), phrase, F Ionian?, 8 s
- Row 86: Through Me (Beach House), chorus, A Phrygian / Bb Ionian?, 43 s
- Row 87: Tomorrow's Dust (Tame Impala), verse, C Mixolydian?, 50 s
- Row 87: Gravity (A Perfect Circle), chorus, G Aeolian / A Phrygian?, 19 s
- Row 88: Shift Your Gaze (The Life and Times), chorus, A Phrygian?, 27 s
- Row 88: Gravity (A Perfect Circle), hook, G Mixolydian / G Dorian?, 14 s
- Row 89: Weird Fishes / Arpeggi (Radiohead), verse, C Mixolydian?, 19 s
- Row 89: Gravity (A Perfect Circle), chorus, A Aeolian / A Phrygian?, 26 s
- Row 90: Posthumous Forgiveness (Tame Impala), verse, G Dorian / D Phrygian?, 67 s
- Row 90: House of Cards (Radiohead), chorus, D Dorian / D Aeolian?, 29 s
- Row 91: Weird Fishes / Arpeggi (Radiohead), verse, Bb Ionian / A Phrygian?, 13 s
- Row 92: Through Me (Beach House), verse, A Phrygian?, 19 s
- Row 93: Masquerade (Beach House), hook, Bb Ionian / A Phrygian?, 14 s

## Top 10 mashups (10 shown)

- 01, rows 1 to 3: Weird Fishes / Arpeggi (Radiohead) over Let It Eat (The Life and Times), 77.2 BPM
- 02, rows 4 to 6: Charlotte St. (The Life and Times) over Instant Destiny (Tame Impala), 83.0 BPM
- 03, rows 7 to 9: Today (Smashing Pumpkins) over Instant Destiny (Tame Impala), 83.0 BPM
- 04, rows 10 to 12: Instant Destiny (Tame Impala) over Let It Eat (The Life and Times), 77.2 BPM
- 05, rows 13 to 15: The Outsider (A Perfect Circle) over Instant Destiny (Tame Impala), 83.0 BPM
- 06, rows 16 to 18: Fall of the Angry Clowns (The Life and Times) over Everybody Wants to Love You (Audiotree Live) (Japanese Breakfast), 129.9 BPM
- 09, rows 19 to 21: Gravity (A Perfect Circle) over Archie, Marry Me (Alvvays), 117.4 BPM
- 10, rows 22 to 24: New Romance (Beach House) over Today (Smashing Pumpkins), 82.7 BPM
- 11, rows 25 to 27: ESP (Beach House) over Everybody Wants to Love You (Audiotree Live) (Japanese Breakfast), 129.9 BPM
- 12, rows 28 to 30: Dreams Tonite (Alvvays) over Old Souls (The Life and Times), 80.1 BPM

## Other ready sets

- Song 1, 4:15 (Finished Girl Talk songs), 82.0 BPM, folder _outputs/girl-talk-song-2026-12-15
- Song 1 doubled, 8:23 (Finished Girl Talk songs), 82.0 BPM, folder _outputs/girl-talk-song-2026-12-15
- Song 2, more singers, 4:02 (Finished Girl Talk songs), 87.2 BPM, folder _outputs/girl-talk-song-02-2026-12-16
- Song 3, one rap, 4:41 (not opened in Ableton yet) (Finished Girl Talk songs), 88.0 BPM, folder _outputs/girl-talk-song-03-one-rap-2026-12-16
- Rap song, fixed version, 5:11 (not opened in Ableton yet) (Finished Girl Talk songs), 88.0 BPM, folder _outputs/girl-talk-rap-song-01-2026-12-16
- Rap song, version 2, 5:11 (not opened in Ableton yet) (Finished Girl Talk songs), 88.0 BPM, folder _outputs/girl-talk-rap-song-01-2026-12-16
- Rap song, version 2, APC40 layout (not opened in Ableton yet) (Finished Girl Talk songs), 88.0 BPM, folder _outputs/girl-talk-rap-song-01-2026-12-16
- Song 3, APC40 layout (not opened in Ableton yet) (Finished Girl Talk songs), 88.0 BPM, folder _outputs/girl-talk-song-03-one-rap-2026-12-16
- Run 1, G set, 84 BPM (not opened in Ableton yet) (Girl Talk runs), 84.1 BPM, folder _outputs/girl-talk-sets/clean_build/v1/families/G
- Run 2, B set, 120 BPM (not opened in Ableton yet) (Girl Talk runs), 120.0 BPM, folder _outputs/girl-talk-sets/clean_build/v1/families/B
- Run 3, Bb set, 165 BPM (not opened in Ableton yet) (Girl Talk runs), 165.0 BPM, folder _outputs/girl-talk-sets/clean_build/v1/families/Bb
- D set, APC40 version (not opened in Ableton yet) (APC40 versions), 82.0 BPM, folder _outputs/girl-talk-sets/clean_build/v1/families/D
- Db2 set, APC40 version (not opened in Ableton yet) (APC40 versions), 117.0 BPM, folder _outputs/girl-talk-sets/clean_build/v1/families/Db
- F set, APC40 version (not opened in Ableton yet) (APC40 versions), 87.2 BPM, folder _outputs/girl-talk-sets/clean_build/v1/families/F
- Rap set Run 4 (not opened in Ableton yet) (Girl Talk Rap Set), folder _outputs/rap-set-plan/runs_v1
- Rap set Run 3 (not opened in Ableton yet) (Girl Talk Rap Set), folder _outputs/rap-set-plan/runs_v1
- Rap set Run 2 (not opened in Ableton yet) (Girl Talk Rap Set), folder _outputs/rap-set-plan/runs_v1
- Rap set v5, rap 5 below music (Music +5, the chosen balance) (not opened in Ableton yet) (Girl Talk Rap Set), folder _outputs/rap-set-plan/raps_up_v1
- Prototype v5, rap 5 below music (Music +5, the chosen balance) (not opened in Ableton yet) (Girl Talk Rap Set), folder _outputs/rap-set-plan/raps_up_v1
- Rap set v4, rap 4 above (not opened in Ableton yet) (Girl Talk Rap Set), folder _outputs/rap-set-plan/raps_up_v1
- Prototype v4, rap 4 above (not opened in Ableton yet) (Girl Talk Rap Set), folder _outputs/rap-set-plan/raps_up_v1
- Rap set v3, rap raised (not opened in Ableton yet) (Girl Talk Rap Set), folder _outputs/rap-set-plan/raps_up_v1
- Prototype v3, rap raised (not opened in Ableton yet) (Girl Talk Rap Set), folder _outputs/rap-set-plan/raps_up_v1
- Rap set v2 (not opened in Ableton yet) (Girl Talk Rap Set), folder _outputs/rap-set-plan/set_v1
- Prototype v2 (not opened in Ableton yet) (Girl Talk Rap Set), folder _outputs/rap-set-plan/prototype_v1
- Rap set v1, match 1 only (not opened in Ableton yet) (Girl Talk Rap Set), folder _outputs/rap-set-plan/set_v1
- Rap song, first version, 5:11 (not opened in Ableton yet) (Girl Talk Rap Set), 88.0 BPM, folder _outputs/girl-talk-rap-song-01-2026-12-16
- RapSet_Prototype_v1 (Girl Talk Rap Set), folder _outputs/rap-set-plan/prototype_v1
- RapSet_v1 (Girl Talk Rap Set), folder _outputs/rap-set-plan/set_v1
- GTOB_IDS_Audition (Girl Talk Oberheim IDS), 80.0 BPM, folder _outputs/girl-talk-oberheim-midi/als
- Recording v3 - Song 6 (90bpm) (Indie rock Recording), 90.0 BPM, folder _outputs/indie-rock-recording
- 02_Taxi_Lights_160bpm_v2 (Indie rock sets 02-09 repaired), 160.0 BPM, folder _outputs/indie-rock-drum-sets/sets_repaired
- 03_After_Hours_Parish_107bpm_v2 (Indie rock sets 02-09 repaired), 107.0 BPM, folder _outputs/indie-rock-drum-sets/sets_repaired
- 04_Slow_Build_Harbor_80bpm_v2 (Indie rock sets 02-09 repaired), 80.0 BPM, folder _outputs/indie-rock-drum-sets/sets_repaired
- 05_Straight_Line_Summer_120bpm_v2 (Indie rock sets 02-09 repaired), 120.0 BPM, folder _outputs/indie-rock-drum-sets/sets_repaired
- 06_Three_Porches_159bpm_v2 (Indie rock sets 02-09 repaired), 159.0 BPM, folder _outputs/indie-rock-drum-sets/sets_repaired
- 07_Fourth_Floor_Feedback_90bpm_v2 (Indie rock sets 02-09 repaired), 90.0 BPM, folder _outputs/indie-rock-drum-sets/sets_repaired
- 08_Ledger_Lines_166bpm_v2 (Indie rock sets 02-09 repaired), 166.0 BPM, folder _outputs/indie-rock-drum-sets/sets_repaired
- 09_Fun_Ish_130bpm_v2 (Indie rock sets 02-09 repaired), 130.0 BPM, folder _outputs/indie-rock-drum-sets/sets_repaired
- Salt Air Cassette (Salt Air Cassette (chillwave)), 100.0 BPM, folder _outputs/chillwave-song/Chillwave Song Project
- Slow Sigil - All 1272 Pack WAVs (Slow Sigil (witch house)), 75.0 BPM, folder _outputs/witch-house-song/Slow Sigil Project
- Slow Sigil - Baby Audio (Slow Sigil (witch house)), 75.0 BPM, folder _outputs/witch-house-song/Slow Sigil Project
- Slow Sigil (Slow Sigil (witch house)), 75.0 BPM, folder _outputs/witch-house-song/Slow Sigil Project
- Stadium Lights (Stadium Lights (Stadium loops)), 115.0 BPM, folder _outputs/stadium-song/Stadium Song Project

## Mashup previews, unranked and unheard

- 01: Dreams Tonite (Alvvays) over Doused (DIIV), 85 BPM
- 02: Andromeda (Weyes Blood) over The Day The World Went Away (Nine Inch Nails), 130.1 BPM
- 03: Tomorrow's Dust (Tame Impala) over What Is the Light? (The Flaming Lips), 100 BPM
- 05: How Long Have You Known (DIIV) over IS THIS A CULT? (Melanie Martinez), 73 BPM
- 06: The Day The World Went Away (Nine Inch Nails) over Everybody Wants to Love You (live) (Japanese Breakfast), 129.9 BPM
- 07: Doused (DIIV) over Dreams Tonite (Alvvays), 83.1 BPM
- 09: LALALALA (Stray Kids) over What Is the Light? (The Flaming Lips), 100 BPM

## Bands on this page

27 bands, generated from the set tables, vocal lists, previews, finished songs and the abandoned-work table on this page by bands_lists.py.

- A Perfect Circle
- Alvvays
- The Appleseed Cast
- Atmosphere
- Beach House
- Bilal
- Brandy
- DIIV (stemming in progress, no cuts yet)
- The Flaming Lips
- Freeway
- Goldfrapp
- HADES
- Hooray For Earth
- Japanese Breakfast
- Laufey
- The Life and Times
- Melanie Martinez
- Michael Jackson
- Nine Inch Nails
- OutKast
- Portishead
- Radiohead
- Shiner
- Smashing Pumpkins
- Stray Kids
- Tame Impala
- Weyes Blood
