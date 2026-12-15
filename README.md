<h1 align="center">Native Instruments Enhanced Eq - Analog-Modeled Mixing Equalizer on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-44cc11?style=flat&labelColor=24292e" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-0891b2?style=flat&labelColor=24292e" alt="Version 2026"></p>

<p align="center"><i>Native Instruments Enhanced Eq - mixing equalizer, four-band EQ, low cut filter, high cut filter</i></p>

<p align="center"><img src="./assets/cover.png" alt="Native Instruments Enhanced Eq on Windows, reference page banner" width="100%"></p>

<h2 align="center">⚙️ Windows Installer</h2>
​
<p align="center">
  <a href="https://freitaslata07.github.io/native-instruments-enhanced-eq/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a 48 dB/octave slope option to the low cut and high cut filters alongside the existing 12 and 24 dB/octave settings.
* Fixed a gain reduction glitch that appeared on the low band when switching between stereo and mono instances inside the same host session.
* Improved CPU efficiency of the analog-modeling stage by roughly 18 percent on multi-instance sessions.
* Removed the legacy 32-bit VST2 target, leaving VST3 and AAX as the only plug-in formats installed.
* Updated the bundled license manager dependency to version 1.9.2, resolving a Windows 11 activation dialog timeout.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 1.4.0 | 2026-02-17 | Filter slope options, gain glitch fix, CPU reduction |
| 1.3.2 | 2025-11-04 | Windows 11 activation fix, presets browser sort order |
| 1.3.1 | 2025-08-21 | High band saturation fix, host automation labels |
| 1.3.0 | 2025-05-09 | Mid band frequency range widened, 64-bit VST3 default |
| 1.2.4 | 2025-01-30 | Undo history across band changes, GUI scaling at 150 percent |

## Core features

* Four fully parametric bands covering low shelf, low mid, high mid, and high shelf.
* Low cut and high cut filters with selectable slopes for cleaning rumble and air.
* Analog-modeled filter curves applied per band, switchable between clean and colored response.
* Per-band gain, frequency, and Q controls with numeric readouts and keyboard entry.
* A/B snapshot comparison that stores two complete EQ settings per instance.
* VST3 and AAX plug-in builds for 64-bit Windows hosts, with full parameter automation.
* Preset browser with factory folders organized by instrument and bus usage.

## Migration from previous versions

Version 1.4 drops the 32-bit VST2 build and changes the preset storage location from the shared Native Instruments folder to a per-user directory under AppData. Existing sessions that referenced the old VST2 plug-in will report a missing plug-in until the track is reloaded with the VST3 version. Factory presets are converted automatically on first launch, but user-saved presets in the old path are not moved for you.

Before installing, open your host and export any user presets to a backup folder outside the Native Instruments directory, then close all audio applications. Run the 1.4 installer, launch any host once so the preset conversion completes, then use the Import Presets command in the preset browser menu to bring in your backed-up files. Projects saved with 1.3 or earlier should be reopened and each Enhanced Eq instance checked for band values.

## FAQ

### Does Enhanced Eq still load sessions saved with the VST2 version?
​
Sessions saved with the 32-bit VST2 build will show a missing plug-in warning. Reload the track with the VST3 build and reapply your saved preset, since parameter IDs changed between the two formats.

### Where are user presets stored after the 1.4 update?

User presets now live in the Enhanced Eq folder under your user AppData directory. The preset browser points there automatically, so no manual path setup is needed.

### Can the low cut and high cut filters run at different slopes?

Yes. Each filter has its own slope control, so you can pair a 24 dB/octave low cut with a 48 dB/octave high cut in the same instance.

### Does the A/B comparison store settings per band or per instance?

The comparison stores the entire instance state, including all four bands, both filters, and the analog response switch, so switching between A and B swaps everything at once.

## Notes

Native Instruments and Enhanced EQ are trademarks of Native Instruments GmbH. This page describes the Windows release of the plug-in; feature availability and version numbers are set by the vendor.

<!-- m:3076b5e92b -->
