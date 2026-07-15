# Studio Routing

These diagrams separate the three signal paths so labels remain readable at normal Markdown widths. The song path handles creative routing and prints, the cue path handles independent headphone monitoring, and the album path handles sequencing and final delivery.

## Signal-flow diagrams

### Song routing and prints

```mermaid
flowchart LR
    ANCHOR["Anchor tracks"] --> FAMILY["Family buses<br/>20–26"]
    PROD["Production stacks"] --> FAMILY
    DRUMS["Organic Drums"] --> FAMILY
    HARDWARE["Hardware audio prints"] --> FAMILY

    FAMILY --> MIX["Bus 30<br/>MIX BUS"]
    MIX --> STEREO["Stereo Output"]
    STEREO --> MONITORS["Outputs 1–2<br/>Monitors"]

    REF["Reference"] --> STEREO

    FAMILY --> STEMTAPS["Buses 40–46"]
    STEMTAPS --> STEMPRINTS["Family prints<br/>No Output"]

    MIX --> MIXTAP["Bus 47"]
    MIXTAP --> MIXPRINT["Full-mix print<br/>No Output"]
```

### Headphone cue monitoring

```mermaid
flowchart LR
    INPUT1["Input 1<br/>Mic"] --> DIRECT["Focusrite dry mix"]
    INPUT2["Input 2<br/>DI"] --> DIRECT
    DIRECT --> PHONES["Outputs 3–4<br/>Headphones"]

    MIX["MIX BUS"] --> PLAYBACK["Bus 13<br/>Cue playback"]
    PLAYBACK --> PHONES

    INPUT1 --> VOCALWET["MON VOCAL WET"]
    INPUT2 --> DIWET["MON DI WET"]

    VOCALWET --> VERB["Bus 14<br/>Cue verb"]
    VOCALWET --> DELAY["Bus 15<br/>Cue delay"]
    DIWET --> VERB
    DIWET --> DELAY

    VERB --> PHONES
    DELAY --> PHONES
```

### Album assembly

```mermaid
flowchart LR
    MIXES["Approved song mixes"] --> LANES["16 song lanes"]
    LANES --> ALBUM["ALBUM MIX"]

    TRANS["Transitions"] --> ALBUM
    ALBUM --> PROCESS["Album processing<br/>and metering"]
    PROCESS --> OUTPUT["Stereo Output"]

    REFERENCES["Album references"] --> OUTPUT

    ALBUM --> PRINTTAP["Bus 40"]
    PRINTTAP --> MASTER["Print album master<br/>No Output"]

    NOTES["Sequence notes<br/>No Output"] -.-> LANES
```

The direct Focusrite path is the only dry live-monitoring path. Logic contributes playback and wet-only comfort effects. Print tracks use `No Output` so recorded prints cannot double the monitored signal.

## Clarett+ 2Pre

The headphone output always follows analog outputs 3–4. This configuration uses that fixed relationship intentionally.

### Focusrite Control

- Outputs 1–2: DAW Playback 1–2 only, feeding the monitor speakers.
- Outputs 3–4 / headphones: custom mix containing the required analog input dry signal plus DAW Playback 3–4.
- Input 1 default role: vocal or microphone.
- Input 2 default role: guitar or bass DI.
- Phantom power, Air, input type, and gain: set per source; do not treat them as template constants.

Focusrite Control is the source of the zero-latency dry signal. Do not add a second direct dry path from Logic.

### Logic cue path

- `MIX BUS` sends playback to `CUE PLAYBACK`, whose output is 3–4.
- `MON VOCAL WET` listens to input 1, has `No Output`, and sends only to cue reverb/delay.
- `MON DI WET` listens to input 2, has `No Output`, and sends only to cue reverb/delay.
- Cue reverb and cue delay return only to outputs 3–4.
- Disable or mute the monitor auxes when not tracking.
- Keep record-track input monitoring off when using Focusrite direct monitoring.

If a delayed or comb-filtered second dry signal is heard, mute the Logic monitor auxes first, then verify record-track input monitoring is off. The wet effects should disappear while the Focusrite dry signal remains.

## External instruments

### MiniFreak

- MIDI destination: the port explicitly named for MiniFreak, not `All`.
- Writing fallback: MiniFreak V.
- Audio capture: stereo analog outputs repatched to Clarett inputs 1–2.
- Print and document the part when it becomes essential.

### Yamaha MX61

- Default role: full-size controller for Logic and Arturia instruments.
- Hardware-sound role: port-specific external MIDI track plus disabled stereo return.
- Audio capture: stereo analog outputs repatched to Clarett inputs 1–2.
- Print and document the part when it becomes essential.

## Bus map

| Bus | Name | Destination |
| --- | --- | --- |
| 1 | FX SHORT ROOM | MIX BUS |
| 2 | FX PLATE | MIX BUS |
| 3 | FX LONG 224 | MIX BUS |
| 4 | FX SLAP | MIX BUS |
| 5 | FX TEMPO DELAY | MIX BUS |
| 6 | FX GALAXY THROW | MIX BUS |
| 10 | PAR DRUM CRUSH | MIX BUS |
| 11 | PAR VOCAL | MIX BUS |
| 12 | PAR DIRT | MIX BUS |
| 13 | CUE PLAYBACK | Output 3–4 |
| 14 | CUE VERB | Output 3–4 |
| 15 | CUE DELAY | Output 3–4 |
| 20 | VOCALS | MIX BUS |
| 21 | DRUMS | MIX BUS |
| 22 | BASS | MIX BUS |
| 23 | GUITARS | MIX BUS |
| 24 | KEYS | MIX BUS |
| 25 | SYNTHS | MIX BUS |
| 26 | FX-TEXTURES | MIX BUS |
| 30 | MIX BUS | Stereo Output |
| 40–46 | Seven family print taps | `No Output` print tracks |
| 47 | Full-mix print tap | `No Output` print track |

## Hardware patch note

Record this in Logic Project Notes for every essential hardware part:

```text
Device:
Patch name / number:
MIDI port / channel:
Tempo-sync state:
Manual control changes:
Audio-print track:
Print date:
```
