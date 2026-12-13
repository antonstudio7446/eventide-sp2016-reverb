<h1 align="center">Eventide Sp2016 Reverb - Studio Reverb Plugin for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-4c9a2a?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-7e57c2?style=flat" alt="Release 2026"></p>

<p align="center"><i>Eventide Sp2016 Reverb - reverb plugin, room algorithm, plate algorithm, stereo spread</i></p>

<p align="center"><img src="./assets/cover.png" alt="Eventide Sp2016 Reverb on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">✅ PowerShell Setup Button</h2>

<p align="center">
  <a href="https://antonstudio7446.github.io/eventide-sp2016-reverb/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Eventide Sp2016 Reverb

Eventide Sp2016 Reverb is a studio reverb plugin from Eventide that recreates the SP2016 hardware unit. It offers room and plate algorithms, adjustable decay, and stereo spread controls, aimed at mixing and post-production engineers working on the Windows desktop.
​
## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Intel Core i3 or AMD equivalent | Intel Core i5 / Ryzen 5 or better |
| RAM | 4 GB | 8 GB or more |
| GPU | Not required | Not required |
| Storage | 200 MB free | 500 MB free |
| Plugin formats | VST3, AAX (64-bit) | VST3 in a 64-bit DAW host |

## Recipes

### Recipe 1: Load Sp2016 on a vocal bus

Place the reverb on a bus so several vocal tracks share one space.
​
1. Create a stereo FX return track in your DAW.
2. Insert Sp2016 Reverb as a VST3 on that return.
3. Set the algorithm to Plate and pick a preset close to your target.
4. Send your vocal tracks to the return and balance the send levels.

**Gotcha:** Loading Sp2016 directly on each vocal track instead of a return duplicates CPU load and splits the reverb image.

### Recipe 2: Dial in a short room for drums

Tighten a drum kit with a small room sound instead of a long tail.

1. Select the Room algorithm from the algorithm menu.
2. Lower the Decay control to a short value under one second.
3. Reduce the Mix knob so the dry kit stays dominant.
4. Narrow the Stereo Spread to keep the image centered.

**Gotcha:** Too much Stereo Spread on a close drum room smears the kick and snare position, so keep spread modest.
​
### Recipe 3: Match the decay to the tempo

Set reverb time so the tail breathes with the track instead of fighting it.

1. Note the song tempo in BPM.
2. Pick a decay length that lands near a quarter or half note at that tempo.
3. Set the Decay control on Sp2016 to that value.
4. A/B bypass to confirm the tail no longer clashes with the groove.

**Gotcha:** Long decays on fast tempos build up mud between beats, so check the low end with a high-pass before the reverb.

### Recipe 4: Create a plate for post-production dialogue

Give narration or voice-over a subtle plate without washing out intelligibility.

1. Insert Sp2016 Reverb on the dialogue bus.
2. Choose the Plate algorithm.
3. Set Decay short and pull the Mix down to a low percentage.
4. High-pass the return so low rumble does not enter the reverb.

**Gotcha:** A plate on dialogue needs a much shorter decay and lower mix than on music, or consonants smear.

### Recipe 5: Save a custom preset for reuse

Capture your tuned settings so the next session starts from the same space.

1. Adjust algorithm, decay, and spread to taste.
2. Open the preset menu in the plugin header.
3. Choose Save As and name the preset by room type and use.
4. Recall the preset from the preset browser in a later session.

**Gotcha:** Presets store algorithm and decay but not your DAW send level, so rebalance sends after loading.

### Recipe 6: Automate decay for a scene change

Morph the reverb time during a transition to move from tight to open.

1. Enable the Decay parameter for automation in your DAW.
2. Place an automation point at the start of the section.
3. Add a second point at the transition with a longer decay value.
4. Play back and smooth the curve so it ramps gradually.

**Gotcha:** Stepped automation on Decay can zipper audibly, so use a linear ramp rather than jump points.

## FAQ

### Does Sp2016 Reverb work in a 32-bit DAW?

No. The plugin ships as 64-bit VST3 and AAX, so it requires a 64-bit host on Windows 10 or 11.

### Can I run Sp2016 Reverb without an iLok?

Activation is handled through Eventide's licensing system; check the current activation method on the Eventide account page before installing.

### What is the difference between the Room and Plate algorithms?

Room simulates a physical space with early reflections, while Plate emulates a metal plate with a dense, bright tail. Choose Room for natural spaces and Plate for vocals and dialogue.

### Does changing the Stereo Spread affect CPU load?

No. Stereo Spread only changes the width of the output image and does not add processing cost.

## Notes

Eventide and SP2016 are trademarks of Eventide Inc. This page is an informational guide for the Windows plugin and is not affiliated with or endorsed by Eventide. Refer to Eventide's official documentation for current specifications and licensing.

<!-- m:4c87a8388d -->

