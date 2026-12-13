# Tanpura anchors

Source recording: **Kaczinski, "Tambura_Eb_fat.aiff"**, Freesound sound 506312, **CC0**.
An 8-string custom tambura in Eb, 44.1 kHz/16-bit stereo, 3:09.5.

Processing:

- 114–124 s excerpt (the cleanest steady window; the source has high-frequency pluck
  events around 33.8 s and elsewhere).
- Formant-preserving pitch shift with Rubber Band via Pedalboard:
  - `tanpura_b.wav`: Eb −4 semitones (B1, root MIDI 35)
  - `tanpura_eb.wav`: Eb (root MIDI 39)
  - `tanpura_g.wav`: Eb +4 semitones (G2, root MIDI 43)
- High shelf: −3 dB at 4 kHz, Q 0.707, to tame the bright high harmonics.
- 1 s equal-power crossfade at the loop seam; 9 s loops.
- PCM 16-bit WAV, 44.1 kHz, normalized to RMS 0.15.

These are CC0; attribution is not required, but this note records the source.
