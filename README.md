# Brain-Computer Interface IronBCI-128

Low-cost, open-source **128-channel** EEG board. 16 × ADS131M08 24-bit ADCs, an STM32H743 microcontroller and an isolated USB link, on one 70 × 70 mm board.

All updates here https://pieeg.com/

![alt tag](images/photo_top_2.jpg "IronBCI-128, top side")

> ⚠️ **It is not a medical device!!! And can not be used for any medical purposes!!!**
> Research and education only. Read [Safety](#10-safety) before the first recording.

---

## Contents

1. [How it works](#1-how-it-works)
2. [Specifications](#2-specifications)
3. [The board](#3-the-board)
4. [How to connect electrodes](#4-how-to-connect-electrodes)
5. [Device pinout and channel map](#5-device-pinout-and-channel-map)
6. [STM32 programming](#6-stm32-programming)
7. [Manufacturing files](#7-manufacturing-files)
8. [Repository structure](#8-repository-structure)
9. [Status and known limitations](#9-status-and-known-limitations)
10. [Safety](#10-safety)
11. [Acknowledgements and license](#11-acknowledgements-and-license)
12. [Citation](#12-citation)
13. [Contacts](#13-contacts)

---

## 1. How it works

128 gel electrodes plug into eight 40-pin connectors around the edge of the board. Each electrode goes to the **+ input** of its own ADC channel. The **– inputs of all 128 channels are joined on the board** and go to one ear clip, the **reference**. A second ear clip goes to the board **ground**.

Sixteen ADS131M08 converters (8 channels each) sit on four SPI buses of an STM32H743. The STM32 streams the data to the computer over USB.

The whole EEG side is **galvanically isolated** from the computer:
- **Data:** ADuM3160 USB isolator (USB port **J99**).
- **Power:** SN6505B driver + Würth 750315371 transformer (USB port **J103**).

No adapter boards or extra wiring are needed: plug in the electrodes, the two ear clips and the two USB cables.

![alt tag](images/how_to_connect.png "what connects where")

## 2. Specifications

| Spec | Value |
|---|---|
| Channels | 128 EEG inputs + reference + ground |
| Converters | 16 × ADS131M08, 8 channels each, 24-bit |
| Microcontroller | STM32H743ZIT6 (Arm Cortex-M7) |
| Reference | All 128 – inputs joined on the board → ear clip 1 (J301 pin 4) |
| Ground | Ear clip 2 (J301 pin 1). No separate bias/DRL output |
| Electrode connectors | 8 × 2×20 pin, 1.27 mm pitch, SMD (4 top, 4 bottom), 16 electrodes each |
| Link to the computer | USB (J99), through the ADuM3160 isolator |
| Power | USB (J103), through an isolated DC/DC (SN6505B + transformer) |
| Extras | IMU (LSM6DS3 / LSM6DSOX), microSD slot |
| Board | 70 × 70 mm octagon, 4 layers, 1.6 mm, parts on both sides |
| Electrodes | Wet (gel) Ag/AgCl recommended |

## 3. The board

**Gerber view**

| Top | Bottom (seen from below) |
|---|---|
| ![alt tag](images/gerber_top.png "top") | ![alt tag](images/gerber_bottom.png "bottom") |

**Assembled board**

| Top | Bottom |
|---|---|
| ![alt tag](images/photo_top_1.jpg "top") | ![alt tag](images/photo_bottom_1.jpg "bottom") |
| ![alt tag](images/photo_top_2.jpg "top, side view") | ![alt tag](images/photo_bottom_2.jpg "bottom, from above") |

**Reference joined on the board.** In the original design, every channel's – pin had its own trace and had to be joined outside the board. In IronBCI-128 they are joined in copper (red = new copper).

![alt tag](images/reference_on_board.png "reference on board")

## 4. How to connect electrodes

| What | Where |
|---|---|
| 128 gel electrodes | the **+ pins** (outer row) of J201–J208, one electrode per pin |
| Ear clip 1 — **REFERENCE** | **J301 pin 4** |
| Ear clip 2 — **GROUND** | **J301 pin 1** |
| USB cable 1 — **power** | **J103** |
| USB cable 2 — **data** | **J99** (bottom side) |

> ⚠️ **Never connect anything to J301 pin 3 or to pins 20 / 40 of any J20x connector. They carry 3.3 V.**
> Pins 2 and 22 of each J20x are not used. The inner-row – pins are already joined on the board: leave them free.

![alt tag](images/ear_clips_J301.png "J301 ear clips")

## 5. Device pinout and channel map

Channel numbers follow the order the firmware sends the data (Ch 1 … Ch 128). The firmware reads the ADCs in the order ADC1, 5, 9, 13, 2, 6, 10, 14, 3, 7, 11, 15, 4, 8, 12, 16. So each connector carries **two blocks of 8 channels**, not 16 in a row.

- **Ch 1** = J201 pin 18
- **Ch 128** = J208 pin 24

| Connector | Side | Channels | ADC chips |
|---|---|---|---|
| J201 | top | 1–8, 33–40 | U101, U102 |
| J202 | bottom | 65–72, 97–104 | U103, U104 |
| J203 | top | 9–16, 41–48 | U105, U106 |
| J204 | bottom | 73–80, 105–112 | U107, U108 |
| J205 | top | 17–24, 49–56 | U109, U110 |
| J206 | bottom | 81–88, 113–120 | U111, U112 |
| J207 | top | 25–32, 57–64 | U113, U114 |
| J208 | bottom | 89–96, 121–128 | U115, U116 |

![alt tag](images/channel_map.png "channel map")

Example: J201. The number on each red pad is the channel.

![alt tag](images/pinout_J201.png "J201 pinout")

The pinout of every connector is in [docs/IronBCI128_Electrode_Wiring_and_Channels.pdf](docs/IronBCI128_Electrode_Wiring_and_Channels.pdf).

<details>
<summary><b>Full channel table (128 rows)</b></summary>

| Ch | Connector | Pin | ADC | Input |
|---|---|---|---|---|
| 1 | J201 | 18 | U101 | AIN0P |
| 2 | J201 | 16 | U101 | AIN1P |
| 3 | J201 | 14 | U101 | AIN2P |
| 4 | J201 | 12 | U101 | AIN3P |
| 5 | J201 | 10 | U101 | AIN4P |
| 6 | J201 | 8 | U101 | AIN5P |
| 7 | J201 | 6 | U101 | AIN6P |
| 8 | J201 | 4 | U101 | AIN7P |
| 9 | J203 | 18 | U105 | AIN0P |
| 10 | J203 | 16 | U105 | AIN1P |
| 11 | J203 | 14 | U105 | AIN2P |
| 12 | J203 | 12 | U105 | AIN3P |
| 13 | J203 | 10 | U105 | AIN4P |
| 14 | J203 | 8 | U105 | AIN5P |
| 15 | J203 | 6 | U105 | AIN6P |
| 16 | J203 | 4 | U105 | AIN7P |
| 17 | J205 | 18 | U109 | AIN0P |
| 18 | J205 | 16 | U109 | AIN1P |
| 19 | J205 | 14 | U109 | AIN2P |
| 20 | J205 | 12 | U109 | AIN3P |
| 21 | J205 | 10 | U109 | AIN4P |
| 22 | J205 | 8 | U109 | AIN5P |
| 23 | J205 | 6 | U109 | AIN6P |
| 24 | J205 | 4 | U109 | AIN7P |
| 25 | J207 | 18 | U113 | AIN0P |
| 26 | J207 | 16 | U113 | AIN1P |
| 27 | J207 | 14 | U113 | AIN2P |
| 28 | J207 | 12 | U113 | AIN3P |
| 29 | J207 | 10 | U113 | AIN4P |
| 30 | J207 | 8 | U113 | AIN5P |
| 31 | J207 | 6 | U113 | AIN6P |
| 32 | J207 | 4 | U113 | AIN7P |
| 33 | J201 | 38 | U102 | AIN0P |
| 34 | J201 | 36 | U102 | AIN1P |
| 35 | J201 | 34 | U102 | AIN2P |
| 36 | J201 | 32 | U102 | AIN3P |
| 37 | J201 | 30 | U102 | AIN4P |
| 38 | J201 | 28 | U102 | AIN5P |
| 39 | J201 | 26 | U102 | AIN6P |
| 40 | J201 | 24 | U102 | AIN7P |
| 41 | J203 | 38 | U106 | AIN0P |
| 42 | J203 | 36 | U106 | AIN1P |
| 43 | J203 | 34 | U106 | AIN2P |
| 44 | J203 | 32 | U106 | AIN3P |
| 45 | J203 | 30 | U106 | AIN4P |
| 46 | J203 | 28 | U106 | AIN5P |
| 47 | J203 | 26 | U106 | AIN6P |
| 48 | J203 | 24 | U106 | AIN7P |
| 49 | J205 | 38 | U110 | AIN0P |
| 50 | J205 | 36 | U110 | AIN1P |
| 51 | J205 | 34 | U110 | AIN2P |
| 52 | J205 | 32 | U110 | AIN3P |
| 53 | J205 | 30 | U110 | AIN4P |
| 54 | J205 | 28 | U110 | AIN5P |
| 55 | J205 | 26 | U110 | AIN6P |
| 56 | J205 | 24 | U110 | AIN7P |
| 57 | J207 | 38 | U114 | AIN0P |
| 58 | J207 | 36 | U114 | AIN1P |
| 59 | J207 | 34 | U114 | AIN2P |
| 60 | J207 | 32 | U114 | AIN3P |
| 61 | J207 | 30 | U114 | AIN4P |
| 62 | J207 | 28 | U114 | AIN5P |
| 63 | J207 | 26 | U114 | AIN6P |
| 64 | J207 | 24 | U114 | AIN7P |
| 65 | J202 | 18 | U103 | AIN0P |
| 66 | J202 | 16 | U103 | AIN1P |
| 67 | J202 | 14 | U103 | AIN2P |
| 68 | J202 | 12 | U103 | AIN3P |
| 69 | J202 | 10 | U103 | AIN4P |
| 70 | J202 | 8 | U103 | AIN5P |
| 71 | J202 | 6 | U103 | AIN6P |
| 72 | J202 | 4 | U103 | AIN7P |
| 73 | J204 | 18 | U107 | AIN0P |
| 74 | J204 | 16 | U107 | AIN1P |
| 75 | J204 | 14 | U107 | AIN2P |
| 76 | J204 | 12 | U107 | AIN3P |
| 77 | J204 | 10 | U107 | AIN4P |
| 78 | J204 | 8 | U107 | AIN5P |
| 79 | J204 | 6 | U107 | AIN6P |
| 80 | J204 | 4 | U107 | AIN7P |
| 81 | J206 | 18 | U111 | AIN0P |
| 82 | J206 | 16 | U111 | AIN1P |
| 83 | J206 | 14 | U111 | AIN2P |
| 84 | J206 | 12 | U111 | AIN3P |
| 85 | J206 | 10 | U111 | AIN4P |
| 86 | J206 | 8 | U111 | AIN5P |
| 87 | J206 | 6 | U111 | AIN6P |
| 88 | J206 | 4 | U111 | AIN7P |
| 89 | J208 | 18 | U115 | AIN0P |
| 90 | J208 | 16 | U115 | AIN1P |
| 91 | J208 | 14 | U115 | AIN2P |
| 92 | J208 | 12 | U115 | AIN3P |
| 93 | J208 | 10 | U115 | AIN4P |
| 94 | J208 | 8 | U115 | AIN5P |
| 95 | J208 | 6 | U115 | AIN6P |
| 96 | J208 | 4 | U115 | AIN7P |
| 97 | J202 | 38 | U104 | AIN0P |
| 98 | J202 | 36 | U104 | AIN1P |
| 99 | J202 | 34 | U104 | AIN2P |
| 100 | J202 | 32 | U104 | AIN3P |
| 101 | J202 | 30 | U104 | AIN4P |
| 102 | J202 | 28 | U104 | AIN5P |
| 103 | J202 | 26 | U104 | AIN6P |
| 104 | J202 | 24 | U104 | AIN7P |
| 105 | J204 | 38 | U108 | AIN0P |
| 106 | J204 | 36 | U108 | AIN1P |
| 107 | J204 | 34 | U108 | AIN2P |
| 108 | J204 | 32 | U108 | AIN3P |
| 109 | J204 | 30 | U108 | AIN4P |
| 110 | J204 | 28 | U108 | AIN5P |
| 111 | J204 | 26 | U108 | AIN6P |
| 112 | J204 | 24 | U108 | AIN7P |
| 113 | J206 | 38 | U112 | AIN0P |
| 114 | J206 | 36 | U112 | AIN1P |
| 115 | J206 | 34 | U112 | AIN2P |
| 116 | J206 | 32 | U112 | AIN3P |
| 117 | J206 | 30 | U112 | AIN4P |
| 118 | J206 | 28 | U112 | AIN5P |
| 119 | J206 | 26 | U112 | AIN6P |
| 120 | J206 | 24 | U112 | AIN7P |
| 121 | J208 | 38 | U116 | AIN0P |
| 122 | J208 | 36 | U116 | AIN1P |
| 123 | J208 | 34 | U116 | AIN2P |
| 124 | J208 | 32 | U116 | AIN3P |
| 125 | J208 | 30 | U116 | AIN4P |
| 126 | J208 | 28 | U116 | AIN5P |
| 127 | J208 | 26 | U116 | AIN6P |
| 128 | J208 | 24 | U116 | AIN7P |

</details>

## 6. STM32 programming

- The firmware is an STM32CubeIDE project (`firmware/`), inherited from FreeEEG128-alpha.
- Flash the `.hex` file with an ST-LINK programmer.
- It reads all 16 ADCs (128 channels) and streams them over USB (J99).
- Default settings: PGA gain 32 on every channel, external voltage reference (REF2025).

> Tip: with dry or high-offset electrodes, gain 32 can saturate. Use wet Ag/AgCl electrodes, or lower the gain to 8 or 16 in `ads131m0x.c`.

## 7. Manufacturing files

| File | Folder |
|---|---|
| Gerber + drill files | `hardware/gerber/` |
| BOM | `hardware/bom/` |
| Pick and place (top, bottom) | `hardware/pick_and_place/` |
| KiCad project | `hardware/kicad/` |

**Order settings:** 4 layers, 1.6 mm, parts on both sides. The connector pads contain small vias (0.2 mm), so choose *via-in-pad, epoxy filled and capped* if the factory offers it.

## 8. Repository structure

```
IronBCI-128/
├── README.md
├── images/                 photos, Gerber views, diagrams
├── docs/                   wiring and channel PDFs
├── hardware/
│   ├── kicad/              KiCad project
│   ├── gerber/             Gerber + drill files
│   ├── bom/                bill of materials
│   └── pick_and_place/     placement files
└── firmware/               STM32CubeIDE project and .hex
```

## 9. Status and known limitations

- **First iteration.** The first boards are assembled; EEG validation is in progress.
- **No input protection.** The electrode inputs go straight to the ADCs. Discharge yourself before touching the electrodes.
- **No bias/DRL drive.** The second ear clip is plain ground.
- **Two USB cables** are needed: J103 (power) and J99 (data).

## 10. Safety

- IronBCI-128 is **not a medical device**.
- The EEG side is isolated from USB, but the board is not certified to medical isolation standards.
- Run the laptop **on battery, unplugged from the wall**, while electrodes are on a person.
- Never connect the electrodes or ear clips to the 3.3 V pins.

## 11. Acknowledgements and license

IronBCI-128 is based on **[FreeEEG128-alpha](https://github.com/neuroidss/FreeEEG128-alpha)** by neuroidss (Dmitry). Thank you for the open design.

Changes in IronBCI-128:
- All 128 – inputs joined to the reference on the board.
- Both ear clips connect on the board (J301).
- Ready-to-order factory files.

License: **GNU Affero General Public License v3.0** (AGPL-3.0), the same as the original design. See [LICENSE](LICENSE).

## 12. Citation

Rakhmatulin, I., Parfenov, A., Traylor, Z. et al. Low-cost brain computer interface for everyday use. *Exp Brain Res* (2021). https://doi.org/10.1007/s00221-021-06231-4

## 13. Contacts

- https://pieeg.com/
- Discord: https://discord.gg/neJ45FR6Sv
- GitHub: https://github.com/pieeg-club
- Email: pieeg@pieeg.com
