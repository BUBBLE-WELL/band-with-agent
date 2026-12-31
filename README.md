# Band-with Mini

**A1 · PCB source preview** / A compact Daisy Seed guitar-effects pedal prototype.

![Band-with Mini A1 board-only CAD render](assets/a1-overview.jpg)

The A1 board adapts the open-source 125B design for a four-knob, single-footswitch layout. Designed around Daisy Seed headers, audio input/output, MIDI I/O and relay bypass circuitry.

![A1 front and back CAD views](assets/a1-sides.jpg)

| Board | Specification |
|---|---|
| Outline | 60 × 94 mm |
| Stack | 4 copper layers, 1.6268 mm nominal |
| Controls | 4 potentiometer footprints, 1 footswitch footprint |
| Source | [KiCad PCB · A1](hardware/A1/Band-with-Mini-A1.kicad_pcb) |

**Prototype status.** The historical A1 layout can be opened in KiCad. The CAD views above were rendered from its actual PCB geometry, without components; they are not photographs. Electrical bring-up, MIDI output fault tolerance and enclosure/screen clearance are not fully verified. This is a board-only source preview, not a complete schematic, assembly guide, or manufacturing release. BOM, Gerbers, missing model files and enclosure designs are deliberately omitted.

## Credits

Based on [Keith Shepherd's DaisySeedProjects / GuitarPedal125b](https://github.com/bkshepherd/DaisySeedProjects/tree/main/Hardware/GuitarPedal125b), including its upstream Rev 6 PCB. The original credit is retained on the board. Modifications: Qing, 2026.

[MIT license and upstream notice](LICENSE) · [Source note](hardware/A1/SOURCE.md)
