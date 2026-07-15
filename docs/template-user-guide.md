# Logic Album Template User Guide

This guide explains how to use the song and album-assembly templates from the first writing session through final delivery. It assumes Logic Pro 12.3, a Clarett+ 2Pre, and projects recorded at 48 kHz / 24-bit.

## 1. Understand the two-project system

The system deliberately separates song production from album finishing.

- **Song project:** writing, recording, sound design, editing, mixing, reference comparison, and song-level prints.
- **Album assembly project:** running order, spacing, overlaps, transitions, song-to-song matching, final limiting, and delivery.

Keep a song in one evolving project rather than copying it through separate writing, production, and mix sessions. Use Project Alternatives for experiments inside a milestone and numbered project versions for approved milestones.

Do not build arrangements in the album project. Do not apply final loudness limiting in song projects. Those boundaries keep the songs recallable while giving the album one consistent finishing stage.

## 2. Start a new song safely

1. Create a project from `Logic Album - Song`.
2. Save it immediately in the album folder using the folder convention below.
3. Confirm that the project is 48 kHz and recording depth is 24-bit.
4. Confirm Clarett input and output assignments before enabling record tracks.
5. Rename the project markers for the current arrangement when the form begins to settle.
6. Add the tempo, key, tuning, and session intent to Project Notes.

```text
NN - Title/
├── NN - Title v001.logicx
├── Audio/
├── References/
├── Mixes/
├── Stems/
└── Notes/
```

The repository versions of the templates are canonical blank artifacts. Create working projects from installed template copies; do not record into or overwrite the repository copies.

## 3. Use progressive reveal

The song template opens with a compact set of useful anchor tracks rather than every possible production lane.

### Visible anchor tracks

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

Use these tracks to establish the song's identity before expanding the session. They are real production tracks, not disposable scratch lanes.

### Hidden production stacks

Reveal only the stack needed for the next decision:

- **Vocals:** lead comp, double, harmonies, backing vocals, ad-libs, and vocal-FX prints.
- **Drums:** Session Player or MIDI, kick, snare, percussion, loops, and parallel crush.
- **Bass:** clean DI, amp or color, and synth bass.
- **Guitars:** primary, left and right doubles, lead, and ambient texture.
- **Keys:** piano, electric piano, organ, and auxiliary keys.
- **Synths:** MiniFreak hardware, MX61 hardware, Analog Lab, pads, arps, and resamples.
- **FX/Textures:** ambience, ear candy, reverse audio, transitions, and found sound.
- **Utility:** reference tracks, seven family prints, and the full-mix print.

Heavy instruments, external returns, optional processors, and print tracks begin disabled. Enable them when they have a specific job, then disable unused lanes again to preserve CPU and visual focus.

## 4. Navigate the song project

The default arrangement markers are starting points, not a required pop structure. Move, rename, duplicate, or remove them to match the song. The canonical template uses `Intro`, `Verse`, `Chorus`, `Bridge`, and `Outro` as an immediately understandable opening form.

Use the provided screensets by task:

- **Arrange/Record:** composing, tracking, comping, and broad arrangement changes.
- **Edit:** detailed audio, MIDI, timing, tuning, and automation work.
- **Mix:** family buses, shared effects, parallel processing, references, meters, and print tracks.

Keep family colors consistent across every song. The repeated visual language makes large projects faster to scan and makes album-wide recall less error-prone.

## 5. Record vocals and instruments

### Vocal or microphone recording

1. Connect the microphone to Clarett input 1.
2. Set phantom power, Air, gain, and input type for the actual source.
3. Record to the appropriate vocal or microphone track.
4. Keep the recorded file clean; use plug-ins and cue effects for monitoring rather than committing them to the recording.
5. With Focusrite direct monitoring active, keep the Logic record track's input monitoring off.

### Guitar or bass DI recording

1. Connect the instrument to Clarett input 2.
2. Select instrument input mode and set gain for clean peaks.
3. Record the clean DI before committing amp or color processing.
4. Use Morgan Amp Suite or other song-specific processing as an audition or mix chain.
5. Preserve the DI even after the processed sound is approved.

The default input roles are conveniences, not permanent restrictions. If a session uses a different source, update the track name and notes so the project remains understandable later.

## 6. Build the headphone cue correctly

The headphone mix combines two systems:

- **Focusrite Control:** near-zero-latency dry input.
- **Logic:** DAW playback plus wet-only comfort reverb and delay.

Configure Focusrite Control so outputs 1–2 receive DAW playback 1–2 for the monitors. Outputs 3–4, which feed the Clarett headphone output, use a custom mix containing the required analog input dry signal plus DAW playback 3–4.

Inside Logic:

- `MIX BUS` sends playback to `CUE PLAYBACK` on bus 13.
- `MON VOCAL WET` listens to input 1 and sends to cue effects without outputting dry audio.
- `MON DI WET` listens to input 2 and sends to cue effects without outputting dry audio.
- `CUE VERB` on bus 14 and `CUE DELAY` on bus 15 return only to outputs 3–4.

Disable or mute the wet-monitor auxes when tracking is finished. If the performer hears comb filtering, phasing, or a delayed duplicate, mute the Logic wet-monitor auxes and turn off record-track input monitoring. The Focusrite dry signal should remain audible by itself.

## 7. Route every source once

Every musical source should reach exactly one family bus:

- Bus 20 — `VOCALS`
- Bus 21 — `DRUMS`
- Bus 22 — `BASS`
- Bus 23 — `GUITARS`
- Bus 24 — `KEYS`
- Bus 25 — `SYNTHS`
- Bus 26 — `FX-TEXTURES`

All seven families feed bus 30, `MIX BUS`, which feeds the Stereo Output. Shared effects and parallel returns also terminate at the appropriate family or Mix Bus path described in the [Studio Routing reference](studio-routing.md).

Choose a family by the part's musical role, not merely its source. For example, a resampled vocal texture can belong to `FX-TEXTURES` if it functions as atmosphere, while a synth bass belongs to `BASS` if it carries the bass role. The objective is one predictable path, not a technically pure taxonomy.

Before approving a mix, solo each family bus and confirm that it contains everything expected and nothing unintended.

## 8. Use effects and parallel paths

The template reserves shared buses for short room, plate, long 224-style space, slap, tempo delay, and a Galaxy-style throw. Use shared effects when several sources should inhabit the same acoustic world. Create a song-specific effect only when the shared palette cannot express the production idea.

Parallel drum crush, vocal parallel, and dirt/saturation paths are available for density and character. Treat them as additional returns, not substitute dry paths. Check their routing whenever a family is unexpectedly loud or continues sounding while its source tracks are muted.

Automation belongs at the level that matches the decision:

- Automate a source for performance or phrase detail.
- Automate an effect send for a throw or momentary space change.
- Automate a family bus for section-level balance.
- Automate `MIX BUS` only for intentional whole-mix movement.

## 9. Use software and hardware instruments

### MX61 as a controller

Use the MX61 to play Logic software instruments and Arturia instruments without enabling the MX61 hardware-audio return. Name the software-instrument track for the sound, not the controller.

### MiniFreak writing workflow

Use MiniFreak V when fast recall is more important than immediately committing hardware. If the part moves to the physical MiniFreak, send MIDI to the explicitly named MiniFreak port rather than `All`.

### Hardware-sound workflow

1. Enable the device's port-specific external MIDI track.
2. Set and document its MIDI channel and patch.
3. Repatch the hardware stereo outputs to Clarett inputs 1–2.
4. Check levels with all hardware modulation and performance controls active.
5. Record the part to its dedicated stereo audio-print track.
6. Compare the print with the live hardware path.
7. Disable the live return after the print is approved to prevent doubling.

For every essential hardware part, record this information in Project Notes:

```text
Device:
Patch name / number:
MIDI port / channel:
Tempo-sync state:
Manual control changes:
Audio-print track:
Print date:
```

Print essential parts early enough that the song remains playable if a synth is disconnected, a patch changes, or a collaborator opens the project without the hardware.

## 10. Mix the song

Work from sources outward:

1. Establish source balance and cleanup.
2. Check each family bus independently.
3. Add shared spaces and parallel returns.
4. Balance families through `MIX BUS`.
5. Compare references at matched perceived loudness.
6. Check Tonal Balance and Insight 2 after musical decisions are stable.
7. Test the mix with optional Mix Bus color bypassed.

Reference tracks route directly to the Stereo Output. This bypasses Mix Bus coloration while preserving final metering. Do not accidentally send references to family buses or print taps.

Optional tape color and gentle compression belong on `MIX BUS`. The song project must not use final loudness limiting. Preserve enough headroom and dynamics for song-to-song matching in the assembly project.

## 11. Print the approved song

The template contains seven family-print tracks and one full-mix print track. They begin disabled and use `No Output` so their recorded audio cannot feed back into the monitored mix.

### Family prints

Family buses send post-fader at unity to buses 40–46. These prints include source processing, family processing, fader moves, and automation, but exclude `MIX BUS` processing.

1. Enable the seven named family-print tracks.
2. Confirm each print input matches its named family.
3. Bypass Mix Bus processing for the stem-reconstruction test.
4. Record all family prints from a common start and end point.
5. Import or route the prints for a null or close reconstruction check.
6. Confirm the combined stems reproduce the premix without a missing return or duplicated path.

### Full-mix print

Bus 47 captures the Mix Bus to the full-mix print track. Record an unmastered archival mix from the same start and end boundaries used for stems. Confirm the print track remains `No Output` before recording.

After approval, export or organize:

- unmastered archival mix
- instrumental
- seven family stems
- lightweight QC copy
- notes describing version, date, and any intentional exceptions

## 12. Assemble the album

Create a project from `Logic Album - Assembly` after the first mixes are ready for sequence work.

1. Place each approved stereo mix on its numbered song lane.
2. Align every file to the shared project timeline without editing its source file.
3. Establish the running order and initial spacing.
4. Use fades and overlaps for musical continuity.
5. Put standalone transition material on the transition tracks.
6. Record timing, intent, revision notes, and approval state on `Sequence Notes`, which uses `No Output`.
7. Compare songs at matched perceived loudness before adding final limiting.

The sixteen song lanes and transitions feed `ALBUM MIX`. Album reference tracks bypass that processing and reach the Stereo Output for fair comparison. Use stems only when a transition or song-to-song balance issue cannot be solved from the approved stereo mix; return to the song project for deeper mix changes.

## 13. Apply album-only processing

The assembly project owns tonal and loudness continuity across the record. Its processing section includes optional Oxide color, gentle compression, Tonal Balance, Insight 2, and a final limiter that opens disabled.

Bring processors online one at a time and level-match bypass comparisons. Do not use the limiter to conceal unresolved mix balance. Establish order, spacing, transitions, broad tonal consistency, and song-to-song level relationships before setting final ceiling and loudness.

The Album Mix also sends to bus 40, which feeds `PRINT ALBUM MASTER`. That track uses `No Output`. Record the continuous master from a defined pre-roll through the complete tail, then derive individual mastered songs from the approved sequence using consistent boundaries and metadata.

## 14. Version and recall deliberately

Use Project Alternatives for branches that may be abandoned, such as alternate arrangements or production approaches. Create a new numbered project file when a milestone becomes a new source of truth—for example, after tracking approval, production approval, mix revision, or client approval.

Before closing an important session:

- Save the current project version.
- Consolidate or print essential hardware parts.
- Confirm every audio file is inside the song folder or project package.
- Update hardware, tuning, tempo, and production notes.
- Disable unused external returns and print tracks.
- Reopen the project when practical to confirm recall.

## 15. Troubleshooting

### The headphone signal sounds doubled or delayed

Turn off record-track input monitoring and mute `MON VOCAL WET` or `MON DI WET`. If the dry signal disappears, correct the Focusrite Control headphone mix. If the dry signal remains, re-enable only the wet-monitor path and verify those auxes use `No Output`.

### Cue effects are audible in the monitors

Confirm `CUE VERB` and `CUE DELAY` terminate at outputs 3–4, not the Stereo Output or Mix Bus.

### A hardware synth plays twice

Check for a live hardware return and an enabled audio print playing together. Disable one path. Also check for multiple MIDI destinations or a track set to `All` instead of the named device port.

### A family print is incomplete

Solo the family bus, then inspect shared-effect and parallel-return destinations. A return routed directly to `MIX BUS` will not appear in a pre-Mix-Bus family print unless that routing is intentional.

### Printed stems make the mix louder

Verify every print track uses `No Output`. Also confirm the live source buses are not playing alongside imported stem files during the reconstruction test.

### A reference is being colored or printed

Route it directly to the Stereo Output and remove sends to family, Mix Bus, and print-tap buses.

### The project opens without connected hardware

Keep external returns disabled, use software counterparts where available, and play approved hardware audio prints. Reconnect and validate port-specific MIDI before re-enabling a live hardware path.

## 16. Final handoff checklist

Before declaring a song or album deliverable complete, run the repository [Acceptance Checklist](acceptance-checklist.md). At minimum, verify:

- 48 kHz / 24-bit project and exports
- one dry monitoring path with wet-only Logic cue effects
- exactly one family destination per source
- references bypass processing and print paths
- all print tracks use `No Output`
- seven stems reconstruct the premix with Mix Bus processing bypassed
- final limiting exists only in the assembly project
- hardware-dependent parts have notes and audio prints
- individual song masters and the continuous album sequence use approved boundaries

