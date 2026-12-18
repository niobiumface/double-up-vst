# Double Up

Zero-latency vocal doubler and quad stack processor for Rap & R&B in an 18-colour underground graffiti booth UI: dynamic transient tightening, 1/2/4 voices, octave layer, built-in double de-esser and RAP/RNB voicing.

<img src="docs/screenshot.png" alt="Double Up plugin window" width="780">

Free VST3 effect for Windows by [n-f.pro](https://n-f.pro/tools/double-up/). Requirements: Windows 10/11 x64 (MSVC static runtime – no VC++ Redistributable required); 64-bit DAW with VST3 support (Mono→Stereo, Stereo→Stereo, Mono→Mono) or Standalone x64 executable; Compiled with C++20 & JUCE 8.0.15 · verified with DoubleUpTests, DoubleUpBench & pluginval strictness 10.

## Download

| Version | Date | Files |
|---|---|---|
| [1.0.0](https://github.com/niobiumface/double-up-vst/releases/tag/v1.0.0) (latest) | 2026-10-25 | [DoubleUp-1.0.0-VST3.zip](https://github.com/niobiumface/double-up-vst/releases/download/v1.0.0/DoubleUp-1.0.0-VST3.zip) · [DoubleUp-1.0.0-Standalone.exe](https://github.com/niobiumface/double-up-vst/releases/download/v1.0.0/DoubleUp-1.0.0-Standalone.exe) |

Every version stays available: older builds are kept as releases here and under **Older versions** on the [n-f.pro page](https://n-f.pro/tools/double-up/). All downloads of n-f.pro are also collected in [nf-vst-downloads](https://github.com/niobiumface/nf-vst-downloads). Watch this repository (“Releases only”) to get notified about new versions.

## Install

Copy the `.vst3` folder from the ZIP to `C:\Program Files\Common Files\VST3\` and rescan plugins in your DAW.

Before installing, compare the SHA-256 checksum from the release notes: `Get-FileHash .\<file>` in PowerShell. Guide for all common DAWs: [Installing VST3 plugins on Windows](https://n-f.pro/blog/vst3-plugins-installieren/).

## License

Freeware – see [LICENSE](LICENSE).
