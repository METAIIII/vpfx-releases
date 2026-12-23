![META IIII · VPFX — RATTHEW, ЛОЖКА, ECHO IIII and ALYSSA on a black guitar and bass pedalboard](vpfx.webp)

<p align="center"><strong>Four pedals, the PLUO amp and two speaker cabinets for guitar and bass.</strong></p>
<p align="center"><a href="#downloads">Downloads</a> &nbsp; · &nbsp; <a href="#the-pedals">The pedals</a> &nbsp; · &nbsp; <a href="#installation">Installation</a> &nbsp; · &nbsp; <a href="#first-sound">First sound</a></p>

## Downloads

**[VPFX 0.2.1](https://github.com/METAIIII/vpfx-releases/releases/tag/v0.2.1)** · [Checksums](https://github.com/METAIIII/vpfx-releases/releases/download/v0.2.1/SHA256SUMS.txt) · [All versions](https://github.com/METAIIII/vpfx-releases/releases)

| Platform | Plug-in | Play without a DAW |
| --- | --- | --- |
| macOS 12+ · Apple Silicon and Intel | [VST3](https://github.com/METAIIII/vpfx-releases/releases/download/v0.2.1/VPFX-0.2.1-macOS-universal-VST3.zip) · [Audio Unit](https://github.com/METAIIII/vpfx-releases/releases/download/v0.2.1/VPFX-0.2.1-macOS-universal-AU.zip) | [Standalone](https://github.com/METAIIII/vpfx-releases/releases/download/v0.2.1/VPFX-0.2.1-macOS-universal-Standalone.zip) |
| Windows · x64 | [VST3](https://github.com/METAIIII/vpfx-releases/releases/download/v0.2.1/VPFX-0.2.1-Windows-x64-VST3.zip) | [Standalone](https://github.com/METAIIII/vpfx-releases/releases/download/v0.2.1/VPFX-0.2.1-Windows-x64-Standalone.zip) |
| Linux · x64, built on Ubuntu 24.04 | [VST3](https://github.com/METAIIII/vpfx-releases/releases/download/v0.2.1/VPFX-0.2.1-Linux-x64-VST3.zip) | [Standalone](https://github.com/METAIIII/vpfx-releases/releases/download/v0.2.1/VPFX-0.2.1-Linux-x64-Standalone.zip) |

Download one ZIP from the table above and extract it. Choose **Audio Unit** for Logic Pro or GarageBand, **VST3** for Ableton Live, REAPER or Cubase, or **Standalone** to play without a recording app.

**Upgrading from 0.1.0?** Note your fuzz settings before updating. The pedal now appears as **SPOON** in DAW automation. You’ll need to restore its settings and reassign its automation manually.

## The pedals

| Signal path | Sound | Try this |
| --- | --- | --- |
| 🔴 **RATTHEW** | Distortion | Start with Grit at 3 for a ragged edge. Push it to 8 for long, singing notes. |
| 🟢 **ЛОЖКА** (SPOON) | Bass fuzz | Tune down to Drop C and keep Mix around 80% for a clear attack under the fuzz. |
| 🔵 **ECHO IIII** | Analogue-style delay | Hold a chord, turn up Repeats and ease Time back to bend the echoes up in pitch. |
| 🟣 **ALYSSA** | Chorus and room reverb | Let a clean chord ring. Turn Depth up slowly, then bring in Reverb to soften the edges. |

Drag the pedals by their cases to rearrange the signal from left to right. Your DAW saves the order with your session.

## PLUO amp and cabinet

Choose **Guitar** for a tight drive into a 4×12 or **Bass** for deep lows through a 4×10. To mix and match, click the cabinet selector. Shift-click to return to Auto.

Drag the taped X towards the centre for a brighter sound or towards the rim for a softer top end. Double-click the grille to reset the mic.

## Installation

Quit your DAW and unzip the download. For a plug-in, copy the **entire** `VPFX.vst3` or `VPFX.component` folder to the location below. Reopen your DAW and rescan for plug-ins.

| System | Destination |
| --- | --- |
| macOS · VST3 | `~/Library/Audio/Plug-Ins/VST3/` |
| macOS · Audio Unit | `~/Library/Audio/Plug-Ins/Components/` |
| Windows · VST3 | `C:\Program Files\Common Files\VST3\` |
| Linux · VST3 | `~/.vst3/` |

**Standalone** players can open VPFX directly and select their interface under **Audio/MIDI Settings**. Each ZIP includes an `INSTALL.txt` with platform-specific instructions. Mac builds are ad hoc signed and have not been notarized. Windows builds are unsigned.

## First sound

1. Connect your guitar or bass to the instrument input on your interface. Start with the output volume low.
2. Open VPFX on a monitored audio track or launch the standalone app. Choose your **TUNING** above the pedals.
3. **All four pedals, AMP and CAB start off.** Click a footswitch to turn one on. Drag a knob up or down to change the sound.
4. For headphones or monitors, turn on **AMP** and **CAB**. If you use another amp and cab simulator, leave both off.

<details>
<summary><strong>Hearing a clean signal underneath the effects?</strong></summary>

Check the direct monitoring control on your audio interface. If you hear both the dry input and the processed track, turn down the direct signal and listen through VPFX.

</details>

## Licences

VPFX uses [JUCE 8 Starter](https://juce.com/legal/juce-8-licence/). The MIT licence in each download covers META IIII’s own code. JUCE and other third-party components retain their own licences.
