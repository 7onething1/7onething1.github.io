# Listen page runs 1-3: vocal bans (R1223A/B/D) and created flat 3rds / 7ths (R1222A)

2026-12-23. Built by script (make_rules.py). Nobody has listened to any of the three files.
This lane did not edit the listen page.

## Files (in ~/Projects/drwu-htmls/public/girl-talk-listen/)
- run2-g-84bpm-multi-clip-lr-r6-rules.flac (page Run 1)
- run3-b-120bpm-multi-clip-stray-kids-lr-r6-rules.flac (page Run 2)
- run4-bb-165bpm-multi-clip-lr-r6-rules.flac (page Run 3)

48 kHz 24-bit, same length as the inputs. Inputs untouched.

## Results

| Page run | Banned clips muted | Vocal time remaining (active / clip length) | b3 | b7 | Edits dropped on measurement |
|---|---|---|---|---|---|
| 1 (G) | 6 | 45.2% / 43.3% | 8 | 4 | 0 |
| 2 (B) | 1 | 97.4% / 96.7% | 22 | 3 | 1 |
| 3 (Bb) | 8 | 58.0% / 54.4% | 4 | 0 | 0 |

Muted on RIGHT only, 20 ms fades:
- Run 1: Blue (A Perfect Circle) 0:00.0-0:19.6; All I Need (Radiohead) 0:22.8-0:33.8; Blue (A Perfect Circle) 1:08.5-1:23.9; Cherub Rock (Smashing Pumpkins) 1:31.3-1:45.3; Bodysnatchers (Radiohead) 1:45.6-1:52.7; Hummer (Smashing Pumpkins) 1:54.2-2:04.1
- Run 2: The Nurse Who Loved Me (A Perfect Circle) 1:16.0-1:20.0
- Run 3: Hummer (Smashing Pumpkins) 0:00.0-0:03.3; Videotape (Radiohead) 0:11.6-0:17.2; Bodysnatchers (Radiohead) 0:17.5-0:22.8; Hummer 0:29.1-0:33.9; All I Need (Radiohead) 0:34.9-0:45.1; Today (Smashing Pumpkins) 1:28.7-1:32.7; All I Need 1:33.1-1:43.3; All I Need 1:56.4-2:06.5

## Clips that got fewer than 2 edits (no eligible note; nothing was forced)
- Run 1: Some People 1, On Track 1.
- Run 2: Glimmer 0, Lost In Yesterday 0, Somewhere Else 1.
- Run 3: Over And Over 0, Some People 0, A Chorus Of Crickets (both) 0, Old Souls 0, On Track 1, Shift Your Gaze 1.

A note is eligible only if it is at least 0.29 s, steady, within 0.35 st of the pitch grid, one semitone from the chord's b3 or b7, and does not make a b9 over the bass or a b7 against a natural 7. Rejection counts per clip are in work/res_*.json.

## How the notes were measured (differs from R1222 in one point)
The R1222 measure counts only frames with pyin voiced probability above 0.5. On these vocals that probability sits near zero even on clearly tracked notes, so it returned no reading. This build counts frames pyin marks voiced both before and after, requires at least 8, a median change within 0.15 st of the move, and at least 60% of frames within 0.3 st. Every edit in the CSV passes on the final files.

## Judge classes
The v2.3 classes before and after are in the CSV. Some created flats are classed objectionable_clash or unsupported_chromatic after the edit (a flat 3rd over a major or sus chord reads that way). They were kept because R1222A asks for created flats; they are the first notes to check by ear. Chords are estimated from the LEFT channel, which includes drums.

## Stray Kids residue (Run 2)
The r6 build script (listen_2026-12-15/round4/work/gb/build_run.py) renders Ceremony and S-Class from the segment vocal stems; it does not subtract the bed. RIGHT against LEFT in the r6 file: Ceremony correlation -0.006, S-Class -0.013 (median 20 ms |correlation| 0.04 and 0.06, within the 0.04-0.11 range of the other clips). No bed residue was detected. This test does not show whether the source stems carry bleed from the original Stray Kids backing.

## Checks (VERIFY.json)
All three: LEFT sample-identical; RIGHT changed only inside muted or edited spans; muted cores are digital zero; frame counts match. Timing came from the r6 build's own clip metrics; no clip signal falls outside those spans (Run 1 has a -82 dBFS floor outside them, left as it was; the other two are silent).

## Also here
VOCAL_INVENTORY.csv, LISTEN_CREATED_FLATS_RUNS123.csv, make_rules.py, run_chain.sh, work/. Earlier -rules renders from the first pass are retired in the listen folder's delete/.
