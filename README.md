# HbA1c optical sensor board

Markand Joshi · Dazzle Robotics · Hardware internship

This two-layer prototype explores how an STM8 microcontroller can capture a photodiode signal under controlled illumination. Three RGB LEDs surround the photodiode. The analog front end converts photocurrent to voltage and feeds three gain paths to the microcontroller.

**Prototype status** · Preliminary bench tests covered LED drive, optical response, amplification and STM8 signal capture. Optical alignment and calibration were still in progress. The project does not establish HbA1c measurement accuracy or clinical suitability.

| Component side | Reverse side |
| --- | --- |
| ![Component-side render](docs/top.jpg) | ![Reverse-side render](docs/bottom.jpg) |

[View schematic](docs/schematic.pdf) · [View front and back copper and silkscreen](docs/layers.pdf) · [Component list](docs/components.csv)

## Signal path

- IC1 (LM1117-5.0) regulates the 12 V input to 5 V.
- IC2 (STM8S003F3P) controls the three RGB LEDs (U4 to U6) through the red, green and blue drive signals. The bench work focused on red and blue illumination.
- D1 (VTB1112H) feeds the transimpedance stage. The TL074 stages provide multiple output levels for sampling.

| Schematic signal | STM8 pin |
| --- | ---: |
| `AIN_PD_GAIN_1X` | 14 |
| `AIN_PD_GAIN_6X` | 19 |
| `AIN_PD_GAIN_11X` | 20 |

The gain figures in the table are net labels. The internship notes describe a 1 V reference and nominal 5.55× and 11× amplification paths. The middle path has different names in the schematic and layout, as detailed below.

| Assembled prototype | PCB layout |
| --- | --- |
| ![Bench photograph showing the LED and photodiode arrangement](docs/prototype.jpg) | ![Routing and board outline in KiCad](docs/layout.png) |

Board images are from figures 40 to 43 of the internship report.

## Open the design

Open [the KiCad 8 project](hardware/Dazzle_project_5_updated.kicad_pro) from a local checkout. The [schematic](hardware/Dazzle_project_5_updated.kicad_sch) and [PCB](hardware/Dazzle_project_5_updated.kicad_pcb) retain their original electrical design and routing. Five machine-specific 3D model references now use `${KIPRJMOD}/models/`. The custom models, firmware and calibration data were unavailable. Use the archived renders for the original 3D views.

The component list contains 73 entries including mounting holes and placeholder values. Confirm values and footprints before ordering parts.

## Design checks

**Resolve the open issues before fabrication.** KiCad CLI 10.0.8 produced the following results in the review environment.

| Check | Findings |
| --- | --- |
| [PCB design rules](docs/drc.txt) | Zero unrouted connections. Six clearance errors, with a minimum observed gap of 0.0601 mm against a 0.1 mm rule. Five outline errors flag intersecting Edge.Cuts near the upper right. |
| PCB warnings | 73 footprint library warnings and nine silkscreen warnings. |
| Schematic and PCB comparison | IC2 pad 19 and R9 pad 1 use `AIN_PD_GAIN_5.55X` on the board and `AIN_PD_GAIN_6X` in the schematic. Verify the intended gain and reconcile both labels. |
| [Electrical rules](docs/erc.txt) | Zero errors and 236 warnings, including 233 library warnings and three off-grid warnings. |

To repeat the checks from the repository root, run

```sh
kicad-cli sch erc -o erc-local.txt hardware/Dazzle_project_5_updated.kicad_sch
kicad-cli pcb drc --schematic-parity -o drc-local.txt hardware/Dazzle_project_5_updated.kicad_pcb
```

Library warnings may vary with the installed KiCad libraries.
