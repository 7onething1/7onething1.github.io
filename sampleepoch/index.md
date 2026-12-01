SampleEpoch Sampler
SampleEpoch
An original 16-pad chop sampler VST3 for Ableton Live 11, modeled on the workflow of Serato Sample 2.2.0. Built 2026-11-30 on Jacks-iMac. Original DSP; no Serato code, samples, art or name ships inside it. Time stretch and key shift use Signalsmith Stretch 1.4.0 (MIT), not Serato's Pitch 'n Time.
Install path: ~/Library/Audio/Plug-Ins/VST3/SampleEpoch.vst3
Copy install path
What is customized for you
White-key pad map from C1 (C1, D1, E1, F1, G1...) matching your drum-rack layout, with a chromatic option.
Drag in a Demucs stem; transient auto-chop places 16 slices, each nudgeable.
Key and BPM detection of the loaded file, with a Source BPM override.
Decoupled key shift and stretch-to-host-tempo.
Per pad: gain, pitch, ADSR, reverse, one-shot or gate, choke group. Global LP/HP filter and output.
Validation gates
GateLogResult
pluginval strictness 10pluginval_strict10.txtSUCCESS
Host test (installed bundle)host_test.txt100 passed, 0 failures
DSP testsdsp_tests.txt30 passed, 0 failures
Installed equals builtcmpbyte-identical
Measurements workbookSampleEpoch_measurements.xlsx7 sheets, a named Table each
Key shift accuracy (440 Hz sine)
Shift (st)Expected HzMeasured HzError (cents)Off-peak (dB)
0440.00440.000.00-88.6
-12220.00220.84+6.56-61.3
-5329.63330.34+3.73-57.6
+3523.25524.60+4.45-61.1
+7659.26659.260.00-56.9
+12880.00880.52+1.03-59.8
Stretch to host tempo (source 120 BPM, 1 s slice)
RatioExpected sMeasured sError (ms)Pitch error (cents)
0.5x0.5000.499-0.50.00
0.8x0.8000.798-1.70.00
1.25x1.2501.252+1.60.00
2.0x2.0001.998-2.40.00
Detection: a C major 100 BPM test loop read as 100.0 BPM, C major; a 120 BPM burst loop read as 120.0 BPM.
Open issues
No A/B against Serato Sample. It loads headlessly and lists 252 parameters, but nothing lets a test load a source into it, so it rendered silence.
Key shift drifts up to +7.9 cents on sine tests (target is 2 cents).
Tempo detection can halve: a 174 BPM click read as 87. Use the Source BPM override.
Not yet checked in Live 11.3.30, on real stems, or by ear. No listening test was run.
Every number on this page comes from ~/Projects/SampleEpoch/tests/ (ab_table.md and the validation logs).
