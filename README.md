<h1 align="center">Motu Digital Performer - Multitrack MIDI and Audio Workstation for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2b8a3e?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-6f42c1?style=flat" alt="Release 2026"></p>

<p align="center"><i>Motu Digital Performer - multitrack recording, film scoring, MIDI sequencing, mixing console</i></p>

<p align="center"><img src="./assets/cover.png" alt="Motu Digital Performer on Windows, reference page banner" width="100%"></p>

<h2 align="center">⬇️ Quick Setup for Windows</h2>

<p align="center">
  <a href="https://colin-castillo1992.github.io/motu-digital-performer/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Motu Digital Performer

Motu Digital Performer is a digital audio workstation from MOTU for recording, editing, and mixing multitrack MIDI and audio. It includes scoring and video sync tools used in film, TV, and game production.
​
## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Intel Core i3 or AMD equivalent | Intel Core i7 or AMD Ryzen 7 |
| RAM | 8 GB | 16 GB or more |
| GPU | DirectX 11 compatible | Dedicated GPU with 2 GB VRAM |
| Storage | 20 GB free for install | SSD with 50 GB free plus separate audio drive |
| Audio hardware | ASIO-compatible interface | Low-latency ASIO interface with MIDI I/O |

## Recipes

### Recipe 1: Set up an audio track and record a take

Capture a live input to a new mono audio track.

1. Choose Project > Add Track > Mono Audio Track.
2. In the Track Inspector, select your ASIO interface as the input and set the monitor level.
3. Enable the record button on the track, arm transport record, and press Play.
4. Press Space to stop, then choose Take > Keep to commit the take.
​
**Gotcha:** Record-enabled tracks pull from the input assigned in the Audio Bundles window, so remap bundles there if the wrong channel is captured.

### Recipe 2: Quantize a MIDI performance to the grid

Tighten recorded MIDI notes to a musical grid.

1. Open the MIDI Editor (double-click the region) and select the notes to adjust.
2. Choose Region > Quantize and pick a grid value such as 1/16 note.
3. Set Strength below 100 percent to preserve some human feel, then click Apply.
4. Audition with Space and undo via Ctrl+Z if the result sounds stiff.

**Gotcha:** Quantizing a region with tempo changes can shift notes across bar lines, so check the conductor track before applying.

### Recipe 3: Sync a video and score to picture

Import a movie and align a cue to the timeline.

1. Choose Project > Movie > Add Movie and load your video file.
2. Set the Movie window frame rate to match the source, then drag the movie to bar 1.
3. Enable the Conductor Track (Project > Conductor Track) and add tempo and meter markers.
4. Compose or import stems on tracks beneath the video and scrub with the Movie window playhead.

**Gotcha:** A frame rate mismatch between the project and the movie file causes drift over long cues, so confirm both values before scoring.

### Recipe 4: Build a drum kit from MIDI and audio loops

Combine a software instrument and audio loops into one groove.

1. Add an Instrument Track and load a drum plugin, then record or draw a pattern in the Drum Editor.
2. Choose Project > Add Track > Audio Track and import loops via the Soundbite window.
3. Drag loops onto the audio track and drag their edges to match the pattern length.
4. Set region loop and duplicate the region across the arrangement (Region > Repeat).

**Gotcha:** Imported loops may not follow project tempo unless Tempo Lock is enabled on the soundbite, so time-stretch in the Soundbite window first.

### Recipe 5: Apply and automate a plugin effect

Add reverb to a vocal and ride the send level over time.

1. Insert a reverb plugin on an aux bus created via Project > Add Track > Aux Track.
2. On the vocal track, open the Mixing Board (Ctrl+Shift+M) and raise the send to that bus.
3. Enable automation (Mix > Automation Setup), arm the send fader, and record fader moves.
4. Play back and edit automation breakpoints in the automation lane.

**Gotcha:** Automation only records when the track is in a write or touch mode, so set the automation mode before moving the fader.

### Recipe 6: Export stems for a mix deliverable

Bounce individual tracks to WAV stems for mastering or handoff.
​
1. Select the tracks to export and route each to its own output in the Bundles window.
2. Choose File > Bounce to Disk and set the source to the tracks or outputs you need.
3. Pick WAV, sample rate, bit depth, and enable one file per source.
4. Choose a destination folder and click Bounce.

**Gotcha:** Effects on the master bus get printed into every stem unless you bypass them or route stems to direct outputs first.

## FAQ

### Can Digital Performer open Pro Tools or Logic projects?

It imports AAF, OMF, and Standard MIDI Files, so you can bring sessions over, but plugin settings and some track routing will not translate and need rebuilding.

### Does the Windows version support all the same plugins as the Mac version?

VST3 and AU-style plugin formats differ across platforms; Windows builds use VST3 and the plugin must ship a Windows binary, so verify compatibility with each vendor.

### How does Digital Performer handle video formats for scoring?

It imports QuickTime and other supported movie files and reads their timecode, but codec support depends on installed decoders, so convert exotic formats before importing.

### Can I run multiple hardware interfaces at once?

Digital Performer works with one ASIO driver at a time; to use several interfaces, aggregate them through your interface vendor's driver or a virtual aggregate tool.

## Notes

Motu Digital Performer and MOTU are trademarks of Mark of the Unicorn, Inc. This page is an independent informational reference and is not affiliated with or endorsed by MOTU. Product features and menus may vary by version.

<!-- m:2e6e7f9487 -->

