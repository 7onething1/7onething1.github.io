# V2 hand-build guide: Goldfrapp and Portishead songs that cannot be fully scripted

Set: /Users/drwu/Music/Ableton/Nostalgia Live Sets/Nostalgia V2 Hand-Build 001 Project/Nostalgia V2 Hand-Build 001.als. Every synth and string track now carries its instrument. It holds 43 tracks (36 MIDI, 7 audio) in 3 group tracks, in album order: Seventh Tree, Dummy, Third. One track per song-instrument, each with a customized native Live effect chain and one 8-bar original MIDI clip (no clip on the guitar and ukulele audio tracks).

How to read the labels. [SPEC] means the value comes from ChatGPT's V2 critique chat of 2026-11-24 (it specified only 8 racks, so SPEC tags are rare: Little Bird, Roads and Threads). [START] means my own starting value, never auditioned. Nobody has listened to any of this, and no value was compared against a record.

Original parts only. Every MIDI clip is generated from a generic chord progression or a seeded scale walk, no melody, lyric or sample comes from the records. Tempo and key are suggested starting values (Live has one global tempo, so each clip name carries its song's tempo: set Live's tempo by hand to match).

Plugin control names below follow each synth's usual panel layout. They were not read from the plugin, so if a control sits elsewhere on your version, use the nearest one and keep the value.


## Plugin inventory and default-state round trip (2026-11-29)


| Plugin | Installed | Params checked | Params changed after reload | Live-saved example | In the set |
|---|---|---|---|---|---|
| Prophet V3 | installed | 258 | 0 | Eliza.als (Live 11.3.30) | inserted, default state |
| Mini V3 | installed | 226 | 0 | Mysterons V2 rack (Live 11) | inserted, default state |
| Modular V3 | installed | 599 | 0 | Threads rack (Live 11) | inserted, default state |
| Mellotron V | installed | 469 | 0 | only a Live 9 VST2 set | NOT inserted: crashed Live 11.3.43 twice (SIGSEGV in libmellotronProcessor) when loaded from the set, so its tracks say load by hand |
| Jup-8 V4 | installed | 423 | 0 | none | inserted on Happiness, A&E and Caravan Girl, default (init) state |
| Wurli V2 | installed | 204 | 0 | none | not used (native Electric stands in as the Rhodes-style piano) |
| UADx Waterfall B3 | installed | 62 | 0 | only a Live 9 VST2 set | inserted on It's a Fire, Numb, Small and Glory Box, default (init) state |
| Solina V2 | not installed | n/a | n/a | n/a | not used; the string tracks use Live 11 Simplers instead (next row) |
| String-machine Simplers (Live 11, from Nostalgia Goldfrapp 001) | native Live devices | n/a | n/a | n/a | Clowns = ST Solina Violin, Eat Yourself = ST Crumar Cello, Some People = ST Solina Viola, Cologne Cerrone Houdini = ST RS09 Str Hi Ens, Roads = ST VP330 Voice Layered Ens, Glory Box = ST RS09 Str Lo Ens |
| Sample Simplers (5 tracks) | native Live devices | n/a | n/a | n/a | Road to Somewhere pluck, Numb bed, Pedestal brass, Biscuit chop, Magic Doors: Simpler is on the track with a multisample loaded |
| Rhodes (Stage-73 V, Waves Electric 88/Grand 80) | not found as separate plug-ins; Waves ships inside WaveShell files, not checked | n/a | n/a | n/a | native Live Electric used, labeled a Rhodes-style stand-in |

Round-trip method: load the plugin in pedalboard, read its default raw_state, decode it with juce_state.py, load that state into a fresh instance and compare every parameter. All 8 tested plugins (Prophet V3, Mellotron V, Wurli V2, Jup-8 V4, Modular V3, Mini V3, Waterfall B3 and ARP 2600 V3) came back with 0 changed parameters. The state bytes are not identical after a reload for Prophet V3, Mini V3 and Modular V3, so the check is parameter-level, not byte-level. Waterfall B3 has no controller state, only a processor state. This does not say the plugin sounds right: it says the default state survives a reload. It is a different test from the earlier V2_STATUS finding, which was about scripted, edited patches. Mellotron V, Jup-8 V4 and Waterfall B3 are inserted in that default (init) state, so each of those tracks opens on the plugin's init patch and the numbered steps below take it from there.


## How to save each finished track as a rack preset

- Finish the hand-programming on the track (instrument first, then check the effects).
- Click the title of the first device, hold Shift and click the last device in the track so all are selected, then press Cmd+G. Live wraps them in an Instrument Rack (an Audio Effect Rack for the guitar and ukulele tracks).
- Click the Show/Hide Macro Controls button on the rack title. Right-click a parameter and choose Map to Macro 1, then 2, 3, 4, following the suggestions listed for each track below. Rename each macro by double-clicking its name.
- Rename the rack: click the rack name, press Cmd+R, type 'Goldfrapp - <Song> <Instrument> V2 HB' (Seventh Tree) or 'Portishead - <Song> <Instrument> V2 HB' (Dummy and Third).
- In Finder, create the folders 'Goldfrapp V2' and 'Portishead V2' inside ~/Music/Ableton/User Library/Presets/Instruments/Instrument Rack/ if they do not exist (never delete or overwrite an older preset, rename with a version number instead). Audio-effect racks go under .../Presets/Audio Effects/Audio Effect Rack/ in the same folder names.
- Click the Save Preset icon (the floppy disk) on the rack title. Live saves into the User Library; drag the new .adg into 'Goldfrapp V2' for Seventh Tree songs or 'Portishead V2' for Dummy and Third songs, either in Live's browser (User Library, Instrument Rack) or in Finder.
- Plugin racks save the plugin's own state inside the .adg, so finish the patch before saving. Resave after any later change under a new version number.

## Recording the guitar and ukulele tracks (seven audio tracks)

- Tracks: Clowns, Eat Yourself, A&E, Strangers, Glory Box, Hunter (guitar) and Deep Water (ukulele).
- Set the audio interface to 48 kHz and 24-bit, buffer 128 samples or lower. Set Live's tempo to the song's suggested BPM (in its section below) and turn the metronome on.
- Arm the track (Arm button), choose Audio From = Ext. In, input 1 mono. Play the chord form listed for the song. Peaks near -12 dBFS.
- Record at least 3 takes. Keep every take, comp the best one, do not delete the others.
- Play your own part. Do not copy a riff or strum pattern note for note from the records, use only the chord roots listed in the song section.
- Direct-input guitar tracks (Strangers, Glory Box) are meant to be reamped or amp-modelled later. The chain on the track is a light tone shaper, not an amp.

## Seventh Tree (Goldfrapp)


### 01 Clowns

Suggested tempo [START]: 92 BPM. Key feel [START]: D major. Chord form [START]: D | A | Bm | G | D | A | Bm | G (bars 1 to 8, one chord per bar). Feel: slow pastoral folk, chamber strings under a strummed guitar. Rack folder when saving: Goldfrapp V2.


#### Track: 7th Tree Clowns - guitar (record here)

Status: Audio track, no clip. Record here.


**Recording steps**

1. Arm this audio track, input 1 (mono), microphone about 15 cm from the 12th fret. [START]
2. Record: acoustic guitar, open chord strum (D, A, Bm, G pattern) at 92 BPM, gentle fingerstyle first half then light strum. Play the 8-bar chord form shown for this song at the suggested tempo, with the metronome on. [START]
3. Record level: peaks near -12 dBFS, 48 kHz, 24-bit. [START]
4. Record 3 takes, keep the best, comp by hand. [START]

**Effect chain already on the track (after the instrument)**

- EQ Eight: band 1 high-pass 12 dB 90 Hz, Q 0.71; band 2 bell 280 Hz, -2 dB, Q 1; band 3 high shelf 9500 Hz, +1.5 dB, Q 0.7; other bands off. [START]
- Compressor: threshold -22 dB, ratio 2.2:1, attack 15 ms, release 160 ms, make-up 2 dB. [START]
- Chorus-Ensemble: mode Classic, rate 0.6 Hz, amount 30%, feedback 0%, width 100%, dry/wet 20%. [START]
- Reverb: decay 1800 ms, pre-delay 12 ms, room size 40, diffuse level 0.5 (the Diffuse slider), reflect 1.0, direct 1.0, high shelf 5500 Hz. Live's Reverb has no plate model, so 'plate-style' means short pre-delay, dense, shelf-damped. [START]

**Macro mapping suggestions [START]**

- Macro 1 = Compressor Threshold
- Macro 2 = EQ Eight high-shelf gain
- Macro 3 = Echo/Chorus Dry/Wet
- Macro 4 = Reverb Diffuse level

#### Track: 7th Tree Clowns - chamber strings

Status: ST Solina Violin (a Live 11 Simpler from Nostalgia Goldfrapp 001) is already loaded on the track.


**Patch steps**

1. ST Solina Violin (Live 11 Simpler from Nostalgia Goldfrapp 001) is already loaded on the track, do not load a string plugin. Needed sound: a soft chamber string section, slow attack (about 250 ms), long release (about 1.2 s). [START]
2. Adjust the Simpler: attack about 250 ms, release about 1.2 s. Keep its saved filter setting and raise the filter cutoff only if the top end sounds dull; the remaining tone shaping is the EQ Eight below. [START]

**Effect chain already on the track (after the instrument)**

- EQ Eight: band 1 high-pass 12 dB 130 Hz, Q 0.71; band 2 bell 320 Hz, -2 dB, Q 1; band 3 high shelf 8500 Hz, +1.5 dB, Q 0.7; other bands off. [START]
- Chorus-Ensemble: mode Ensemble, rate 0.35 Hz, amount 35%, feedback 0%, width 100%, dry/wet 30%. [START]
- Reverb: decay 3200 ms, pre-delay 25 ms, room size 80, diffuse level 0.85 (the Diffuse slider), reflect 1.0, direct 1.0, high shelf 5500 Hz. Live's Reverb has no plate model, so 'plate-style' means short pre-delay, dense, shelf-damped. [START]

**MIDI clip**

One 8-bar clip in the first slot, named 'Clowns sus_pad 8 bars @92bpm D major': two-stage pad, open sus chord then full triad in each bar. Original generic pattern, [START].


**Macro mapping suggestions [START]**

- Macro 1 = Simpler filter frequency
- Macro 2 = Simpler Release
- Macro 3 = Echo Dry/Wet
- Macro 4 = Reverb Diffuse level

### 02 Little Bird

Suggested tempo [START]: 100 BPM. Key feel [START]: A dorian. Chord form [START]: Am | D | Am | Em | Am | D | Am | Em (bars 1 to 8, one chord per bar). Feel: psychedelic ensemble: tape strings, a bright synth line, a round bass. Rack folder when saving: Goldfrapp V2.


#### Track: 7th Tree Little Bird - Mellotron V

Status: No instrument inserted: Mellotron V crashed Live 11.3.43 twice when loaded from this set (2026-11-29), so drag it on by hand from the browser (steps below).


**Patch steps**

1. Load Mellotron V (not saved in this set, no Live-saved example to copy) and pick the Init preset. [START]
2. Tape bank (left and right): 3 Violins (or Strings). Volume about 75%. [START]
3. Wow and flutter: wow 25%, flutter 20%. [SPEC]
4. Tone: tape-head high cut at about 6 kHz, bass at neutral. [START]
5. Release: 600 ms (tape stop feel), attack 0 (tape start is automatic). [START]
6. Wow and flutter on both knobs as above is the spec for this sound. [SPEC]
7. Plate-style reverb about 2.5 s is on the track (spec). [SPEC]

**Effect chain already on the track (after the instrument)**

- EQ Eight: band 1 high-pass 12 dB 140 Hz, Q 0.71; band 2 bell 350 Hz, -2 dB, Q 1; band 3 low-pass 12 dB 7000 Hz, Q 0.71; other bands off. [START]
- Phaser-Flanger: Phaser mode, Hz rate (sync off) 0.15 Hz, amount 55%, feedback 35%, notches 6, center 900 Hz, dry/wet 50%. [START]
- Reverb: decay 2500 ms, pre-delay 18 ms, room size 55, diffuse level 0.8 (the Diffuse slider), reflect 1.0, direct 1.0, high shelf 5500 Hz. Live's Reverb has no plate model, so 'plate-style' means short pre-delay, dense, shelf-damped. [START]

Note: Phaser rate 0.15 Hz and the 2.5 s reverb are SPEC values for Little Bird (ChatGPT).


**MIDI clip**

One 8-bar clip in the first slot, named 'Little Bird sus_pad 8 bars @100bpm A dorian': two-stage pad, open sus chord then full triad in each bar. Original generic pattern, [START].


**Macro mapping suggestions [START]**

- Macro 1 = Mellotron V volume
- Macro 2 = Mellotron V wow/flutter
- Macro 3 = Chorus-Ensemble or Phaser Amount
- Macro 4 = Reverb Diffuse level

#### Track: 7th Tree Little Bird - Prophet V3

Status: Prophet V3 is inserted at its default state.


**Patch steps**

1. Load Prophet V3. Select the Init (default) preset so the panel is neutral. [START]
2. Oscillator A: Saw. Oscillator B: Pulse 40%, PWM by LFO, B fine-tune +8 cents against A. [START]
3. Mixer: Osc A 100%, Osc B 80%, noise 0%. [START]
4. Filter: low-pass 24 dB, cutoff about 2200 Hz, resonance 15%, envelope amount 50%, key tracking 50%. [START]
5. Filter envelope: A 5 / D 380 / S 35% / R 350 ms. [START]
6. Amp envelope: A 8 / D 300 / S 65% / R 450 ms. [START]
7. LFO: Triangle 5.5 Hz to pulse width 20%. [START]
8. Poly-Mod off. Voice mode: Poly (no unison). [START]
9. Plugin FX section (if your version shows one): Chorus about 30%. Leave Live's own chain in the track for the rest. [START]

**Effect chain already on the track (after the instrument)**

- EQ Eight: band 1 high-pass 12 dB 160 Hz, Q 0.71; band 2 bell 2500 Hz, +1.5 dB, Q 0.9; band 3 high shelf 9000 Hz, +1 dB, Q 0.7; other bands off. [START]
- Chorus-Ensemble: mode Classic, rate 0.8 Hz, amount 45%, feedback 0%, width 100%, dry/wet 40%. [START]
- Echo: sync off, left 450 ms, right 477 ms, feedback 30%, high-pass 220 Hz, low-pass 6000 Hz, dry/wet 22%, ducking off. [START]
- Reverb: decay 2500 ms, pre-delay 15 ms, room size 55, diffuse level 0.6 (the Diffuse slider), reflect 1.0, direct 1.0, high shelf 5500 Hz. Live's Reverb has no plate model, so 'plate-style' means short pre-delay, dense, shelf-damped. [START]

**MIDI clip**

One 8-bar clip in the first slot, named 'Little Bird arp 8 bars @100bpm A dorian': eighth-note up-down arpeggio of each chord. Original generic pattern, [START].


**Macro mapping suggestions [START]**

- Macro 1 = Prophet V3 filter cutoff
- Macro 2 = Prophet V3 filter resonance
- Macro 3 = Chorus-Ensemble Amount
- Macro 4 = Reverb Diffuse level

#### Track: 7th Tree Little Bird - Mini V3

Status: Mini V3 is inserted at its default state.


**Patch steps**

1. Load Mini V3 and pick the Init preset. [START]
2. Oscillator 1: Saw, range 8'. [START]
3. Oscillator 2: Saw, range 8', +6 cents. [START]
4. Oscillator 3: Square, range 16'. [START]
5. Mixer: Osc1 8, Osc2 6, Osc3 7, noise off. [START]
6. Filter: cutoff about 520 Hz, emphasis 3 of 10, contour amount 4 of 10, keyboard tracking 1/3. [START]
7. Filter contour: A 10 / D 400 / S 3 (of 10). [START]
8. Loudness contour: A 8 / D 500 / S 6 (of 10). [START]
9. Glide off. [START]
10. Modulation: Mod wheel to pitch, LFO triangle 5 Hz, depth low. [START]

**Effect chain already on the track (after the instrument)**

- Saturator: drive 3 dB, output -1 dB, dry/wet 50%, curve as in the Core Library 'A Bit Warmer' preset. [START]
- EQ Eight: band 1 high-pass 12 dB 38 Hz, Q 0.71; band 2 bell 120 Hz, +1.5 dB, Q 1; band 3 low-pass 12 dB 3500 Hz, Q 0.71; other bands off. [START]

**MIDI clip**

One 8-bar clip in the first slot, named 'Little Bird bass 8 bars @100bpm A dorian': syncopated root-and-fifth bass. Original generic pattern, [START].


**Macro mapping suggestions [START]**

- Macro 1 = Mini V3 filter cutoff
- Macro 2 = Mini V3 filter emphasis
- Macro 3 = Mini V3 contour amount
- Macro 4 = Saturator Drive

### 03 Happiness

Suggested tempo [START]: 118 BPM. Key feel [START]: G major. Chord form [START]: G | C | G | D | G | C | G | D (bars 1 to 8, one chord per bar). Feel: bright, bouncing: round bass riff and a glittering poly synth. Rack folder when saving: Goldfrapp V2.


#### Track: 7th Tree Happiness - Mini V3

Status: Mini V3 is inserted at its default state.


**Patch steps**

1. Load Mini V3 and pick the Init preset. [START]
2. Oscillator 1: Saw, range 8'. [START]
3. Oscillator 2: Saw, range 8', +6 cents. [START]
4. Oscillator 3: Square, range 16'. [START]
5. Mixer: Osc1 8, Osc2 6, Osc3 7, noise off. [START]
6. Filter: cutoff about 700 Hz, emphasis 3 of 10, contour amount 5 of 10, keyboard tracking 1/3. [START]
7. Filter contour: A 10 / D 400 / S 3 (of 10). [START]
8. Loudness contour: A 8 / D 500 / S 6 (of 10). [START]
9. Glide off. [START]
10. Modulation: Mod wheel to pitch, LFO triangle 5 Hz, depth low. [START]

**Effect chain already on the track (after the instrument)**

- Saturator: drive 2.5 dB, output -1 dB, dry/wet 40%, curve as in the Core Library 'A Bit Warmer' preset. [START]
- EQ Eight: band 1 high-pass 12 dB 40 Hz, Q 0.71; band 2 bell 130 Hz, +1.5 dB, Q 1; band 3 low-pass 12 dB 4200 Hz, Q 0.71; other bands off. [START]

**MIDI clip**

One 8-bar clip in the first slot, named 'Happiness bass 8 bars @118bpm G major': syncopated root-and-fifth bass. Original generic pattern, [START].


**Macro mapping suggestions [START]**

- Macro 1 = Mini V3 filter cutoff
- Macro 2 = Mini V3 filter emphasis
- Macro 3 = Mini V3 contour amount
- Macro 4 = Saturator Drive

#### Track: 7th Tree Happiness - Jup-8 V4

Status: Jup-8 V4 is already inserted on the track at its default (init) state. Do not load it again.


**Patch steps**

1. Jup-8 V4 is already on the track at its init (default) patch, so do not load it. Open its panel and set the following, starting from that init state. [START]
2. DCO-1: Saw, range 8'. DCO-2: Pulse 30%, +5 cents. Cross-mod off. [START]
3. HPF 3 of 10. VCF: low-pass 24 dB, cutoff about 3500 Hz, resonance 12%, ENV-1 amount 45%. [START]
4. ENV-2 (amp): A 5 / D 400 / S 70% / R 350 ms. ENV-1 (filter): A 20 / D 500 / S 40% / R 500 ms. [START]
5. LFO: Triangle 5 Hz, pitch depth 3%. [START]
6. Key mode: Whole, poly. [START]
7. Plugin effect: Chorus I+II. [START]

**Effect chain already on the track (after the instrument)**

- EQ Eight: band 1 high-pass 12 dB 180 Hz, Q 0.71; band 2 bell 2000 Hz, +1.5 dB, Q 0.9; band 3 high shelf 10000 Hz, +1.5 dB, Q 0.7; other bands off. [START]
- Chorus-Ensemble: mode Ensemble, rate 1 Hz, amount 45%, feedback 0%, width 100%, dry/wet 40%. [START]
- Echo: sync off, left 381.4 ms, right 404 ms, feedback 25%, high-pass 250 Hz, low-pass 7000 Hz, dry/wet 20%, ducking off. [START]
- Reverb: decay 1800 ms, pre-delay 10 ms, room size 45, diffuse level 0.5 (the Diffuse slider), reflect 1.0, direct 1.0, high shelf 5500 Hz. Live's Reverb has no plate model, so 'plate-style' means short pre-delay, dense, shelf-damped. [START]

**MIDI clip**

One 8-bar clip in the first slot, named 'Happiness keys 8 bars @118bpm G major': off-beat chord comp with 7ths. Original generic pattern, [START].


**Macro mapping suggestions [START]**

- Macro 1 = Jup-8 V4 VCF cutoff
- Macro 2 = Jup-8 V4 VCF resonance
- Macro 3 = Chorus-Ensemble Amount
- Macro 4 = Reverb Diffuse level

### 04 Road to Somewhere

Suggested tempo [START]: 80 BPM. Key feel [START]: E minor. Chord form [START]: Em | C | G | D | Em | C | G | D (bars 1 to 8, one chord per bar). Feel: hushed and woody: tape strings and a plucked figure. Rack folder when saving: Goldfrapp V2.


#### Track: 7th Tree Road to Somewhere - Mellotron V

Status: No instrument inserted: Mellotron V crashed Live 11.3.43 twice when loaded from this set (2026-11-29), so drag it on by hand from the browser (steps below).


**Patch steps**

1. Load Mellotron V (not saved in this set, no Live-saved example to copy) and pick the Init preset. [START]
2. Tape bank (left and right): Flute (or 3 Violins). Volume about 75%. [START]
3. Wow and flutter: wow 25%, flutter 20%. [START]
4. Tone: tape-head high cut at about 6 kHz, bass at neutral. [START]
5. Release: 600 ms (tape stop feel), attack 0 (tape start is automatic). [START]

**Effect chain already on the track (after the instrument)**

- EQ Eight: band 1 high-pass 12 dB 120 Hz, Q 0.71; band 2 bell 400 Hz, -1.5 dB, Q 1; band 3 low-pass 12 dB 6500 Hz, Q 0.71; other bands off. [START]
- Chorus-Ensemble: mode Vibrato, rate 0.3 Hz, amount 30%, feedback 0%, width 100%, dry/wet 30%. [START]
- Reverb: decay 3000 ms, pre-delay 20 ms, room size 70, diffuse level 0.8 (the Diffuse slider), reflect 1.0, direct 1.0, high shelf 5500 Hz. Live's Reverb has no plate model, so 'plate-style' means short pre-delay, dense, shelf-damped. [START]

**MIDI clip**

One 8-bar clip in the first slot, named 'Road to Somewhere sus_pad 8 bars @80bpm E minor': two-stage pad, open sus chord then full triad in each bar. Original generic pattern, [START].


**Macro mapping suggestions [START]**

- Macro 1 = Mellotron V volume
- Macro 2 = Mellotron V wow/flutter
- Macro 3 = Chorus-Ensemble or Phaser Amount
- Macro 4 = Reverb Diffuse level

#### Track: 7th Tree Road to Somewhere - plucked sample (Simpler, load by hand)

Status: A native Simpler is on the track with a multisample loaded.


**Patch steps**

1. A Simpler is already on the track with a multisample (Puremagnetik Crumar Clavichord, 17 zones, short envelope). To swap it, drag your own recorded or licensed sample onto it, do NOT use a sample from the records. [START]
2. Sample idea: a single plucked note you record yourself (nylon string or kalimba), root note E3. [START]
3. Simpler: Classic mode, attack 0 / decay 350 ms / sustain 0% / release 120 ms, filter low-pass 4 kHz, voices 4, retrigger on. [START]

**Effect chain already on the track (after the instrument)**

- EQ Eight: band 1 high-pass 12 dB 150 Hz, Q 0.71; band 2 high shelf 7500 Hz, +1.5 dB, Q 0.7; other bands off. [START]
- Echo: sync off, left 562.5 ms, right 596 ms, feedback 30%, high-pass 250 Hz, low-pass 6000 Hz, dry/wet 25%, ducking off. [START]
- Reverb: decay 1600 ms, pre-delay 8 ms, room size 40, diffuse level 0.5 (the Diffuse slider), reflect 1.0, direct 1.0, high shelf 5500 Hz. Live's Reverb has no plate model, so 'plate-style' means short pre-delay, dense, shelf-damped. [START]

**MIDI clip**

One 8-bar clip in the first slot, named 'Road to Somewhere pluck 8 bars @80bpm E minor': six-note plucked pattern per bar over the chord. Original generic pattern, [START].


**Macro mapping suggestions [START]**

- Macro 1 = Simpler filter frequency
- Macro 2 = Simpler Release
- Macro 3 = Echo Dry/Wet
- Macro 4 = Reverb Diffuse level

### 05 Eat Yourself

Suggested tempo [START]: 104 BPM. Key feel [START]: A minor. Chord form [START]: Am | Dm | G | F | Am | Dm | G | F (bars 1 to 8, one chord per bar). Feel: driving folk-pop, guitar strums and a bowed cello line. Rack folder when saving: Goldfrapp V2.


#### Track: 7th Tree Eat Yourself - guitar (record here)

Status: Audio track, no clip. Record here.


**Recording steps**

1. Arm this audio track, input 1 (mono), microphone about 15 cm from the 12th fret. [START]
2. Record: acoustic guitar, eighth-note strum on Am, Dm, G, F. Play the 8-bar chord form shown for this song at the suggested tempo, with the metronome on. [START]
3. Record level: peaks near -12 dBFS, 48 kHz, 24-bit. [START]
4. Record 3 takes, keep the best, comp by hand. [START]

**Effect chain already on the track (after the instrument)**

- EQ Eight: band 1 high-pass 12 dB 90 Hz, Q 0.71; band 2 bell 260 Hz, -2 dB, Q 1; band 3 high shelf 9000 Hz, +1.5 dB, Q 0.7; other bands off. [START]
- Compressor: threshold -22 dB, ratio 2.5:1, attack 12 ms, release 140 ms, make-up 2 dB. [START]
- Chorus-Ensemble: mode Classic, rate 0.7 Hz, amount 30%, feedback 0%, width 100%, dry/wet 20%. [START]
- Reverb: decay 1400 ms, pre-delay 10 ms, room size 35, diffuse level 0.4 (the Diffuse slider), reflect 1.0, direct 1.0, high shelf 5500 Hz. Live's Reverb has no plate model, so 'plate-style' means short pre-delay, dense, shelf-damped. [START]

**Macro mapping suggestions [START]**

- Macro 1 = Compressor Threshold
- Macro 2 = EQ Eight high-shelf gain
- Macro 3 = Echo/Chorus Dry/Wet
- Macro 4 = Reverb Diffuse level

#### Track: 7th Tree Eat Yourself - Crumar cello

Status: ST Crumar Cello (a Live 11 Simpler from Nostalgia Goldfrapp 001) is already loaded on the track.


**Patch steps**

1. ST Crumar Cello (Live 11 Simpler from Nostalgia Goldfrapp 001) is already loaded on the track, do not load a string plugin. Needed sound: a warm solo cello or string-machine cello, attack 80 ms, release 400 ms. [START]
2. Adjust the Simpler: attack about 80 ms, release about 400 ms. Keep its saved filter setting and raise the filter cutoff only if the top end sounds dull; the remaining tone shaping is the EQ Eight below. [START]

**Effect chain already on the track (after the instrument)**

- EQ Eight: band 1 high-pass 12 dB 70 Hz, Q 0.71; band 2 bell 200 Hz, +1 dB, Q 1; band 3 low-pass 12 dB 5500 Hz, Q 0.71; other bands off. [START]
- Chorus-Ensemble: mode Ensemble, rate 0.45 Hz, amount 40%, feedback 0%, width 100%, dry/wet 35%. [START]
- Reverb: decay 2000 ms, pre-delay 15 ms, room size 55, diffuse level 0.6 (the Diffuse slider), reflect 1.0, direct 1.0, high shelf 5500 Hz. Live's Reverb has no plate model, so 'plate-style' means short pre-delay, dense, shelf-damped. [START]

**MIDI clip**

One 8-bar clip in the first slot, named 'Eat Yourself cello 8 bars @104bpm A minor': root, fifth, third quarter-note line per bar. Original generic pattern, [START].


**Macro mapping suggestions [START]**

- Macro 1 = Simpler filter frequency
- Macro 2 = Simpler Release
- Macro 3 = Echo Dry/Wet
- Macro 4 = Reverb Diffuse level

### 06 Some People

Suggested tempo [START]: 112 BPM. Key feel [START]: D major. Chord form [START]: D | Bm | G | A | D | Bm | G | A (bars 1 to 8, one chord per bar). Feel: buoyant pop: plucked poly synth over string-machine pad. Rack folder when saving: Goldfrapp V2.


#### Track: 7th Tree Some People - Prophet V3

Status: Prophet V3 is inserted at its default state.


**Patch steps**

1. Load Prophet V3. Select the Init (default) preset so the panel is neutral. [START]
2. Oscillator A: Pulse 35%. Oscillator B: Saw, B fine-tune +6 cents against A. [START]
3. Mixer: Osc A 100%, Osc B 80%, noise 0%. [START]
4. Filter: low-pass 24 dB, cutoff about 3000 Hz, resonance 18%, envelope amount 55%, key tracking 50%. [START]
5. Filter envelope: A 2 / D 220 / S 10% / R 250 ms. [START]
6. Amp envelope: A 3 / D 260 / S 25% / R 300 ms. [START]
7. LFO: Triangle 5 Hz, pulse width 15%. [START]
8. Poly-Mod off. Voice mode: Poly. [START]
9. Plugin FX section (if your version shows one): Chorus about 25%. Leave Live's own chain in the track for the rest. [START]

**Effect chain already on the track (after the instrument)**

- EQ Eight: band 1 high-pass 12 dB 170 Hz, Q 0.71; band 2 bell 2800 Hz, +1.5 dB, Q 0.9; band 3 high shelf 9000 Hz, +1 dB, Q 0.7; other bands off. [START]
- Chorus-Ensemble: mode Classic, rate 0.9 Hz, amount 40%, feedback 0%, width 100%, dry/wet 35%. [START]
- Echo: sync off, left 401.8 ms, right 426 ms, feedback 28%, high-pass 220 Hz, low-pass 6500 Hz, dry/wet 20%, ducking off. [START]
- Reverb: decay 1800 ms, pre-delay 12 ms, room size 45, diffuse level 0.5 (the Diffuse slider), reflect 1.0, direct 1.0, high shelf 5500 Hz. Live's Reverb has no plate model, so 'plate-style' means short pre-delay, dense, shelf-damped. [START]

**MIDI clip**

One 8-bar clip in the first slot, named 'Some People pluck 8 bars @112bpm D major': six-note plucked pattern per bar over the chord. Original generic pattern, [START].


**Macro mapping suggestions [START]**

- Macro 1 = Prophet V3 filter cutoff
- Macro 2 = Prophet V3 filter resonance
- Macro 3 = Chorus-Ensemble Amount
- Macro 4 = Reverb Diffuse level

#### Track: 7th Tree Some People - Solina

Status: ST Solina Viola (a Live 11 Simpler from Nostalgia Goldfrapp 001) is already loaded on the track.


**Patch steps**

1. ST Solina Viola (Live 11 Simpler from Nostalgia Goldfrapp 001) is already loaded on the track, do not load a string plugin. Needed sound: a string-ensemble pad (Solina-style): saw ensemble, attack 120 ms, release 600 ms. [START]
2. Adjust the Simpler: attack about 120 ms, release about 600 ms. Keep its saved filter setting and raise the filter cutoff only if the top end sounds dull; the remaining tone shaping is the EQ Eight below. [START]

**Effect chain already on the track (after the instrument)**

- EQ Eight: band 1 high-pass 12 dB 160 Hz, Q 0.71; band 2 bell 500 Hz, -1.5 dB, Q 1; band 3 high shelf 8000 Hz, +1 dB, Q 0.7; other bands off. [START]
- Chorus-Ensemble: mode Ensemble, rate 0.5 Hz, amount 50%, feedback 0%, width 100%, dry/wet 50%. [START]
- Phaser-Flanger: Phaser mode, Hz rate (sync off) 0.25 Hz, amount 40%, feedback 30%, notches 4, center 1000 Hz, dry/wet 35%. [START]
- Reverb: decay 2200 ms, pre-delay 20 ms, room size 60, diffuse level 0.6 (the Diffuse slider), reflect 1.0, direct 1.0, high shelf 5500 Hz. Live's Reverb has no plate model, so 'plate-style' means short pre-delay, dense, shelf-damped. [START]

**MIDI clip**

One 8-bar clip in the first slot, named 'Some People pad 8 bars @112bpm D major': held triads with a 7th, one chord per bar. Original generic pattern, [START].


**Macro mapping suggestions [START]**

- Macro 1 = Simpler filter frequency
- Macro 2 = Simpler Release
- Macro 3 = Echo Dry/Wet
- Macro 4 = Reverb Diffuse level

### 07 A&E

Suggested tempo [START]: 90 BPM. Key feel [START]: E minor. Chord form [START]: Em | G | C | D | Em | G | C | D (bars 1 to 8, one chord per bar). Feel: dark acoustic folk with a rubbery synth chord bed. Rack folder when saving: Goldfrapp V2.


#### Track: 7th Tree A&E - guitar (record here)

Status: Audio track, no clip. Record here.


**Recording steps**

1. Arm this audio track, input 1 (mono), microphone about 15 cm from the 12th fret. [START]
2. Record: acoustic guitar fingerstyle arpeggio on Em, G, C, D. Play the 8-bar chord form shown for this song at the suggested tempo, with the metronome on. [START]
3. Record level: peaks near -12 dBFS, 48 kHz, 24-bit. [START]
4. Record 3 takes, keep the best, comp by hand. [START]

**Effect chain already on the track (after the instrument)**

- EQ Eight: band 1 high-pass 12 dB 90 Hz, Q 0.71; band 2 bell 300 Hz, -2 dB, Q 1; band 3 high shelf 8500 Hz, +1.5 dB, Q 0.7; other bands off. [START]
- Compressor: threshold -24 dB, ratio 2.5:1, attack 15 ms, release 160 ms, make-up 2 dB. [START]
- Saturator: drive 2 dB, output -1 dB, dry/wet 30%, curve as in the Core Library 'A Bit Warmer' preset. [START]
- Reverb: decay 1500 ms, pre-delay 10 ms, room size 35, diffuse level 0.4 (the Diffuse slider), reflect 1.0, direct 1.0, high shelf 5500 Hz. Live's Reverb has no plate model, so 'plate-style' means short pre-delay, dense, shelf-damped. [START]

**Macro mapping suggestions [START]**

- Macro 1 = Compressor Threshold
- Macro 2 = EQ Eight high-shelf gain
- Macro 3 = Echo/Chorus Dry/Wet
- Macro 4 = Reverb Diffuse level

#### Track: 7th Tree A&E - Jup-8 V4

Status: Jup-8 V4 is already inserted on the track at its default (init) state. Do not load it again.


**Patch steps**

1. Jup-8 V4 is already on the track at its init (default) patch, so do not load it. Open its panel and set the following, starting from that init state. [START]
2. DCO-1: Pulse 40%. DCO-2: Saw, +4 cents. Cross-mod off. [START]
3. HPF 2 of 10. VCF: low-pass 24 dB, cutoff about 1800 Hz, resonance 25%, ENV-1 amount 35%. [START]
4. ENV-2 (amp): A 25 / D 500 / S 75% / R 500 ms. ENV-1 (filter): A 20 / D 500 / S 40% / R 500 ms. [START]
5. LFO: Triangle 4 Hz, delay 500 ms, pitch depth 3%. [START]
6. Key mode: Whole, poly. [START]
7. Plugin effect: Chorus I. [START]

**Effect chain already on the track (after the instrument)**

- EQ Eight: band 1 high-pass 12 dB 200 Hz, Q 0.71; band 2 bell 1500 Hz, +1 dB, Q 0.9; band 3 low-pass 12 dB 7000 Hz, Q 0.71; other bands off. [START]
- Chorus-Ensemble: mode Ensemble, rate 0.7 Hz, amount 40%, feedback 0%, width 100%, dry/wet 40%. [START]
- Echo: sync off, left 500 ms, right 530 ms, feedback 30%, high-pass 250 Hz, low-pass 5500 Hz, dry/wet 22%, ducking off. [START]
- Reverb: decay 2000 ms, pre-delay 12 ms, room size 50, diffuse level 0.55 (the Diffuse slider), reflect 1.0, direct 1.0, high shelf 5500 Hz. Live's Reverb has no plate model, so 'plate-style' means short pre-delay, dense, shelf-damped. [START]

**MIDI clip**

One 8-bar clip in the first slot, named 'A&E keys 8 bars @90bpm E minor': off-beat chord comp with 7ths. Original generic pattern, [START].


**Macro mapping suggestions [START]**

- Macro 1 = Jup-8 V4 VCF cutoff
- Macro 2 = Jup-8 V4 VCF resonance
- Macro 3 = Chorus-Ensemble Amount
- Macro 4 = Reverb Diffuse level

### 08 Cologne Cerrone Houdini

Suggested tempo [START]: 120 BPM. Key feel [START]: F# minor. Chord form [START]: F#m | D | Bm | E | F#m | D | Bm | E (bars 1 to 8, one chord per bar). Feel: disco pulse: octave bass and staccato string-machine chords. Rack folder when saving: Goldfrapp V2.


#### Track: 7th Tree Cologne Cerrone Houdini - Mini V3

Status: Mini V3 is inserted at its default state.


**Patch steps**

1. Load Mini V3 and pick the Init preset. [START]
2. Oscillator 1: Saw, range 8'. [START]
3. Oscillator 2: Saw, range 8', +6 cents. [START]
4. Oscillator 3: Square, range 16'. [START]
5. Mixer: Osc1 8, Osc2 6, Osc3 7, noise off. [START]
6. Filter: cutoff about 800 Hz, emphasis 4 of 10, contour amount 6 of 10, keyboard tracking 1/3. [START]
7. Filter contour: A 0 / D 180 / S 2 (of 10). [START]
8. Loudness contour: A 0 / D 180 / S 4 (of 10). [START]
9. Glide off. [START]
10. Modulation: Mod wheel to pitch, LFO triangle 5 Hz, depth low. [START]

**Effect chain already on the track (after the instrument)**

- Saturator: drive 3.5 dB, output -1 dB, dry/wet 50%, curve as in the Core Library 'A Bit Warmer' preset. [START]
- EQ Eight: band 1 high-pass 12 dB 40 Hz, Q 0.71; band 2 bell 100 Hz, +1.5 dB, Q 1; band 3 low-pass 12 dB 3800 Hz, Q 0.71; other bands off. [START]
- Compressor: threshold -18 dB, ratio 3:1, attack 8 ms, release 80 ms, make-up 2 dB. [START]

**MIDI clip**

One 8-bar clip in the first slot, named 'Cologne Cerrone Houdini bass_eighth 8 bars @120bpm F# minor': octave eighth-note bass. Original generic pattern, [START].


**Macro mapping suggestions [START]**

- Macro 1 = Mini V3 filter cutoff
- Macro 2 = Mini V3 filter emphasis
- Macro 3 = Mini V3 contour amount
- Macro 4 = Saturator Drive

#### Track: 7th Tree Cologne Cerrone Houdini - string ensemble

Status: ST RS09 Str Hi Ens (a Live 11 Simpler from Nostalgia Goldfrapp 001) is already loaded on the track.


**Patch steps**

1. ST RS09 Str Hi Ens (Live 11 Simpler from Nostalgia Goldfrapp 001) is already loaded on the track, do not load a string plugin. Needed sound: a string ensemble with a fast attack (about 10 ms) and 200 ms release, for staccato chords. [START]
2. Adjust the Simpler: attack about 10 ms, release about 200 ms. Keep its saved filter setting and raise the filter cutoff only if the top end sounds dull; the remaining tone shaping is the EQ Eight below. [START]

**Effect chain already on the track (after the instrument)**

- EQ Eight: band 1 high-pass 12 dB 180 Hz, Q 0.71; band 2 bell 700 Hz, -1 dB, Q 1; band 3 high shelf 9000 Hz, +1.5 dB, Q 0.7; other bands off. [START]
- Chorus-Ensemble: mode Ensemble, rate 0.6 Hz, amount 50%, feedback 0%, width 100%, dry/wet 50%. [START]
- Phaser-Flanger: Phaser mode, Hz rate (sync off) 0.3 Hz, amount 35%, feedback 30%, notches 4, center 1100 Hz, dry/wet 30%. [START]
- Reverb: decay 1600 ms, pre-delay 10 ms, room size 45, diffuse level 0.5 (the Diffuse slider), reflect 1.0, direct 1.0, high shelf 5500 Hz. Live's Reverb has no plate model, so 'plate-style' means short pre-delay, dense, shelf-damped. [START]

**MIDI clip**

One 8-bar clip in the first slot, named 'Cologne Cerrone Houdini stab 8 bars @120bpm F# minor': short chord stabs on beats 1, 2.5 and 4. Original generic pattern, [START].


**Macro mapping suggestions [START]**

- Macro 1 = Simpler filter frequency
- Macro 2 = Simpler Release
- Macro 3 = Echo Dry/Wet
- Macro 4 = Reverb Diffuse level

### 09 Caravan Girl

Suggested tempo [START]: 124 BPM. Key feel [START]: A major. Chord form [START]: A | D | F#m | E | A | D | F#m | E (bars 1 to 8, one chord per bar). Feel: dance-pop: arpeggiated synth over a four-on-the-floor kit. Rack folder when saving: Goldfrapp V2.


#### Track: 7th Tree Caravan Girl - Jup-8 V4

Status: Jup-8 V4 is already inserted on the track at its default (init) state. Do not load it again.


**Patch steps**

1. Jup-8 V4 is already on the track at its init (default) patch, so do not load it. Open its panel and set the following, starting from that init state. [START]
2. DCO-1: Saw, range 8'. DCO-2: Pulse 25%, +6 cents. Cross-mod off. [START]
3. HPF 3 of 10. VCF: low-pass 24 dB, cutoff about 4000 Hz, resonance 15%, ENV-1 amount 50%. [START]
4. ENV-2 (amp): A 2 / D 220 / S 50% / R 220 ms. ENV-1 (filter): A 20 / D 500 / S 40% / R 500 ms. [START]
5. LFO: Triangle 5 Hz, pitch depth 2%. [START]
6. Key mode: Whole, poly. [START]
7. Plugin effect: Chorus I. [START]
8. Arpeggiator inside Jup-8 V4 is not needed, the MIDI clip already plays 16th notes. [START]

**Effect chain already on the track (after the instrument)**

- EQ Eight: band 1 high-pass 12 dB 200 Hz, Q 0.71; band 2 bell 2500 Hz, +1.5 dB, Q 0.9; band 3 high shelf 10000 Hz, +1.5 dB, Q 0.7; other bands off. [START]
- Chorus-Ensemble: mode Ensemble, rate 1 Hz, amount 40%, feedback 0%, width 100%, dry/wet 40%. [START]
- Echo: sync off, left 362.9 ms, right 385 ms, feedback 32%, high-pass 260 Hz, low-pass 7000 Hz, dry/wet 25%, ducking off. [START]
- Reverb: decay 1600 ms, pre-delay 10 ms, room size 45, diffuse level 0.5 (the Diffuse slider), reflect 1.0, direct 1.0, high shelf 5500 Hz. Live's Reverb has no plate model, so 'plate-style' means short pre-delay, dense, shelf-damped. [START]

**MIDI clip**

One 8-bar clip in the first slot, named 'Caravan Girl arp 8 bars @124bpm A major': eighth-note up-down arpeggio of each chord. Original generic pattern, [START].


**Macro mapping suggestions [START]**

- Macro 1 = Jup-8 V4 VCF cutoff
- Macro 2 = Jup-8 V4 VCF resonance
- Macro 3 = Chorus-Ensemble Amount
- Macro 4 = Reverb Diffuse level

#### Track: 7th Tree Caravan Girl - Drum Rack (V2 Dusty Break rack)

Status: Dummy Dusty Break V2 drum rack is inserted.


**Patch steps**

1. The Dummy Dusty Break V2 drum rack is loaded as a stand-in kit (6 synthesized one-shots). Replace pads with your own kick/snare/hat samples if you want a bigger dance kit. [START]
2. Pads: C1 kick, D1 snare, E1 rim, F1 closed hat, G1 open hat, A1 perc. [START]

**Effect chain already on the track (after the instrument)**

- Saturator: drive 3 dB, output -1 dB, dry/wet 40%, curve as in the Core Library 'A Bit Warmer' preset. [START]
- EQ Eight: band 1 high-pass 12 dB 35 Hz, Q 0.71; band 2 bell 300 Hz, -1.5 dB, Q 1; band 3 high shelf 9000 Hz, +1.5 dB, Q 0.7; other bands off. [START]
- Compressor: threshold -16 dB, ratio 3:1, attack 10 ms, release 90 ms, make-up 2 dB. [START]

**MIDI clip**

One 8-bar clip in the first slot, named 'Caravan Girl drums_disco 8 bars @124bpm A major': four-on-the-floor kit, offbeat open hat. Original generic pattern, [START].


**Macro mapping suggestions [START]**

- Macro 1 = Saturator Drive
- Macro 2 = Compressor Threshold
- Macro 3 = EQ Eight band 3 gain (high shelf)
- Macro 4 = Drum Rack volume

## Dummy (Portishead)


### 03 Strangers

Suggested tempo [START]: 92 BPM. Key feel [START]: F# minor. Chord form [START]: F#m | D | E | C#m | F#m | D | E | C#m (bars 1 to 8, one chord per bar). Feel: moody broken beat, a clean guitar line over a dusty kit. Rack folder when saving: Portishead V2.


#### Track: Dummy Strangers - guitar (record here)

Status: Audio track, no clip. Record here.


**Recording steps**

1. Arm this audio track, input 1 (mono), direct from the interface. [START]
2. Record: clean electric guitar DI, single-note and dyad line over F#m, D, E, C#m (play slowly, long notes), neck pickup. Play the 8-bar chord form shown for this song at the suggested tempo, with the metronome on. [START]
3. Record level: peaks near -12 dBFS, 48 kHz, 24-bit. [START]
4. Record 3 takes, keep the best, comp by hand. [START]

**Effect chain already on the track (after the instrument)**

- EQ Eight: band 1 high-pass 12 dB 100 Hz, Q 0.71; band 2 bell 400 Hz, -1.5 dB, Q 1; band 3 low-pass 12 dB 6500 Hz, Q 0.71; other bands off. [START]
- Compressor: threshold -22 dB, ratio 3:1, attack 20 ms, release 200 ms, make-up 3 dB. [START]
- Saturator: drive 3 dB, output -1 dB, dry/wet 35%, curve as in the Core Library 'A Bit Warmer' preset. [START]
- Echo: sync off, left 489.1 ms, right 518 ms, feedback 25%, high-pass 300 Hz, low-pass 4500 Hz, dry/wet 22%, ducking off. [START]
- Reverb: decay 2200 ms, pre-delay 15 ms, room size 50, diffuse level 0.55 (the Diffuse slider), reflect 1.0, direct 1.0, high shelf 5500 Hz. Live's Reverb has no plate model, so 'plate-style' means short pre-delay, dense, shelf-damped. [START]

**Macro mapping suggestions [START]**

- Macro 1 = Compressor Threshold
- Macro 2 = EQ Eight high-shelf gain
- Macro 3 = Echo/Chorus Dry/Wet
- Macro 4 = Reverb Diffuse level

#### Track: Dummy Strangers - Drum Rack (V2 Dusty Break rack)

Status: Dummy Dusty Break V2 drum rack is inserted.


**Patch steps**

1. The Dummy Dusty Break V2 drum rack is loaded (soft kick, dusty snare, rim, closed and open hats, vinyl kick). [START]
2. Pads: C1 kick, D1 snare, E1 rim, F1 closed hat, G1 open hat, A1 perc. [START]

**Effect chain already on the track (after the instrument)**

- Saturator: drive 4 dB, output -1 dB, dry/wet 50%, curve as in the Core Library 'A Bit Warmer' preset. [START]
- EQ Eight: band 1 high-pass 12 dB 35 Hz, Q 0.71; band 2 bell 250 Hz, -1.5 dB, Q 1; band 3 low-pass 12 dB 8500 Hz, Q 0.71; other bands off. [START]
- Compressor: threshold -18 dB, ratio 3.5:1, attack 10 ms, release 100 ms, make-up 3 dB. [START]

**MIDI clip**

One 8-bar clip in the first slot, named 'Strangers drums_trip 8 bars @92bpm F# minor': slow broken beat with ghost rim and sparse hats. Original generic pattern, [START].


**Macro mapping suggestions [START]**

- Macro 1 = Saturator Drive
- Macro 2 = Compressor Threshold
- Macro 3 = EQ Eight band 3 gain (high shelf)
- Macro 4 = Drum Rack volume

### 04 It Could Be Sweet

Suggested tempo [START]: 72 BPM. Key feel [START]: Eb major. Chord form [START]: Eb | Cm | Fm | Bb | Eb | Cm | Fm | Bb (bars 1 to 8, one chord per bar). Feel: slow late-night electric piano ballad. Rack folder when saving: Portishead V2.


#### Track: Dummy It Could Be Sweet - Rhodes-style (native Electric)

Status: Native Live Electric (preset E-Piano MKI Dirty) is inserted as the Rhodes-style piano.


**Patch steps**

1. The native Live 11 Electric device is already loaded (preset E-Piano MKI Dirty). Adjust the Electric panel as follows, then leave it alone. [START]
2. Rhodes-style: Electric device, Mallet stiffness 35%, Mallet force 55%, Fork tine color 60%, Fork tone 40%, Pickup symmetry 50%, Damper tone 60%, Pickup distance 35%. [START]
3. The slow movement comes from the Phaser device in the Live chain (0.18 Hz), nothing else to set on the Electric panel. [START]

**Effect chain already on the track (after the instrument)**

- EQ Eight: band 1 high-pass 12 dB 100 Hz, Q 0.71; band 2 bell 500 Hz, -1.5 dB, Q 1; band 3 low-pass 12 dB 5500 Hz, Q 0.71; other bands off. [START]
- Phaser-Flanger: Phaser mode, Hz rate (sync off) 0.18 Hz, amount 35%, feedback 30%, notches 4, center 900 Hz, dry/wet 30%. [START]
- Saturator: drive 2 dB, output -1 dB, dry/wet 30%, curve as in the Core Library 'A Bit Warmer' preset. [START]
- Echo: sync off, left 625 ms, right 662 ms, feedback 28%, high-pass 250 Hz, low-pass 4500 Hz, dry/wet 22%, ducking off. [START]
- Reverb: decay 2600 ms, pre-delay 18 ms, room size 60, diffuse level 0.65 (the Diffuse slider), reflect 1.0, direct 1.0, high shelf 5500 Hz. Live's Reverb has no plate model, so 'plate-style' means short pre-delay, dense, shelf-damped. [START]

**MIDI clip**

One 8-bar clip in the first slot, named 'It Could Be Sweet keys_slow 8 bars @72bpm Eb major': slow chord comp, two hits per bar. Original generic pattern, [START].


**Macro mapping suggestions [START]**

- Macro 1 = Electric Mallet Stiffness
- Macro 2 = Electric Fork Tone
- Macro 3 = Phaser Amount
- Macro 4 = Reverb Diffuse level

### 06 It's a Fire

Suggested tempo [START]: 78 BPM. Key feel [START]: C minor. Chord form [START]: Cm | Fm | Ab | Gm | Cm | Fm | Ab | Gm (bars 1 to 8, one chord per bar). Feel: smoky organ chords with a rotary swirl. Rack folder when saving: Portishead V2.


#### Track: Dummy It's a Fire - Waterfall B3

Status: UADx Waterfall B3 Organ is already inserted on the track at its default (init) state. Do not load it again.


**Patch steps**

1. UADx Waterfall B3 Organ is already on the track at its init (default) patch, so do not load it. Open its panel and set the following, starting from that init state. [START]
2. Drawbars (16', 5 1/3', 8', 4', 2 2/3', 2', 1 3/5', 1 1/3', 1'): 88 8000 000. [START]
3. Percussion: Off. Vibrato off. [START]
4. Rotary speaker: Slow. Drive about 35%. [START]
5. Key click on, low. [START]
6. Reverb inside the plugin: off (use the Live reverb in the track). [START]

**Effect chain already on the track (after the instrument)**

- EQ Eight: band 1 high-pass 12 dB 90 Hz, Q 0.71; band 2 bell 450 Hz, -1.5 dB, Q 1; band 3 low-pass 12 dB 6500 Hz, Q 0.71; other bands off. [START]
- Saturator: drive 3 dB, output -1 dB, dry/wet 40%, curve as in the Core Library 'A Bit Warmer' preset. [START]
- Chorus-Ensemble: mode Vibrato, rate 0.4 Hz, amount 30%, feedback 0%, width 100%, dry/wet 25%. [START]
- Reverb: decay 2400 ms, pre-delay 15 ms, room size 55, diffuse level 0.6 (the Diffuse slider), reflect 1.0, direct 1.0, high shelf 5500 Hz. Live's Reverb has no plate model, so 'plate-style' means short pre-delay, dense, shelf-damped. [START]

**MIDI clip**

One 8-bar clip in the first slot, named 'It's a Fire keys 8 bars @78bpm C minor': off-beat chord comp with 7ths. Original generic pattern, [START].


**Macro mapping suggestions [START]**

- Macro 1 = Waterfall B3 drive
- Macro 2 = Waterfall B3 rotary speed
- Macro 3 = Saturator Drive
- Macro 4 = Reverb Diffuse level

### 07 Numb

Suggested tempo [START]: 86 BPM. Key feel [START]: D minor. Chord form [START]: Dm | Bb | F | C | Dm | Bb | F | C (bars 1 to 8, one chord per bar). Feel: low organ pad plus a looped sample bed. Rack folder when saving: Portishead V2.


#### Track: Dummy Numb - Waterfall B3

Status: UADx Waterfall B3 Organ is already inserted on the track at its default (init) state. Do not load it again.


**Patch steps**

1. UADx Waterfall B3 Organ is already on the track at its init (default) patch, so do not load it. Open its panel and set the following, starting from that init state. [START]
2. Drawbars (16', 5 1/3', 8', 4', 2 2/3', 2', 1 3/5', 1 1/3', 1'): 80 8000 000. [START]
3. Percussion: Off. Vibrato off. [START]
4. Rotary speaker: Slow. Drive about 25%. [START]
5. Key click on, low. [START]
6. Reverb inside the plugin: off (use the Live reverb in the track). [START]

**Effect chain already on the track (after the instrument)**

- EQ Eight: band 1 high-pass 12 dB 70 Hz, Q 0.71; band 2 bell 350 Hz, -2 dB, Q 1; band 3 low-pass 12 dB 5000 Hz, Q 0.71; other bands off. [START]
- Saturator: drive 2.5 dB, output -1 dB, dry/wet 35%, curve as in the Core Library 'A Bit Warmer' preset. [START]
- Reverb: decay 2800 ms, pre-delay 20 ms, room size 60, diffuse level 0.7 (the Diffuse slider), reflect 1.0, direct 1.0, high shelf 5500 Hz. Live's Reverb has no plate model, so 'plate-style' means short pre-delay, dense, shelf-damped. [START]

**MIDI clip**

One 8-bar clip in the first slot, named 'Numb pad 8 bars @86bpm D minor': held triads with a 7th, one chord per bar. Original generic pattern, [START].


**Macro mapping suggestions [START]**

- Macro 1 = Waterfall B3 drive
- Macro 2 = Waterfall B3 rotary speed
- Macro 3 = Saturator Drive
- Macro 4 = Reverb Diffuse level

#### Track: Dummy Numb - sample bed (Simpler, load by hand)

Status: A native Simpler is on the track with a multisample loaded.


**Patch steps**

1. A Simpler is already on the track with a multisample (Puremagnetik RS-09 Organ 1 Dry, 9 zones). To swap it, drag your own recorded or licensed sample onto it, do NOT use a sample from the records. [START]
2. Sample idea: a recorded noise or string-scrape note of your own, root D3. [START]
3. Simpler: Classic mode, loop on with a short crossfade, attack 5 ms / decay 600 / sustain 40% / release 400 ms, filter low-pass 3 kHz. [START]

**Effect chain already on the track (after the instrument)**

- EQ Eight: band 1 high-pass 12 dB 200 Hz, Q 0.71; band 2 low-pass 12 dB 4500 Hz, Q 0.71; other bands off. [START]
- Echo: sync off, left 523.3 ms, right 555 ms, feedback 30%, high-pass 300 Hz, low-pass 4000 Hz, dry/wet 25%, ducking off. [START]
- Reverb: decay 1800 ms, pre-delay 12 ms, room size 45, diffuse level 0.5 (the Diffuse slider), reflect 1.0, direct 1.0, high shelf 5500 Hz. Live's Reverb has no plate model, so 'plate-style' means short pre-delay, dense, shelf-damped. [START]

**MIDI clip**

One 8-bar clip in the first slot, named 'Numb pluck 8 bars @86bpm D minor': six-note plucked pattern per bar over the chord. Original generic pattern, [START].


**Macro mapping suggestions [START]**

- Macro 1 = Simpler filter frequency
- Macro 2 = Simpler Release
- Macro 3 = Echo Dry/Wet
- Macro 4 = Reverb Diffuse level

### 08 Roads

Suggested tempo [START]: 68 BPM. Key feel [START]: G minor. Chord form [START]: Gm | Eb | Cm | F | Gm | Eb | Cm | F (bars 1 to 8, one chord per bar). Feel: bare, slow Rhodes with held strings. Rack folder when saving: Portishead V2.


#### Track: Dummy Roads - Rhodes-style (native Electric)

Status: Native Live Electric (preset E-Piano MKI Dirty) is inserted as the Rhodes-style piano.


**Patch steps**

1. The native Live 11 Electric device is already loaded (preset E-Piano MKI Dirty). Adjust the Electric panel as follows, then leave it alone. [START]
2. Rhodes-style: Electric device, Mallet stiffness 35%, Mallet force 55%, Fork tine color 60%, Fork tone 40%, Pickup symmetry 50%, Damper tone 60%, Pickup distance 35%. [START]
3. Tremolo 4 Hz (spec range 3 to 5 Hz), depth 50% (spec range 40 to 60%): done by the Auto Pan device on the track (phase 0, sine). Low-pass at 5 kHz (spec) is band 3 of EQ Eight. Plate-style reverb 2 s (spec) is the Reverb device. If you load Wurli V2 instead of the native Electric, use its own tremolo at the same rate and depth and bypass Auto Pan. [SPEC]

**Effect chain already on the track (after the instrument)**

- EQ Eight: band 1 high-pass 12 dB 90 Hz, Q 0.71; band 2 bell 500 Hz, -1.5 dB, Q 1; band 3 low-pass 12 dB 5000 Hz, Q 0.71; other bands off. [START]
- Auto Pan used as tremolo: sine LFO, rate 4 Hz (Hz mode, not synced), amount 50%, phase 0 so both channels pulse together. [START]
- Saturator: drive 2 dB, output -1 dB, dry/wet 30%, curve as in the Core Library 'A Bit Warmer' preset. [START]
- Reverb: decay 2000 ms, pre-delay 15 ms, room size 50, diffuse level 0.65 (the Diffuse slider), reflect 1.0, direct 1.0, high shelf 5500 Hz. Live's Reverb has no plate model, so 'plate-style' means short pre-delay, dense, shelf-damped. [START]

**MIDI clip**

One 8-bar clip in the first slot, named 'Roads keys_slow 8 bars @68bpm G minor': slow chord comp, two hits per bar. Original generic pattern, [START].


**Macro mapping suggestions [START]**

- Macro 1 = Electric Mallet Stiffness
- Macro 2 = Electric Fork Tone
- Macro 3 = Phaser Amount
- Macro 4 = Reverb Diffuse level

#### Track: Dummy Roads - chamber strings

Status: ST VP330 Voice Layered Ens (a Live 11 Simpler from Nostalgia Goldfrapp 001) is already loaded on the track.


**Patch steps**

1. ST VP330 Voice Layered Ens (Live 11 Simpler from Nostalgia Goldfrapp 001) is already loaded on the track, do not load a string plugin. Needed sound: soft chamber strings, slow attack (about 300 ms), release 1 s. [START]
2. Adjust the Simpler: attack about 300 ms, release about 1 s. Keep its saved filter setting and raise the filter cutoff only if the top end sounds dull; the remaining tone shaping is the EQ Eight below. [START]

**Effect chain already on the track (after the instrument)**

- EQ Eight: band 1 high-pass 12 dB 130 Hz, Q 0.71; band 2 bell 350 Hz, -2 dB, Q 1; band 3 high shelf 8000 Hz, +1 dB, Q 0.7; other bands off. [START]
- Chorus-Ensemble: mode Ensemble, rate 0.3 Hz, amount 30%, feedback 0%, width 100%, dry/wet 30%. [START]
- Reverb: decay 3000 ms, pre-delay 25 ms, room size 70, diffuse level 0.8 (the Diffuse slider), reflect 1.0, direct 1.0, high shelf 5500 Hz. Live's Reverb has no plate model, so 'plate-style' means short pre-delay, dense, shelf-damped. [START]

**MIDI clip**

One 8-bar clip in the first slot, named 'Roads sus_pad 8 bars @68bpm G minor': two-stage pad, open sus chord then full triad in each bar. Original generic pattern, [START].


**Macro mapping suggestions [START]**

- Macro 1 = Simpler filter frequency
- Macro 2 = Simpler Release
- Macro 3 = Echo Dry/Wet
- Macro 4 = Reverb Diffuse level

### 09 Pedestal

Suggested tempo [START]: 96 BPM. Key feel [START]: B minor. Chord form [START]: Bm | A | G | A | Bm | A | G | A (bars 1 to 8, one chord per bar). Feel: marching kit and short sampled brass stabs. Rack folder when saving: Portishead V2.


#### Track: Dummy Pedestal - Drum Rack (V2 Dusty Break rack)

Status: Dummy Dusty Break V2 drum rack is inserted.


**Patch steps**

1. The Dummy Dusty Break V2 drum rack is loaded. The clip uses kick, snare, perc (A1) only, no hats. [START]

**Effect chain already on the track (after the instrument)**

- Saturator: drive 4 dB, output -1 dB, dry/wet 50%, curve as in the Core Library 'A Bit Warmer' preset. [START]
- EQ Eight: band 1 high-pass 12 dB 35 Hz, Q 0.71; band 2 bell 250 Hz, -1.5 dB, Q 1; band 3 low-pass 12 dB 8000 Hz, Q 0.71; other bands off. [START]
- Compressor: threshold -18 dB, ratio 3.5:1, attack 10 ms, release 100 ms, make-up 3 dB. [START]

**MIDI clip**

One 8-bar clip in the first slot, named 'Pedestal drums_march 8 bars @96bpm B minor': kick, snare and perc march, no hats. Original generic pattern, [START].


**Macro mapping suggestions [START]**

- Macro 1 = Saturator Drive
- Macro 2 = Compressor Threshold
- Macro 3 = EQ Eight band 3 gain (high shelf)
- Macro 4 = Drum Rack volume

#### Track: Dummy Pedestal - sampled brass (Simpler, load by hand)

Status: A native Simpler is on the track with a multisample loaded.


**Patch steps**

1. A Simpler is already on the track with a multisample (Puremagnetik Solina Horn and Trumpet, 32 zones). To swap it, drag your own recorded or licensed sample onto it, do NOT use a sample from the records. [START]
2. Sample idea: a short brass note or trumpet-like stab you record or license (original, not from the records), root B3. [START]
3. Simpler: Classic mode, attack 5 ms / decay 250 ms / sustain 25% / release 150 ms, filter low-pass 5 kHz. [START]

**Effect chain already on the track (after the instrument)**

- EQ Eight: band 1 high-pass 12 dB 150 Hz, Q 0.71; band 2 bell 1200 Hz, +1.5 dB, Q 1; band 3 low-pass 12 dB 6500 Hz, Q 0.71; other bands off. [START]
- Saturator: drive 3 dB, output -1 dB, dry/wet 40%, curve as in the Core Library 'A Bit Warmer' preset. [START]
- Echo: sync off, left 312.5 ms, right 331 ms, feedback 20%, high-pass 300 Hz, low-pass 5000 Hz, dry/wet 18%, ducking off. [START]
- Reverb: decay 1700 ms, pre-delay 10 ms, room size 45, diffuse level 0.5 (the Diffuse slider), reflect 1.0, direct 1.0, high shelf 5500 Hz. Live's Reverb has no plate model, so 'plate-style' means short pre-delay, dense, shelf-damped. [START]

**MIDI clip**

One 8-bar clip in the first slot, named 'Pedestal stab 8 bars @96bpm B minor': short chord stabs on beats 1, 2.5 and 4. Original generic pattern, [START].


**Macro mapping suggestions [START]**

- Macro 1 = Simpler filter frequency
- Macro 2 = Simpler Release
- Macro 3 = Echo Dry/Wet
- Macro 4 = Reverb Diffuse level

### 10 Biscuit

Suggested tempo [START]: 88 BPM. Key feel [START]: E minor. Chord form [START]: Em | Am | D | G | Em | Am | D | G (bars 1 to 8, one chord per bar). Feel: hazy electric piano with a chopped sample layer. Rack folder when saving: Portishead V2.


#### Track: Dummy Biscuit - Rhodes-style (native Electric)

Status: Native Live Electric (preset E-Piano MKI Dirty) is inserted as the Rhodes-style piano.


**Patch steps**

1. The native Live 11 Electric device is already loaded (preset E-Piano MKI Dirty). Adjust the Electric panel as follows, then leave it alone. [START]
2. Rhodes-style: Electric device, Mallet stiffness 35%, Mallet force 55%, Fork tine color 60%, Fork tone 40%, Pickup symmetry 50%, Damper tone 60%, Pickup distance 35%. [START]

**Effect chain already on the track (after the instrument)**

- EQ Eight: band 1 high-pass 12 dB 100 Hz, Q 0.71; band 2 bell 550 Hz, -1.5 dB, Q 1; band 3 low-pass 12 dB 5500 Hz, Q 0.71; other bands off. [START]
- Phaser-Flanger: Phaser mode, Hz rate (sync off) 0.2 Hz, amount 35%, feedback 30%, notches 4, center 900 Hz, dry/wet 30%. [START]
- Saturator: drive 3 dB, output -1 dB, dry/wet 40%, curve as in the Core Library 'A Bit Warmer' preset. [START]
- Echo: sync off, left 511.4 ms, right 542 ms, feedback 30%, high-pass 250 Hz, low-pass 4500 Hz, dry/wet 22%, ducking off. [START]
- Reverb: decay 2200 ms, pre-delay 15 ms, room size 55, diffuse level 0.6 (the Diffuse slider), reflect 1.0, direct 1.0, high shelf 5500 Hz. Live's Reverb has no plate model, so 'plate-style' means short pre-delay, dense, shelf-damped. [START]

**MIDI clip**

One 8-bar clip in the first slot, named 'Biscuit keys_slow 8 bars @88bpm E minor': slow chord comp, two hits per bar. Original generic pattern, [START].


**Macro mapping suggestions [START]**

- Macro 1 = Electric Mallet Stiffness
- Macro 2 = Electric Fork Tone
- Macro 3 = Phaser Amount
- Macro 4 = Reverb Diffuse level

#### Track: Dummy Biscuit - chopped sample (Simpler, load by hand)

Status: A native Simpler is on the track with a multisample loaded.


**Patch steps**

1. A Simpler is already on the track with a multisample (Puremagnetik Crumar Piano, 17 zones, 180 ms release). To swap it, drag your own recorded or licensed sample onto it, do NOT use a sample from the records. [START]
2. Sample idea: a short vocal-free instrumental phrase you record yourself, sliced into one-bar pieces. [START]
3. Simpler: Slicing mode, 8 slices by transient, attack 0 / release 80 ms, filter high-pass 250 Hz. [START]

**Effect chain already on the track (after the instrument)**

- EQ Eight: band 1 high-pass 12 dB 250 Hz, Q 0.71; band 2 low-pass 12 dB 4000 Hz, Q 0.71; other bands off. [START]
- Saturator: drive 4 dB, output -1 dB, dry/wet 50%, curve as in the Core Library 'A Bit Warmer' preset. [START]
- Reverb: decay 1500 ms, pre-delay 10 ms, room size 40, diffuse level 0.45 (the Diffuse slider), reflect 1.0, direct 1.0, high shelf 5500 Hz. Live's Reverb has no plate model, so 'plate-style' means short pre-delay, dense, shelf-damped. [START]

**MIDI clip**

One 8-bar clip in the first slot, named 'Biscuit pluck 8 bars @88bpm E minor': six-note plucked pattern per bar over the chord. Original generic pattern, [START].


**Macro mapping suggestions [START]**

- Macro 1 = Simpler filter frequency
- Macro 2 = Simpler Release
- Macro 3 = Echo Dry/Wet
- Macro 4 = Reverb Diffuse level

### 11 Glory Box

Suggested tempo [START]: 82 BPM. Key feel [START]: F minor. Chord form [START]: Fm | Db | Ab | Eb | Fm | Db | Ab | Eb (bars 1 to 8, one chord per bar). Feel: slow, sultry: organ, strings and a plain guitar line. Rack folder when saving: Portishead V2.


#### Track: Dummy Glory Box - Waterfall B3

Status: UADx Waterfall B3 Organ is already inserted on the track at its default (init) state. Do not load it again.


**Patch steps**

1. UADx Waterfall B3 Organ is already on the track at its init (default) patch, so do not load it. Open its panel and set the following, starting from that init state. [START]
2. Drawbars (16', 5 1/3', 8', 4', 2 2/3', 2', 1 3/5', 1 1/3', 1'): 80 8000 000. [START]
3. Percussion: Off. Vibrato off. [START]
4. Rotary speaker: Slow. Drive about 30%. [START]
5. Key click on, low. [START]
6. Reverb inside the plugin: off (use the Live reverb in the track). [START]

**Effect chain already on the track (after the instrument)**

- EQ Eight: band 1 high-pass 12 dB 80 Hz, Q 0.71; band 2 bell 400 Hz, -1.5 dB, Q 1; band 3 low-pass 12 dB 5500 Hz, Q 0.71; other bands off. [START]
- Saturator: drive 3 dB, output -1 dB, dry/wet 40%, curve as in the Core Library 'A Bit Warmer' preset. [START]
- Reverb: decay 2400 ms, pre-delay 15 ms, room size 55, diffuse level 0.6 (the Diffuse slider), reflect 1.0, direct 1.0, high shelf 5500 Hz. Live's Reverb has no plate model, so 'plate-style' means short pre-delay, dense, shelf-damped. [START]

**MIDI clip**

One 8-bar clip in the first slot, named 'Glory Box keys_slow 8 bars @82bpm F minor': slow chord comp, two hits per bar. Original generic pattern, [START].


**Macro mapping suggestions [START]**

- Macro 1 = Waterfall B3 drive
- Macro 2 = Waterfall B3 rotary speed
- Macro 3 = Saturator Drive
- Macro 4 = Reverb Diffuse level

#### Track: Dummy Glory Box - strings

Status: ST RS09 Str Lo Ens (a Live 11 Simpler from Nostalgia Goldfrapp 001) is already loaded on the track.


**Patch steps**

1. ST RS09 Str Lo Ens (Live 11 Simpler from Nostalgia Goldfrapp 001) is already loaded on the track, do not load a string plugin. Needed sound: a legato string section, slow attack (about 300 ms), release 1.2 s. [START]
2. Adjust the Simpler: attack about 300 ms, release about 1.2 s. Keep its saved filter setting and raise the filter cutoff only if the top end sounds dull; the remaining tone shaping is the EQ Eight below. [START]

**Effect chain already on the track (after the instrument)**

- EQ Eight: band 1 high-pass 12 dB 140 Hz, Q 0.71; band 2 bell 350 Hz, -2 dB, Q 1; band 3 high shelf 7500 Hz, +1 dB, Q 0.7; other bands off. [START]
- Chorus-Ensemble: mode Ensemble, rate 0.3 Hz, amount 30%, feedback 0%, width 100%, dry/wet 30%. [START]
- Reverb: decay 3000 ms, pre-delay 25 ms, room size 70, diffuse level 0.8 (the Diffuse slider), reflect 1.0, direct 1.0, high shelf 5500 Hz. Live's Reverb has no plate model, so 'plate-style' means short pre-delay, dense, shelf-damped. [START]

**MIDI clip**

One 8-bar clip in the first slot, named 'Glory Box sus_pad 8 bars @82bpm F minor': two-stage pad, open sus chord then full triad in each bar. Original generic pattern, [START].


**Macro mapping suggestions [START]**

- Macro 1 = Simpler filter frequency
- Macro 2 = Simpler Release
- Macro 3 = Echo Dry/Wet
- Macro 4 = Reverb Diffuse level

#### Track: Dummy Glory Box - guitar (record here)

Status: Audio track, no clip. Record here.


**Recording steps**

1. Arm this audio track, input 1 (mono), direct from the interface. [START]
2. Record: clean electric guitar DI, single-note and octave line over Fm, Db, Ab, Eb, long notes, neck pickup. Play the 8-bar chord form shown for this song at the suggested tempo, with the metronome on. [START]
3. Record level: peaks near -12 dBFS, 48 kHz, 24-bit. [START]
4. Record 3 takes, keep the best, comp by hand. [START]

**Effect chain already on the track (after the instrument)**

- EQ Eight: band 1 high-pass 12 dB 100 Hz, Q 0.71; band 2 bell 350 Hz, -1.5 dB, Q 1; band 3 low-pass 12 dB 6000 Hz, Q 0.71; other bands off. [START]
- Compressor: threshold -22 dB, ratio 3:1, attack 20 ms, release 200 ms, make-up 3 dB. [START]
- Saturator: drive 3 dB, output -1 dB, dry/wet 40%, curve as in the Core Library 'A Bit Warmer' preset. [START]
- Echo: sync off, left 548.8 ms, right 582 ms, feedback 25%, high-pass 300 Hz, low-pass 4500 Hz, dry/wet 20%, ducking off. [START]
- Reverb: decay 2200 ms, pre-delay 15 ms, room size 50, diffuse level 0.55 (the Diffuse slider), reflect 1.0, direct 1.0, high shelf 5500 Hz. Live's Reverb has no plate model, so 'plate-style' means short pre-delay, dense, shelf-damped. [START]

**Macro mapping suggestions [START]**

- Macro 1 = Compressor Threshold
- Macro 2 = EQ Eight high-shelf gain
- Macro 3 = Echo/Chorus Dry/Wet
- Macro 4 = Reverb Diffuse level

## Third (Portishead)


### 02 Hunter

Suggested tempo [START]: 70 BPM. Key feel [START]: D minor. Chord form [START]: Dm | Bb | Dm | C | Dm | Bb | Dm | C (bars 1 to 8, one chord per bar). Feel: tape strings and a slow acoustic figure. Rack folder when saving: Portishead V2.


#### Track: Third Hunter - Mellotron V

Status: No instrument inserted: Mellotron V crashed Live 11.3.43 twice when loaded from this set (2026-11-29), so drag it on by hand from the browser (steps below).


**Patch steps**

1. Load Mellotron V (not saved in this set, no Live-saved example to copy) and pick the Init preset. [START]
2. Tape bank (left and right): Strings. Volume about 75%. [START]
3. Wow and flutter: wow 25%, flutter 20%. [START]
4. Tone: tape-head high cut at about 6 kHz, bass at neutral. [START]
5. Release: 600 ms (tape stop feel), attack 0 (tape start is automatic). [START]

**Effect chain already on the track (after the instrument)**

- EQ Eight: band 1 high-pass 12 dB 120 Hz, Q 0.71; band 2 bell 400 Hz, -1.5 dB, Q 1; band 3 low-pass 12 dB 6000 Hz, Q 0.71; other bands off. [START]
- Chorus-Ensemble: mode Vibrato, rate 0.3 Hz, amount 30%, feedback 0%, width 100%, dry/wet 30%. [START]
- Reverb: decay 3000 ms, pre-delay 20 ms, room size 70, diffuse level 0.8 (the Diffuse slider), reflect 1.0, direct 1.0, high shelf 5500 Hz. Live's Reverb has no plate model, so 'plate-style' means short pre-delay, dense, shelf-damped. [START]

**MIDI clip**

One 8-bar clip in the first slot, named 'Hunter sus_pad 8 bars @70bpm D minor': two-stage pad, open sus chord then full triad in each bar. Original generic pattern, [START].


**Macro mapping suggestions [START]**

- Macro 1 = Mellotron V volume
- Macro 2 = Mellotron V wow/flutter
- Macro 3 = Chorus-Ensemble or Phaser Amount
- Macro 4 = Reverb Diffuse level

#### Track: Third Hunter - guitar (record here)

Status: Audio track, no clip. Record here.


**Recording steps**

1. Arm this audio track, input 1 (mono), microphone about 15 cm from the 12th fret. [START]
2. Record: acoustic guitar, slow fingerstyle arpeggio on Dm, Bb, Dm, C. Play the 8-bar chord form shown for this song at the suggested tempo, with the metronome on. [START]
3. Record level: peaks near -12 dBFS, 48 kHz, 24-bit. [START]
4. Record 3 takes, keep the best, comp by hand. [START]

**Effect chain already on the track (after the instrument)**

- EQ Eight: band 1 high-pass 12 dB 90 Hz, Q 0.71; band 2 bell 300 Hz, -2 dB, Q 1; band 3 high shelf 8500 Hz, +1.2 dB, Q 0.7; other bands off. [START]
- Compressor: threshold -22 dB, ratio 2.5:1, attack 15 ms, release 160 ms, make-up 2 dB. [START]
- Reverb: decay 1800 ms, pre-delay 12 ms, room size 45, diffuse level 0.5 (the Diffuse slider), reflect 1.0, direct 1.0, high shelf 5500 Hz. Live's Reverb has no plate model, so 'plate-style' means short pre-delay, dense, shelf-damped. [START]

**Macro mapping suggestions [START]**

- Macro 1 = Compressor Threshold
- Macro 2 = EQ Eight high-shelf gain
- Macro 3 = Echo/Chorus Dry/Wet
- Macro 4 = Reverb Diffuse level

### 06 We Carry On

Suggested tempo [START]: 100 BPM. Key feel [START]: C# minor. Chord form [START]: C#m | B | C#m | A | C#m | B | C#m | A (bars 1 to 8, one chord per bar). Feel: pulsing modular bass-and-drone bed. Rack folder when saving: Portishead V2.


#### Track: Third We Carry On - Modular V3

Status: Modular V3 is inserted at its default state.


**Patch steps**

1. Load Modular V3 with its default (empty) patch. Cables are not exposed as parameters, so every connection below is made by hand with the mouse. [START]
2. VCO 1: saw. VCO 2: same waveform, VCO2 one octave down, square. [START]
3. Cable: VCO 1 out to Mixer in 1, VCO 2 out to Mixer in 2, Mixer out to VCF in. Set both mixer levels near 70%. [START]
4. VCF: low-pass, cutoff about 500 Hz, resonance 40%. [START]
5. ADSR 1 to VCA: attack 4 ms, decay 400 ms, sustain 75%, release 220 ms. [START]
6. Cable: keyboard gate to ADSR 1 gate, ADSR 1 out to VCA control, VCF out to VCA audio in, VCA out to Output. [START]
7. Modulation: LFO square 4.17 Hz (1/8 at 125 BPM, adjust to taste) to VCA depth 25% for a pulse. Cable: LFO out to VCF cutoff in via an attenuator. [START]
8. Keep the keyboard gate cabled to the ADSR so each MIDI note re-triggers. [START]

**Effect chain already on the track (after the instrument)**

- Saturator: drive 4 dB, output -1 dB, dry/wet 50%, curve as in the Core Library 'A Bit Warmer' preset. [START]
- EQ Eight: band 1 high-pass 12 dB 35 Hz, Q 0.71; band 2 bell 90 Hz, +1.5 dB, Q 1; band 3 low-pass 12 dB 3500 Hz, Q 0.71; other bands off. [START]
- Auto Filter: low-pass, cutoff 1800 Hz, resonance 35%, LFO sine 0.12 Hz, LFO amount 4 (Live's 0 to 30 scale), drive 0 dB. [START]
- Reverb: decay 1800 ms, pre-delay 10 ms, room size 45, diffuse level 0.45 (the Diffuse slider), reflect 1.0, direct 1.0, high shelf 5500 Hz. Live's Reverb has no plate model, so 'plate-style' means short pre-delay, dense, shelf-damped. [START]

**MIDI clip**

One 8-bar clip in the first slot, named 'We Carry On bass_pulse 8 bars @100bpm C# minor': syncopated bass pulse. Original generic pattern, [START].


**Macro mapping suggestions [START]**

- Macro 1 = Auto Filter Frequency (cable-patched Modular V3 controls may not be mappable)
- Macro 2 = Auto Filter Resonance
- Macro 3 = Saturator Drive
- Macro 4 = Reverb Diffuse level

### 07 Deep Water

Suggested tempo [START]: 100 BPM. Key feel [START]: C major. Chord form [START]: C | F | G | C | C | F | G | C (bars 1 to 8, one chord per bar). Feel: solo ukulele, tight and dry. Rack folder when saving: Portishead V2.


#### Track: Third Deep Water - ukulele (record here)

Status: Audio track, no clip. Record here.


**Recording steps**

1. Arm this audio track, input 1 (mono), microphone about 15 cm from the 12th fret. [START]
2. Record: ukulele (strummed, C, F, G, C), close mic about 12 cm from the soundhole edge, or DI if it has a pickup. Play the 8-bar chord form shown for this song at the suggested tempo, with the metronome on. [START]
3. Record level: peaks near -12 dBFS, 48 kHz, 24-bit. [START]
4. Record 3 takes, keep the best, comp by hand. [START]

**Effect chain already on the track (after the instrument)**

- EQ Eight: band 1 high-pass 12 dB 120 Hz, Q 0.71; band 2 bell 350 Hz, -2 dB, Q 1; band 3 high shelf 9000 Hz, +2 dB, Q 0.7; other bands off. [START]
- Compressor: threshold -22 dB, ratio 2.5:1, attack 12 ms, release 150 ms, make-up 2 dB. [START]
- Chorus-Ensemble: mode Classic, rate 0.5 Hz, amount 25%, feedback 0%, width 100%, dry/wet 15%. [START]
- Reverb: decay 1200 ms, pre-delay 8 ms, room size 30, diffuse level 0.35 (the Diffuse slider), reflect 1.0, direct 1.0, high shelf 5500 Hz. Live's Reverb has no plate model, so 'plate-style' means short pre-delay, dense, shelf-damped. [START]

**Macro mapping suggestions [START]**

- Macro 1 = Compressor Threshold
- Macro 2 = EQ Eight high-shelf gain
- Macro 3 = Echo/Chorus Dry/Wet
- Macro 4 = Reverb Diffuse level

### 09 Small

Suggested tempo [START]: 76 BPM. Key feel [START]: A minor. Chord form [START]: Am | F | Dm | Em | Am | F | Dm | Em (bars 1 to 8, one chord per bar). Feel: slow organ under a growling modular line. Rack folder when saving: Portishead V2.


#### Track: Third Small - Waterfall B3

Status: UADx Waterfall B3 Organ is already inserted on the track at its default (init) state. Do not load it again.


**Patch steps**

1. UADx Waterfall B3 Organ is already on the track at its init (default) patch, so do not load it. Open its panel and set the following, starting from that init state. [START]
2. Drawbars (16', 5 1/3', 8', 4', 2 2/3', 2', 1 3/5', 1 1/3', 1'): 80 8000 000. [START]
3. Percussion: Off. Vibrato off. [START]
4. Rotary speaker: Slow. Drive about 30%. [START]
5. Key click on, low. [START]
6. Reverb inside the plugin: off (use the Live reverb in the track). [START]

**Effect chain already on the track (after the instrument)**

- EQ Eight: band 1 high-pass 12 dB 70 Hz, Q 0.71; band 2 bell 350 Hz, -1.5 dB, Q 1; band 3 low-pass 12 dB 5000 Hz, Q 0.71; other bands off. [START]
- Saturator: drive 3 dB, output -1 dB, dry/wet 40%, curve as in the Core Library 'A Bit Warmer' preset. [START]
- Reverb: decay 2400 ms, pre-delay 15 ms, room size 55, diffuse level 0.6 (the Diffuse slider), reflect 1.0, direct 1.0, high shelf 5500 Hz. Live's Reverb has no plate model, so 'plate-style' means short pre-delay, dense, shelf-damped. [START]

**MIDI clip**

One 8-bar clip in the first slot, named 'Small keys_slow 8 bars @76bpm A minor': slow chord comp, two hits per bar. Original generic pattern, [START].


**Macro mapping suggestions [START]**

- Macro 1 = Waterfall B3 drive
- Macro 2 = Waterfall B3 rotary speed
- Macro 3 = Saturator Drive
- Macro 4 = Reverb Diffuse level

#### Track: Third Small - Modular V3

Status: Modular V3 is inserted at its default state.


**Patch steps**

1. Load Modular V3 with its default (empty) patch. Cables are not exposed as parameters, so every connection below is made by hand with the mouse. [START]
2. VCO 1: saw. VCO 2: same waveform, VCO2 detuned +18 cents. [START]
3. Cable: VCO 1 out to Mixer in 1, VCO 2 out to Mixer in 2, Mixer out to VCF in. Set both mixer levels near 70%. [START]
4. VCF: low-pass, cutoff about 700 Hz, resonance 35%. [START]
5. ADSR 1 to VCA: attack 20 ms, decay 400 ms, sustain 75%, release 400 ms. [START]
6. Cable: keyboard gate to ADSR 1 gate, ADSR 1 out to VCA control, VCF out to VCA audio in, VCA out to Output. [START]
7. Modulation: LFO triangle 0.3 Hz to VCF cutoff, depth 20%. Cable: LFO out to VCF cutoff in via an attenuator. [START]

**Effect chain already on the track (after the instrument)**

- Saturator: drive 4 dB, output -1 dB, dry/wet 50%, curve as in the Core Library 'A Bit Warmer' preset. [START]
- EQ Eight: band 1 high-pass 12 dB 120 Hz, Q 0.71; band 2 bell 900 Hz, +1 dB, Q 1; band 3 low-pass 12 dB 4500 Hz, Q 0.71; other bands off. [START]
- Auto Filter: low-pass, cutoff 1500 Hz, resonance 40%, LFO sine 0.2 Hz, LFO amount 5 (Live's 0 to 30 scale), drive 0 dB. [START]
- Echo: sync off, left 592.1 ms, right 628 ms, feedback 30%, high-pass 300 Hz, low-pass 4000 Hz, dry/wet 20%, ducking off. [START]
- Reverb: decay 1800 ms, pre-delay 12 ms, room size 45, diffuse level 0.45 (the Diffuse slider), reflect 1.0, direct 1.0, high shelf 5500 Hz. Live's Reverb has no plate model, so 'plate-style' means short pre-delay, dense, shelf-damped. [START]

**MIDI clip**

One 8-bar clip in the first slot, named 'Small lead 8 bars @76bpm A minor': sparse 2-bar original motif, repeated 4 times with one note varied. Original generic pattern, [START].


**Macro mapping suggestions [START]**

- Macro 1 = Auto Filter Frequency (cable-patched Modular V3 controls may not be mappable)
- Macro 2 = Auto Filter Resonance
- Macro 3 = Saturator Drive
- Macro 4 = Reverb Diffuse level

### 10 Magic Doors

Suggested tempo [START]: 108 BPM. Key feel [START]: G dorian. Chord form [START]: Gm | C | Gm | F | Gm | C | Gm | F (bars 1 to 8, one chord per bar). Feel: drone-like wheeled strings and a reedy line, both sampled by hand. Rack folder when saving: Portishead V2.


#### Track: Third Magic Doors - hurdy-gurdy / sax samples (Simpler, load by hand)

Status: A native Simpler is on the track with a multisample loaded.


**Patch steps**

1. A Simpler is already on the track with a multisample (Mini V3 reed-style renders, 8 zones, no sustain loop (notes last about 4.5 s)). To swap it, drag your own recorded or licensed sample onto it, do NOT use a sample from the records. [START]
2. Sample idea: your own recording or a licensed hurdy-gurdy and sax sample, root G3 (ChatGPT's chat cites hurdy-gurdy and sax for this song). [START]
3. Simpler: Classic mode, loop on, attack 40 ms / decay 400 / sustain 80% / release 400 ms, filter low-pass 5 kHz. [START]

**Effect chain already on the track (after the instrument)**

- EQ Eight: band 1 high-pass 12 dB 130 Hz, Q 0.71; band 2 bell 1500 Hz, +1.5 dB, Q 1; band 3 low-pass 12 dB 6500 Hz, Q 0.71; other bands off. [START]
- Saturator: drive 3 dB, output -1 dB, dry/wet 40%, curve as in the Core Library 'A Bit Warmer' preset. [START]
- Echo: sync off, left 416.7 ms, right 442 ms, feedback 28%, high-pass 300 Hz, low-pass 5000 Hz, dry/wet 20%, ducking off. [START]
- Reverb: decay 2000 ms, pre-delay 12 ms, room size 50, diffuse level 0.55 (the Diffuse slider), reflect 1.0, direct 1.0, high shelf 5500 Hz. Live's Reverb has no plate model, so 'plate-style' means short pre-delay, dense, shelf-damped. [START]

**MIDI clip**

One 8-bar clip in the first slot, named 'Magic Doors lead 8 bars @108bpm G dorian': sparse 2-bar original motif, repeated 4 times with one note varied. Original generic pattern, [START].


**Macro mapping suggestions [START]**

- Macro 1 = Simpler filter frequency
- Macro 2 = Simpler Release
- Macro 3 = Echo Dry/Wet
- Macro 4 = Reverb Diffuse level

#### Track: Third Magic Doors - Modular V3

Status: Modular V3 is inserted at its default state.


**Patch steps**

1. Load Modular V3 with its default (empty) patch. Cables are not exposed as parameters, so every connection below is made by hand with the mouse. [START]
2. VCO 1: saw. VCO 2: same waveform, VCO2 detuned +10 cents, one fifth up on one cable (VCO2 1V/oct offset 7 semitones). [START]
3. Cable: VCO 1 out to Mixer in 1, VCO 2 out to Mixer in 2, Mixer out to VCF in. Set both mixer levels near 70%. [START]
4. VCF: low-pass, cutoff about 650 Hz, resonance 30%. [START]
5. ADSR 1 to VCA: attack 400 ms, decay 400 ms, sustain 75%, release 1200 ms. [START]
6. Cable: keyboard gate to ADSR 1 gate, ADSR 1 out to VCA control, VCF out to VCA audio in, VCA out to Output. [START]
7. Modulation: LFO triangle 0.15 Hz to VCF cutoff, depth 15%. Cable: LFO out to VCF cutoff in via an attenuator. [START]

**Effect chain already on the track (after the instrument)**

- Saturator: drive 3 dB, output -1 dB, dry/wet 40%, curve as in the Core Library 'A Bit Warmer' preset. [START]
- EQ Eight: band 1 high-pass 12 dB 50 Hz, Q 0.71; band 2 bell 200 Hz, +1 dB, Q 1; band 3 low-pass 12 dB 4000 Hz, Q 0.71; other bands off. [START]
- Phaser-Flanger: Phaser mode, Hz rate (sync off) 0.12 Hz, amount 40%, feedback 30%, notches 4, center 800 Hz, dry/wet 35%. [START]
- Reverb: decay 2600 ms, pre-delay 18 ms, room size 60, diffuse level 0.6 (the Diffuse slider), reflect 1.0, direct 1.0, high shelf 5500 Hz. Live's Reverb has no plate model, so 'plate-style' means short pre-delay, dense, shelf-damped. [START]

**MIDI clip**

One 8-bar clip in the first slot, named 'Magic Doors drone 8 bars @108bpm G dorian': held root and fifth, changing at bar 5. Original generic pattern, [START].


**Macro mapping suggestions [START]**

- Macro 1 = Auto Filter Frequency (cable-patched Modular V3 controls may not be mappable)
- Macro 2 = Auto Filter Resonance
- Macro 3 = Saturator Drive
- Macro 4 = Reverb Diffuse level

### 11 Threads

Suggested tempo [START]: 66 BPM. Key feel [START]: E minor. Chord form [START]: Em | F#m | Em | D | Em | F#m | Em | D (bars 1 to 8, one chord per bar). Feel: a long detuned horn drone, slow and uneasy. Rack folder when saving: Portishead V2.


#### Track: Third Threads - Modular V3

Status: Modular V3 is inserted at its default state.


**Patch steps**

1. Load Modular V3 with its default (empty) patch. Cables are not exposed as parameters, so every connection below is made by hand with the mouse. [START]
2. VCO 1: saw. VCO 2: same waveform, VCO2 saw detuned +25 cents. [SPEC]
3. Cable: VCO 1 out to Mixer in 1, VCO 2 out to Mixer in 2, Mixer out to VCF in. Set both mixer levels near 70%. [START]
4. VCF: low-pass, cutoff about 900 Hz, resonance 60%. [SPEC]
5. ADSR 1 to VCA: attack 350 ms, decay 400 ms, sustain 75%, release 1500 ms. [SPEC]
6. Cable: keyboard gate to ADSR 1 gate, ADSR 1 out to VCA control, VCF out to VCA audio in, VCA out to Output. [START]
7. Modulation: LFO triangle 0.1 Hz to VCF cutoff, depth 18%. Cable: LFO out to VCF cutoff in via an attenuator. [START]
8. Spec check: two saws detuned 15 to 30 cents (set +25 here), resonant filter, attack 350 ms, release 1.5 s. [SPEC]

**Effect chain already on the track (after the instrument)**

- Saturator: drive 4.5 dB, output -1 dB, dry/wet 55%, curve as in the Core Library 'A Bit Warmer' preset. [START]
- EQ Eight: band 1 high-pass 12 dB 55 Hz, Q 0.71; band 2 bell 250 Hz, +1 dB, Q 1; band 3 bell 2200 Hz, +1.5 dB, Q 1.2; band 4 low-pass 12 dB 4800 Hz, Q 0.71; other bands off. [START]
- Auto Filter: low-pass, cutoff 1400 Hz, resonance 55%, LFO sine 0.1 Hz, LFO amount 4 (Live's 0 to 30 scale), drive 0 dB. [START]
- Phaser-Flanger: Phaser mode, Hz rate (sync off) 0.1 Hz, amount 35%, feedback 30%, notches 4, center 700 Hz, dry/wet 30%. [START]
- Reverb: decay 2600 ms, pre-delay 18 ms, room size 60, diffuse level 0.6 (the Diffuse slider), reflect 1.0, direct 1.0, high shelf 5500 Hz. Live's Reverb has no plate model, so 'plate-style' means short pre-delay, dense, shelf-damped. [START]

**MIDI clip**

One 8-bar clip in the first slot, named 'Threads horn 8 bars @66bpm E minor': two-note dissonant dyads held 8 beats. Original generic pattern, [START].


**Macro mapping suggestions [START]**

- Macro 1 = Auto Filter Frequency (cable-patched Modular V3 controls may not be mappable)
- Macro 2 = Auto Filter Resonance
- Macro 3 = Saturator Drive
- Macro 4 = Reverb Diffuse level
