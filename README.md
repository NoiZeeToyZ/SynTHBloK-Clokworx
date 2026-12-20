# CLOKWORX

A free VCV Rack 2 module by **NoiZee ToyZ**, part of **[SynTHBloK](https://github.com/NoiZeeToyZ/SynTHBloK)**.

> **To use it, install SynTHBloK.** This repo shows the module's code, pictures and history. The module itself ships
> in SynTHBloK 2.4.1, the one free plugin with all 31 NoiZee ToyZ modules, so it never shows up twice in your rack.
> In VCV Rack: **Library**, search **SynTHBloK**, **Add**. Or download it from the [SynTHBloK releases](https://github.com/NoiZeeToyZ/SynTHBloK/releases).

<img src="images/Clokworx.png" height="380" alt="CLOKWORX in VCV Rack">

One clock for up to eight devices. Each one gets its own speed, swing, length and rolls.

## First patch

1. Patch your 1/16 clock into **CLK**, or leave it empty and set the **BPM** knob.
2. Click a lane's name under **DEVICE** and pick a module. The list shows the NoiZee ToyZ modules in your rack that CLOKWORX can drive with no cable.
3. For any other module, patch that lane's **CLK** jack to its clock input.
4. Press **RUN**.

To fill the lanes in one go, right-click and choose **Fill empty lanes with free MTX modules**.

## Each lane

Drag a value up or down, or scroll over it.

| Column | What it does |
|---|---|
| **RATE** | Speed: /4, /3, /2, dotted, 3/4, x1, 4/3, triplets, x2, x3 or x4 |
| **SWING** | 50% is straight, 75% is full swing |
| **LEN** | Restarts the device every 1 to 16 ticks, so lanes can run at different lengths |
| **ROLL ON STEP** | Light a step and it repeats very fast. The pattern waits for it, so nothing is skipped. |
| **HITS** | How many times a roll repeats, 2 to 4 |
| **CHANCE** | How often the rolls happen |
| **FILL** | Whether this lane joins in when you press FILL |

## Top row

| Control | What it does |
|---|---|
| **BPM** | Tempo, when nothing is patched into CLK |
| **RUN**, **RESET** | Start and stop, and send every lane back to step 1 |
| **FILL** | Hold it and every lane with FILL lit rolls |
| **AUTO FILL** | Does that by itself every 1, 2, 4, 8 or 16 bars |
| **LAST** | How long the auto fill lasts, in 1/16 notes |

## Jacks

| Jack | What it does |
|---|---|
| **CLK** (top) | Master clock, 1/16 notes |
| **RST** | Reset |
| **RUN** | A trigger starts or stops |
| **FILL** | A gate rolls the lanes while it is high |
| **SWG** | Adds swing to every lane |
| **ROLL** (top) | Adds to every lane's chance, 0 to 10 V |
| **CLK**, **ROLL** (each lane) | A trigger on every tick, and on each extra roll hit |

## Right-click menu

- **STOP:** silence at the end of a section, for the moment before a drop. Choose which sections (A to H), how long a section is, how long the silence lasts, and which lanes go quiet.
- **Empty every lane:** gives the devices back their own clocks
- **Every lane back to x1, no swing, no rolls:** starts over

## In this repo

Module: **CLOKWORX**. Code as in SynTHBloK 2.4.1:

- [`src/BoldFont.hpp`](src/BoldFont.hpp)
- [`src/FxEditScreen.hpp`](src/FxEditScreen.hpp)
- [`src/FxTypes.hpp`](src/FxTypes.hpp)
- [`src/JackLed.hpp`](src/JackLed.hpp)
- [`src/JackRings.hpp`](src/JackRings.hpp)
- [`src/Matrix8_ui.hpp`](src/Matrix8_ui.hpp)
- [`src/NztGrayKnob.hpp`](src/NztGrayKnob.hpp)
- [`src/NztTitleFont.hpp`](src/NztTitleFont.hpp)
- [`src/OledUi.hpp`](src/OledUi.hpp)
- [`src/PolishTheme.hpp`](src/PolishTheme.hpp)
- [`src/SharedSlot.hpp`](src/SharedSlot.hpp)
- [`src/SongLink.hpp`](src/SongLink.hpp)
- [`src/SynTHBloKClokworx.cpp`](src/SynTHBloKClokworx.cpp)
- [`src/UserHold.hpp`](src/UserHold.hpp)
- [`src/plugin.hpp`](src/plugin.hpp)

To build it, build the whole plugin: [NoiZeeToyZ/SynTHBloK](https://github.com/NoiZeeToyZ/SynTHBloK) (`make`, `make dist`, `make install`).

## History

- [This repo's history](https://github.com/NoiZeeToyZ/SynTHBloK-Clokworx/commits): updates from SynTHBloK
- [Every change to `src/SynTHBloKClokworx.cpp` in SynTHBloK](https://github.com/NoiZeeToyZ/SynTHBloK/commits/master/src/SynTHBloKClokworx.cpp)
- [All SynTHBloK releases](https://github.com/NoiZeeToyZ/SynTHBloK/releases)

## Licence

GPL-3.0-or-later (see `LICENSE.txt`). The SynTHBloK and NoiZee ToyZ names and logos are not covered by the licence.

[NoiZee ToyZ on GitHub](https://github.com/NoiZeeToyZ) · [noizeetoyz.liquidnick.com](https://noizeetoyz.liquidnick.com)
