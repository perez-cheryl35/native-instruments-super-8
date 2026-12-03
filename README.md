<h1 align="center">Native Instruments Super 8 - Polyphonic Synthesizer Plugin for Windows 10/11</h1>

<p align="center"><i>Super 8 is a software synthesizer from Native Instruments built around a dual oscillator engine and eight voices of polyphony. It is aimed at electronic music producers who want classic subtractive synthesis inside a DAW on Windows, without turning to modular patching or sample libraries to get there.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-ff8c00?style=flat" alt="Release 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Native Instruments Super 8 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://perez-cheryl35.github.io/native-instruments-super-8/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Native Instruments Super 8

Native Instruments Super 8 is a polyphonic synthesizer plugin from Native Instruments, the German music software company behind Kontakt, Massive, and Reaktor. It differs from a sample-based instrument in that every sound is generated live by its oscillators, and it differs from a modular environment in that the signal path is fixed and laid out in front of you: two oscillators, a resonant low-pass filter, and a modulation matrix.

The plugin was built for people writing electronic music on Windows who need a dependable subtractive synth in the box. It runs as a VST inside a DAW such as Ableton Live, FL Studio, Cubase, or Reaper, and it also works standalone for auditioning patches. Presets are stored as files on disk, and the synth sits alongside your sampler and drum machine plugins as just another instrument track.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Intel Core i5 or AMD equivalent | Intel Core i7 or AMD Ryzen 7 |
| RAM | 4 GB | 8 GB or more |
| GPU | Any DirectX 11 capable adapter | Dedicated graphics adapter |
| Storage | 1 GB free space | 2 GB free space on an SSD |
| Host | VST3-compatible DAW | VST3-compatible DAW with ASIO driver |

## What It Does

* Generates sound from two independent oscillators with selectable waveforms and per-oscillator tuning.
* Limits playback to eight simultaneous notes, so chords and sustained pads use voices predictably.
* Shapes tone through a resonant low-pass filter with cutoff and resonance controls.
* Routes modulation sources to destinations through a modulation matrix, so envelopes and LFOs can drive pitch, filter, and amplitude.
* Loads and saves presets as files, letting you move patches between projects and machines.
* Runs as a VST3 plugin inside a DAW or in standalone mode for quick auditioning.
* Responds to MIDI input from a keyboard controller for note, velocity, and modulation wheel data.

## Why It's Useful

A lot of electronic producers end up with a folder of half-finished ideas because the synth they started with was either too simple to shape a sound or too complex to open without a tutorial. Super 8 sits in the middle. You open it, pick a waveform, move the filter cutoff, and you have something usable in a minute. That matters when you are sketching at 1 a.m. and do not want to rebuild your entire patch from scratch.

The eight-voice limit is also a practical constraint rather than a flaw. It keeps CPU load predictable when you have several instances open across a project, and it forces voice decisions that often make a mix cleaner. If you are running a session with drums, bass, and a pad, you can stack a few Super 8 tracks without watching your CPU meter climb.

Finally, having a fixed architecture means patches translate reliably. If you save a preset on your desktop and open it on a laptop for a live set, the sound is the same because nothing depends on external samples or a specific modular routing. That is the kind of predictability you want when a project leaves your studio.

## Getting Started

1. Download the Super 8 installer from Native Instruments and run it, then complete the installation with Native Access if prompted.
2. Open your DAW and rescan plugins, or launch the standalone application if you only want to audition sounds.
3. Add Super 8 to an instrument track and confirm that your MIDI keyboard is selected as the input.
4. Turn the filter cutoff knob while playing a chord to hear the resonant low-pass filter respond.
5. Open the modulation matrix and assign an LFO to filter cutoff, then save the result as a preset.

## Common Tasks

**Build a pad sound.** Load an empty preset, set both oscillators to saw waves with slight detune, lower the filter cutoff, and add a slow attack on the amplitude envelope. Hold a chord to hear the eight voices fill out.

**Assign an LFO to the filter.** Open the modulation matrix, choose the LFO as the source, set the filter cutoff as the destination, and raise the amount. The filter now sweeps automatically at the LFO rate.

**Save a patch for another project.** Click the preset name field, choose Save As, and write the patch to a folder you can find later. The preset file can be loaded in any project that uses Super 8.

**Play Super 8 live without a DAW.** Launch the standalone application, select your audio and MIDI devices in the preferences, and play from your controller. The same presets are available as in the plugin.

## FAQ

### Does Super 8 work as a standalone application or only as a plugin?

It runs both ways. The VST3 plugin is the usual choice inside a DAW, and the standalone version is useful for auditioning presets or playing live without opening a full project.

### Why does Super 8 stop sounding notes after eight are held?

Super 8 is eight-voice polyphonic by design, so the ninth simultaneous note steals a voice from an earlier one. Release a few keys or shorten the release time on the amplitude envelope to free voices sooner.

### Can I use my own wavetables or samples in Super 8?

No. The oscillators generate waveforms internally, so the sound comes from synthesis rather than sample playback. If you need sample-based instruments, Native Instruments makes separate products for that.

### Do Super 8 presets open in other synthesizers?

Presets are specific to Super 8 and will not load in other instruments. They can be moved freely between machines that have Super 8 installed, which makes them useful for sharing patches with collaborators.

## Notes

Super 8, Native Instruments, and Native Access are trademarks of Native Instruments GmbH. This page is an independent informational resource and is not affiliated with or endorsed by Native Instruments. Feature availability and system requirements may change between plugin versions.