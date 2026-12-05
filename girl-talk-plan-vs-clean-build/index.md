# Girl Talk: ALS sets plan vs clean-build skill (2026-12-05)

Sources: `~/Projects/_outputs/girl-talk-sets/plan/GirlTalk_WhenDone.xlsx` (Dec 4), `expansion/REGRESSION.md` (Dec 5 15:39), `~/.claude/skills/girl-talk-clean-build/`.

## Bottom line
- The skill matches the regression findings on most points: untested whole sections, baked 8 s lead silence, gates switched off, SAFE redefined three times.
- REGRESSION.md already holds verified causes for R03, R04, R05, R10, R11, R12, R20 (and part of R26/R30). The ledger template still lists all 30 as OPEN / RECHECK.
- Tension 1: v2 short looped phrases measured best (16-beat clips never flagged; 33 to 64 beats flagged 21%). The skill requires complete one-shot sections and relies on note-level fixes and per-launch-phase chord checks, which no build has tried.
- Tension 2: vocal fit depends on starting on the bed bar it was checked against; independent launches over interchangeable beds lose it unless launch quantisation equals bed length or scenes pair them.

## Conflicts
- Restore route edits old XML and reuses old wavs; the skill builds from original stems.
- Restore still labels nearly every clip Verse from vocal-stem activity (R09).
- v4c keeps a 12% stretch cap and has 9 sets under 8 clips.

## Carries over
- `regression_tools/measure.py`, `validate.py`, `rend.py`, `srccheck.py`.
- Benchmarks: v3b C (67% usable), v2 F (59%), MashupPilot.

## First pilot
Ledger copy and benchmark hashes, then C family beds from original stems, complete sections with four timing variants, per-note chord checks at each launch phase, scored with measure.py against v3b C and v2 F.
