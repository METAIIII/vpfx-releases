![META IIII · VPFX — Four black guitar and bass pedals with red, green, blue and violet indicators](vpfx.webp)

<p align="center"><strong>Four pedals for guitar and bass. Plug straight into your interface and play.</strong></p>
<p align="center"><a href="#downloads">Downloads</a> &nbsp; · &nbsp; <a href="#the-pedals">The pedals</a> &nbsp; · &nbsp; <a href="#installation">Installation</a> &nbsp; · &nbsp; <a href="#first-sound">First sound</a></p>

## Downloads

**[VPFX 0.1.0](https://github.com/METAIIII/vpfx-releases/releases/tag/v0.1.0)** · [Checksums](https://github.com/METAIIII/vpfx-releases/releases/download/v0.1.0/SHA256SUMS.txt) · [All versions](https://github.com/METAIIII/vpfx-releases/releases)

| Platform | Plug-in | Play without a DAW |
| --- | --- | --- |
| macOS 12+ · Apple Silicon and Intel | [VST3](https://github.com/METAIIII/vpfx-releases/releases/download/v0.1.0/VPFX-0.1.0-macOS-universal-VST3.zip) · [Audio Unit](https://github.com/METAIIII/vpfx-releases/releases/download/v0.1.0/VPFX-0.1.0-macOS-universal-AU.zip) | [Standalone](https://github.com/METAIIII/vpfx-releases/releases/download/v0.1.0/VPFX-0.1.0-macOS-universal-Standalone.zip) |
| Windows · x64 | [VST3](https://github.com/METAIIII/vpfx-releases/releases/download/v0.1.0/VPFX-0.1.0-Windows-x64-VST3.zip) | [Standalone](https://github.com/METAIIII/vpfx-releases/releases/download/v0.1.0/VPFX-0.1.0-Windows-x64-Standalone.zip) |
| Linux · x64, built on Ubuntu 24.04 | [VST3](https://github.com/METAIIII/vpfx-releases/releases/download/v0.1.0/VPFX-0.1.0-Linux-x64-VST3.zip) | [Standalone](https://github.com/METAIIII/vpfx-releases/releases/download/v0.1.0/VPFX-0.1.0-Linux-x64-Standalone.zip) |

Download one ZIP from the table above and extract it. Choose **Audio Unit** for Logic Pro or GarageBand, **VST3** for Ableton Live, REAPER or Cubase, or **Standalone** to play without a recording app.

## The pedals

| Signal path | Sound | Try this |
| --- | --- | --- |
| 🔴 **RATTHEW** | Distortion | Start with Grit at 3 for a ragged edge. Push it to 8 for long, singing notes. |
| 🟢 **Soviet Pickle** | Bass fuzz | Tune down to Drop C and keep Mix around 80% for a clear attack under the fuzz. |
| 🔵 **ECHO IIII** | Analogue-style delay | Hold a chord, turn up Repeats and ease Time back to bend the echoes up in pitch. |
| 🟣 **ALYSSA** | Chorus and room reverb | Let a clean chord ring. Turn Depth up slowly, then bring in Reverb to soften the edges. |

## Installation

Quit your DAW and unzip the download. For a plug-in, copy the **entire** `VPFX.vst3` or `VPFX.component` folder to the location below. Reopen your DAW and rescan for plug-ins.

| System | Destination |
| --- | --- |
| macOS · VST3 | `~/Library/Audio/Plug-Ins/VST3/` |
| macOS · Audio Unit | `~/Library/Audio/Plug-Ins/Components/` |
| Windows · VST3 | `C:\Program Files\Common Files\VST3\` |
| Linux · VST3 | `~/.vst3/` |

**Standalone** players can open VPFX directly and select their interface under **Audio/MIDI Settings**. Each ZIP includes an `INSTALL.txt` with platform-specific instructions.

## First sound

1. Connect your guitar or bass to the instrument input on your interface. Start with the output volume low.
2. Open VPFX on a monitored audio track or launch the standalone app. Choose your **TUNING** on the bottom rail.
3. **All four pedals start off.** Click a footswitch to turn one on. Drag a knob up or down to change the sound.
4. Turn **CAB** on for headphones or monitors. Leave it off if your amp simulator already includes a cabinet.

<details>
<summary><strong>Hearing a clean signal underneath the effects?</strong></summary>

Check the direct monitoring control on your audio interface. If you hear both the dry input and the processed track, turn down the direct signal and listen through VPFX.

</details>

## Licences

VPFX uses [JUCE 8 Starter](https://juce.com/legal/juce-8-licence/). The MIT licence in each download covers META IIII’s own code. JUCE and other third-party components retain their own licences.
