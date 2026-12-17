# Brit Crusher

**Find Your British Voice.**

<p align="center">
  <img alt="Brit Crusher" title="Brit Crusher" src="docs/preview.png">
</p>

Sometimes you want a touch of bluesy grit. Sometimes you need that unmistakable rock crunch. And sometimes, only full-blown hard rock will do.

Brit Crusher brings all three within reach, with three distinct neural-modelled channels inspired by classic British overdrive designs.

Every detail matters: dedicated models and a meticulously developed 3-band EQ.

**Explore. Craft. Find. Enjoy your own sound!**

This plugin models a real analog pedal that we developed, inspired by Blues Breaker and Drive Master.

*All model and brand names are trademarks of their respective owners. They are used for identification purposes only; FMR Labs is not affiliated with, endorsed or sponsored by any of them.*

---

Distributed as a free **Windows and macOS** plugin, in **VST3** and **CLAP** formats, by [FMR Labs](https://github.com/FMR-Labs). Built using **iPlug2**.

> [!WARNING]
> The **macOS build is untested**: it has only been compiled (GitHub Actions), never run on a real Mac or in a DAW. It is a **universal build (Apple Silicon and Intel), macOS 13 or later**, and neither architecture has been run yet. **Beta testers wanted**: if you have a Mac, please report your results (macOS version, Mac type Intel or Apple Silicon, DAW) by opening an issue or writing to FMRLabsVST@gmail.com.

## Features

* 3 channel selectable with a lever switch
* Controls: **Gain**, **Volume**, **Bass**, **Middle**, **Treble**, **Channel**, **Bypass**
* Mono or stereo (`1-1`, `2-2`), independent processing per channel
* Input level LED around bypass foot switch (green / orange / red)
* Star-shaped activation LED
* Click-free channel switching (short mute fade)
* Runs at any host sample rate: the engine works at 48 kHz, with automatic resampling when the host runs at another rate. The resampler latency is reported to the host.
* Lightweight: small recurrent neural network per model, no allocation or lock on the audio thread

## Signal chain

```
Host (any fs, 1-2 ch)
 → [fs ≠ 48 kHz] resampling → 48 kHz
 → neural model (driven by Gain and channel)
 → Bass / Middle / Treble
 → Volume
 → [fs ≠ 48 kHz] resampling → host fs
```

## Level indicators

| Indicator | Measured | Green | Orange | Red |
|---|---|---|---|---|
| Input LED | Level after PreGain | below -9 dB | below -3 dB | above |

Input LED thresholds are relative to a 4.5 full scale.

## Installation (Windows)

> Binaries will be published on the **[Releases](../../releases)** page. Until then, there is nothing to download.

Download the latest `.zip` for your system from the **[Releases](../../releases)** page. It contains the plugins (`.vst3` and `.clap`) and a `README_FMR_BritCrusher.txt` (installation, license, third-party notices).

**Windows**
1. Extract the `.vst3` and `.clap` files.
2. Copy `NeuralPreamp.vst3` into your VST3 folder (usually `C:\Program Files\Common Files\VST3`).
3. Copy `NeuralPreamp.clap` into your CLAP folder (usually `C:\Program Files\Common Files\CLAP`).
4. Rescan plugins in your DAW.

**macOS** (Apple Silicon and Intel, macOS 13+, untested)
1. Extract `NeuralPreamp.vst3` and `NeuralPreamp.clap`.
2. Copy `NeuralPreamp.vst3` into `/Library/Audio/Plug-Ins/VST3/`.
3. Copy `NeuralPreamp.clap` into `/Library/Audio/Plug-Ins/CLAP/`.
4. Rescan plugins in your DAW.

The macOS plugins are only ad-hoc signed (no Apple Developer ID, not notarized), so Gatekeeper may block them. If it does, remove the quarantine flag:

`xattr -dr com.apple.quarantine /Library/Audio/Plug-Ins/VST3/NeuralPreamp.vst3`

`xattr -dr com.apple.quarantine /Library/Audio/Plug-Ins/CLAP/NeuralPreamp.clap`

## About this repository (source code notice)

This repository contains the **iPlug2 wrapper and UI** of Brit Crusher: plugin class, parameters, UI layout, resources and CMake project.

* **The DSP engine is closed source and not included.** `CMakeLists.txt`, `BritCrusher.cpp`, `BritCrusherDSP.cpp` and `BritCrusherGUI.cpp` reference it through `../FMR_Library/` (neural network inference, weights, EQ, resampler, pot curves, filters, and a custom UI control). **The project cannot be compiled from this repository alone.**
* **Images are not included** (the knob and background bitmaps). See [THIRD_PARTY.md](THIRD_PARTY.md) for their origin and licenses.
* It is published to share iPlug2 UI and parameter patterns, track issues and host documentation. Pre-compiled binaries will be distributed through GitHub Releases.

### Layout

| File | Role |
|---|---|
| `BritCrusher.h / .cpp` | Plugin class, parameters |
| `BritCrusherDSP.h / .cpp` | Plugin audio callback |
| `BritCrusherGUI.h / .cpp` | Plugin UI |
| `config.h` | iPlug2 plugin configuration (IDs, channels, UI size, resources) |
| `CMakeLists.txt` | iPlug2 CMake project (VST3 and CLAP targets) |
| `resources/` | Windows resources (`main.rc`, `resource.h`); images are not included |

### Building the wrapper structure (reference only)

Requires [iPlug2](https://github.com/iPlug2/iPlug2), CMake ≥ 3.14, a C++20 compiler, and the engine sources placed in `../FMR_Library/`:

```
cmake -B build -DIPLUG2_DIR=<path to iPlug2>
cmake --build build --config Release
```

## License

* **Source code in this repository** (iPlug2 UI and wrapper): [MIT License](LICENSE). The MIT license covers the code only. Fonts and images are not part of this repository and keep their own terms, see [THIRD_PARTY.md](THIRD_PARTY.md).
* **Compiled binaries (`.vst3`)**: **Freeware**. Free to use in both personal and commercial music productions. You may redistribute the original, unmodified archive, free of charge. Reverse engineering, decompiling, reselling, or redistributing modified binaries is prohibited.

*VST is a trademark of Steinberg Media Technologies GmbH.*

> **Note:** FMR Labs is an independent personal project and is not affiliated with FMR Audio.
