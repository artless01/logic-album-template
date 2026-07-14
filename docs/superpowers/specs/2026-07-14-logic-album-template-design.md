# Logic Pro Album Template Design

Date: 2026-07-14

## Purpose

Create a reusable Logic Pro 12.3 album system that makes it fast to begin writing while preserving a consistent path through production, mixing, sequencing, and delivery. The system consists of one song template per composition and one separate album-assembly template.

## Project architecture

The song template uses progressive disclosure. Eleven anchor tracks are visible at startup, while production lanes, external instruments, parallel processing, and print tracks are collapsed and disabled. The same project evolves from sketch to approved mix; tracks are not migrated through separate writing and mixing projects.

Every song exits through the same seven family buses and a stereo mix. The album-assembly project receives approved mixes for sequencing and can use stems only for transition or song-to-song balance corrections that cannot be solved from the stereo mix.

All song and assembly projects use 48 kHz / 24-bit audio.

## Song template

### Open-state anchors

1. Lead Vocal
2. Vocal Texture
3. Guitar DI
4. Bass DI
5. Organic Drums
6. Percussion Loop
7. Main Keys
8. Main Synth
9. Audio Sampler
10. Texture Transition
11. Reference

These are the primary tracks inside their family stacks, not disposable scratch tracks.

### Production stacks

- Vocals: lead comp, lead double, harmonies, backing vocals, ad-libs, and vocal-FX prints.
- Drums: Session Player or MIDI, kick, snare, percussion, loops, and parallel crush.
- Bass: clean DI, amp or color, and synth bass.
- Guitars: primary, double left, double right, lead, and ambient texture.
- Keys: piano, electric piano, organ, and auxiliary keys.
- Synths: MiniFreak hardware, MX61 hardware, Analog Lab, pads, arps, and resamples.
- FX/Textures: ambience, ear candy, reverse audio, transition prints, and found sound.
- Utility: reference, seven stem prints, and full-mix print.

At startup, only the anchor tracks and shared low-cost routing are active. Heavy instruments, optional processors, external returns, and print tracks remain disabled.

### Timeline and navigation

The template opens with movable `INTRO`, `A`, `B`, `C`, and `OUTRO` arrangement blocks. It provides Arrange/Record, Edit, and Mix screensets without prescribing verse/chorus form.

Colors remain constant: drums red, bass orange, guitars yellow, keys green, synths blue, vocals purple, FX/textures pink, and utility tracks gray.

## Routing contract

### Bus reservations

- 1–9: shared song effects
- 10–19: parallel processing and cue monitoring
- 20–26: family buses
- 30: song Mix Bus
- 40–47: seven stem print taps plus full-mix print

The shared effects are short room, plate, Lexicon 224 long space, slap delay, tempo delay, and Galaxy tape-echo throw. The parallel paths are drum crush, vocal parallel, and dirt/saturation.

Family buses are `DRUMS`, `BASS`, `GUITARS`, `KEYS`, `SYNTHS`, `VOCALS`, and `FX-TEXTURES`. Each family bus feeds the Mix Bus and has a unity post-fader send to a dedicated print-tap bus. The corresponding stereo print track has `No Output`, preventing doubled playback. The full Mix Bus has the eighth print tap.

The Stereo Output contains metering only. Optional tape and gentle bus compression live on the Mix Bus. Reference audio routes directly to the Stereo Output so it bypasses mix coloration while still reaching final meters.

## Plug-in roles

Recorded audio remains clean. Tracking effects are monitored, not printed.

- Vocals: Logic utility and cleanup first; optional UAD 1176 and LA-2A character; Nectar 4 for song-specific finishing; Melodyne only when needed.
- Guitar: preserved DI with Morgan Amp Suite as the default audition chain.
- Bass: preserved DI with optional UAD preamp and compression color.
- Keys and synths: Analog Lab V, MiniFreak V, and hardware paths without blanket processing.
- Mix Bus: optional UAD Oxide and gentle Logic compression, with no final loudness limiter.
- Metering: Insight 2 and Tonal Balance at the end of the monitoring path.

Plug-in chains that are not essential to startup remain bypassed or disabled.

## Clarett+ 2Pre and cue monitoring

Input 1 is the default vocal or microphone input. Input 2 is the default guitar or bass instrument input. Phantom power, Air, input type, and gain are deliberately set per session rather than stored as universal defaults.

Outputs 1–2 feed the monitors. Outputs 3–4 feed the Clarett headphone output. Focusrite Control supplies direct dry input to the headphone mix. Logic supplies DAW playback plus wet-only comfort reverb and delay on outputs 3–4.

Dedicated `MON VOCAL WET` and `MON DI WET` input auxes use `No Output`; they send only to cue effects that terminate at outputs 3–4. Record tracks do not input-monitor a second dry signal during this direct-monitor workflow.

## External instruments

MiniFreak and MX61 receive port-specific MIDI tracks and disabled stereo capture paths. MiniFreak V and Analog Lab V provide recall-safe writing counterparts. Hardware audio is manually repatched to Clarett inputs 1–2 for stereo capture.

Every essential hardware part is documented and printed. Required notes are device, patch name and number, MIDI channel, tempo-sync state, and manual control changes.

## Album assembly

The album project contains sixteen song lanes on one timeline. Song tracks feed an Album Mix bus. Reference tracks route around album processing while still reaching final meters. Separate tracks support transitions and sequence notes.

Album processing includes Insight 2, Tonal Balance, optional Oxide and gentle compression, and a disabled final limiter. The assembly project owns order, spacing, overlaps, fades, transition design, song-to-song tonal and loudness matching, final limiting, and delivery.

The assembly project exports individual mastered songs and a continuous sequence without modifying the source mix files.

## Project and delivery conventions

Song folders follow `NN - Title/NN - Title v###.logicx` with `Audio`, `References`, `Mixes`, `Stems`, and `Notes` directories. Project Alternatives hold experiments; numbered project files mark approved milestones.

Stem prints include family processing, fader moves, and automation but exclude Mix Bus processing. With Mix Bus processing bypassed, the seven stems reconstruct the premix.

The delivery set is mastered 48 kHz / 24-bit WAV, unmastered archival mix, instrumental, seven family stems, and a lightweight QC copy. CD and vinyl manufacturing deliverables are outside this version.

## Acceptance criteria

- Both templates open without missing plug-ins, active overloads, or unintended playback.
- Inputs 1 and 2 record clean files without committed inserts.
- Monitors receive outputs 1–2 and the independent cue receives outputs 3–4.
- The cue contains one direct dry input plus wet-only Logic effects, without a duplicate dry path.
- MiniFreak and MX61 can send MIDI and be captured in stereo after repatching.
- Every family reaches its bus, Mix Bus, print tap, and final output without feedback.
- Seven printed stems reconstruct the premix while Mix Bus processing is bypassed.
- Reference tracks bypass mix coloration and remain level-matchable.
- Hardware notes and audio prints survive restart and reconnection tests.
- The album project exports individual songs and a continuous sequence without altering source mixes.

