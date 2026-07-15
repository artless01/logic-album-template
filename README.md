# Logic Album Template

A progressive-reveal Logic Pro 12.3 system for writing, producing, mixing, and assembling a cohesive album without opening every song into a seventy-track console.

## Canonical artifacts

- `templates/Logic Album - Song.logicx` — one evolving project per song.
- `templates/Logic Album - Assembly.logicx` — sequencing, transitions, album processing, and delivery.
- `docs/template-user-guide.md` — practical start-to-finish operating guide for both templates.
- `docs/studio-routing.md` — Clarett+ 2Pre, MiniFreak, MX61, bus, and print routing.
- `docs/acceptance-checklist.md` — required validation before installing or copying the templates.

The validated templates are copied to Logic's user Project Templates directory for everyday use. The versions in this repository remain the canonical blank projects.

## Quick start

1. Create a new song from `Logic Album - Song`; do not record directly into the canonical repository copy.
2. Immediately save it as `NN - Title/NN - Title v001.logicx`.
3. Confirm 48 kHz, 24-bit recording, Clarett inputs 1–2, and the independent headphone cue on outputs 3–4.
4. Write with the visible anchor tracks. Reveal production stacks only when the arrangement needs them.
5. Route every source to one family bus, then mix through `MIX BUS` without final loudness limiting.
6. Print an approved stereo mix and optional family stems, then sequence those files in `Logic Album - Assembly`.

See the [Template User Guide](docs/template-user-guide.md) for detailed workflows and the [Studio Routing reference](docs/studio-routing.md) for signal-flow diagrams and bus assignments.

## Album constants

- Logic Pro 12.3
- 48 kHz / 24-bit
- Progressive-reveal workflow
- Modern-organic default palette
- Clarett+ 2Pre: outputs 1–2 monitors; outputs 3–4 headphones
- Seven family stems: `DRUMS`, `BASS`, `GUITARS`, `KEYS`, `SYNTHS`, `VOCALS`, `FX-TEXTURES`
- Full stereo mix: `MIX`

## Song folder convention

```text
NN - Title/
├── NN - Title v001.logicx
├── Audio/
├── References/
├── Mixes/
├── Stems/
└── Notes/
```

Use Project Alternatives for arrangement or production experiments inside a milestone. Create a numbered project version when tracking, production, or a mix milestone is approved.

## Hardware recall rule

For a MiniFreak or MX61 part, record the device, patch name and number, MIDI channel, tempo-sync state, and manual control changes in Project Notes. Print the part to audio as soon as it becomes essential to the arrangement.

## Delivery set

Each approved song produces:

- mastered 48 kHz / 24-bit WAV
- unmastered archival mix
- instrumental
- seven family stems
- lightweight QC listening copy

Distribution derivatives are made from the approved album master. Song projects do not contain final loudness limiting.
