<h1 align="center">Heavyocity Gravity - Cinematic Sound Design Instrument on Windows 10/11</h1>

<p align="center"><i>Heavyocity Gravity is a cinematic sound design instrument built around tempo-synced rhythmic pulses and layered tonal and noise sources. Composers working on film, games, and trailers use it to build tension, motion, and texture without starting from a blank sampler patch.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-44cc11?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-6366f1?style=flat" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Heavyocity Gravity on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://olegchauhan09.github.io/heavyocity-gravity/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Heavyocity Gravity

Heavyocity Gravity is a sound design instrument from Heavyocity that combines tonal layers, noise layers, and rhythmic pulse engines into a single playable interface. Unlike a conventional sample library where you pick one patch at a time, Gravity lets you stack and modulate multiple sources at once, so a single key press can produce a moving, textured sound that shifts with tempo.

It was built for scoring work where static sounds are not enough: action cues, trailer builds, game combat loops, and underscored tension. On Windows it runs as a plugin inside a DAW such as Ableton Live, FL Studio, Cubase, Reaper, or Studio One, and it sits alongside your other virtual instruments the same way, loaded on a track, played from a MIDI controller or piano roll, and automated through your host.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Intel Core i5 or AMD equivalent | Intel Core i7 or AMD Ryzen 7 |
| RAM | 8 GB | 16 GB or more |
| GPU or network | Any DirectX-capable display adapter | Dedicated GPU, no network needed after install |
| Storage | 20 GB free on install drive | 60 GB free on SSD |
| Host plugin format | VST3 or AAX capable DAW | 64-bit DAW with VST3 and MIDI learn |

## What It Does

* Plays layered tonal and noise sources from a single MIDI note, blending them into one composite sound.
* Locks rhythmic pulses to your project tempo so patterns stay in time when you change the BPM.
* Modulates each layer independently with envelopes, LFOs, and tempo-driven shapes.
* Routes each layer through its own filter, effects, and output path inside the instrument.
* Shapes dynamics and movement with per-layer amplitude and filter curves.
* Responds to MIDI velocity and mod wheel so performances stay expressive rather than static.
* Saves and recalls full layer, pulse, and effects states as presets you can browse and tweak.

## Why It's Useful

Building a trailer cue often means layering several instruments by hand: a low tonal drone, a noise swell, a rhythmic pulse, each on its own track with its own effects. Gravity collapses that work into one plugin, so the layers stay in sync and you spend time writing instead of wiring. If you have ever nudged a pulsing bassline back onto the grid for the fifth time, the tempo lock alone earns its place.

Film and game scoring also needs sounds that move. A held string note stays a held string note, but Gravity's sounds breathe with modulation, so a single sustained note carries the tension a scene needs. That is hard to fake with a static sampler unless you automate half a dozen parameters yourself.

The per-layer effects routing matters when you are mixing under dialogue or sound effects. You can keep the low tonal layer dry and centered while the noise layer sits wide and filtered back, all inside one instance, which makes it easier to carve space for the rest of the mix.

## Getting Started

1. Download the installer from the Heavyocity account page and run it, then point the library install path at an SSD with at least 60 GB free.
2. Open your DAW, rescan plugins if needed, and load Heavyocity Gravity as a VST3 or AAX instrument on a new software instrument track.
3. Authorize the library with your Heavyocity serial when the plugin prompts on first launch.
4. Click the preset browser, pick a pulse-based patch, and play a low note on your MIDI keyboard to hear the layers together.
5. Set your project tempo to the cue's tempo and confirm the pulse follows the grid, then adjust layer levels with the mixer faders.
6. Save the track as a DAW preset once it fits the scene so you can recall the same sound later.

## Common Tasks

**Build a tempo-synced tension riser.** Load a pulse preset, set the pulse rate to a division that fits the cue, and automate the filter cutoff upward over the build. The pulse stays locked to host tempo as you go.

**Layer a noise texture under a tonal pad.** Open the layer mixer, enable a noise source, and pull its level below the tonal layer. Use the per-layer filter to roll off the highs so the noise sits behind the pad rather than on top of it.

**Dial in expressiveness from a MIDI controller.** Assign the mod wheel to a layer's modulation depth in the modulation panel and play a sustained note while moving the wheel. This gives evolving movement without drawing automation in the DAW.

**Route one layer to a separate output for mixing.** Open the effects and routing panel, set the noise layer's output to an auxiliary bus, and send it to a reverb return in your DAW. The tonal layer stays dry while the noise gets its own space.

## FAQ

### Does Heavyocity Gravity run standalone without a DAW?
No, it loads as a plugin inside a compatible host. You need a DAW or plugin host that supports VST3 or AAX on Windows.

### Can I change the pulse rate without changing my project tempo?
Yes, the pulse engine has its own rate control expressed in note divisions, so you can set half-time, double-time, or triplet feels independent of the host BPM.

### How much disk space does the full library need?
The installed library is roughly 20 GB at minimum and can grow with additional content packs, so plan for around 60 GB free on the target drive.

### Does Gravity support MIDI learn for hardware controllers?
Yes, most continuous parameters can be mapped through your host's MIDI learn or Gravity's own assignment controls, so knobs and faders on a controller can drive layer levels and modulation.

## Notes

Heavyocity Gravity is a commercial product of Heavyocity Media. Windows, VST, AAX, and DAW names mentioned are trademarks of their respective owners. Licensing, authorization, and content updates are handled through your Heavyocity account.