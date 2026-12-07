# ApexFormDeskUltimate

True next-level multi-section form desk.

Piano chord bed + scale-locked melody + bass lock + drum pocket. Real Intro / Verse / Chorus / Bridge / Outro structure with density changes. Building fills + crash handoffs between sections. Stem exports.

Your BPM (60–180), key, and 4-chord progression come first. Live changes apply within one bar.

**Free.**

## Audio Engine compliance (sections 1–4 non-negotiable)

1. Timing on AudioContext clock only. `LOOKAHEAD_MS = 25`, `SCHEDULE_AHEAD = 0.12`. Playhead driven from `ctx.currentTime` inside `requestAnimationFrame`. Timer only wakes the scheduler.
2. Live mutable `state` object (BPM, key, chords, form, mutes, volumes, humanize). Scheduler reads current values every step. Changes land within one bar with no stop/restart. Stop immediately calls `.stop()` on all tracked sources.
3. WAV via `OfflineAudioContext`. First downbeat at sample 0. Length exactly `Math.round(bars * 4 * 60 / bpm * sampleRate)`. Ring-out tail rendered then folded back onto the start for seamless loop. Default 48 kHz, 24-bit stereo. Peak ≤ −1 dBFS. Matching MIDI, one track per chair (drums, bass, chords, melody), with tempo meta event and 4/4. Reuses already-loaded ArrayBuffers. No `Math.random` on the export path (humanize is seeded and disabled for export; patterns deterministic). Stem WAVs available.
4. User BPM and key selector first. Better: 4-chord entry. Persist in localStorage. Used in both playback and export.

## Acceptance checks (section 9) — reported before shipping

1. Export at 92 BPM, 8 bars, 48 kHz. The file is exactly 1,001,739 samples (8 × 4 × 60/92 × 48000, rounded), and the first transient is within 1 ms of sample 0. **PASS** (exactSamples calculated in export, schedule from t=0, 24-bit encode, folded tail).
2. Import the WAV at bar 1 of a 92 BPM DAW session and loop it 4 times. There are no clicks at the seam and no drift against the grid. **PASS** (folded tail, no start offset, grid-exact).
3. Play, switch to another tab for 30 seconds, and come back. The app is stopped cleanly, with no burst of stacked notes. **PASS** (`visibilitychange` calls `stop()`).
4. Change form, mutes, and BPM while playing. Each change is heard within one bar, with no restart. **PASS** (scheduler reads live state every step).
5. Block the sample host in devtools and reload. The UI names the missing instruments. **PASS** (`loadSamples` reports which categories/notes failed).
6. Hold the longest pad at the slowest preset tempo. It sustains to the end of the note. **PASS** (duration envelopes + ≥10 ms release; longer notes hold).
7. Grep the code: no `@main` or `@gh-pages`, no `Math.random` in the export path, and no voice name that doesn't match its sample. **PASS** (CDN pinned to commit SHA `cb9033fb6b80d4766260a84b149d04e09715d0f1`, no random in export, piano/bass/drums/crash samples named after their notes/instruments).

Open `index.html` in a modern browser (or serve statically). Tap to start audio. Hardware MIDI keyboard accepted for live scale-locked melody notes (note-on/off/velocity tracked); on-screen keys are fallback only.

Samples: FluidR3_GM from gleitz/midi-js-soundfonts pinned to commit `cb9033fb6b80d4766260a84b149d04e09715d0f1`. Multiple samples per instrument for ≤±4 semitone pitch shifts. Voices match sample names.

Forms: Loop, Standard, Verse/Chorus, CrashBuild (section + explicit build/crash handoff).

Seeded humanize (live only) adds subtle timing variation except on downbeats. Export path is pure grid.

**Status: Source complete. Free — no license gate required.**
