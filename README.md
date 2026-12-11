# #BRANCHORKS DnB MiXX AudioVisualizer

**Version 1.0 Final** · Real-time browser-based audio visualization for **Drum & Bass, Techstep and Neurofunk**.

A standalone HTML5 audio visualizer with a sci-tech / CRT-inspired aesthetic, designed for displaying mixes, breaks and bass-heavy music in fullscreen.

## Video demonstration

[Watch #BRANCHORKS DnB MiXX AudioVisualizer on YouTube](https://youtu.be/9EF1Us30JJ4?si=hYNvrLjnNxOWRUN6)

## Features

- Real-time waveform oscilloscope using the Web Audio API
- 96-bar logarithmic FFT spectrum display
- Animated geometric fields, chromatic aberration and CRT-style scanlines
- Bass-transient-responsive visual effects
- Load a local audio file (MP3, WAV, FLAC and other browser-supported formats)
- Capture shared tab or system audio when supported by the browser
- Three-beep countdown before local-file playback
- Fullscreen presentation and hideable controls
- Single-file HTML, CSS and JavaScript; no external libraries or server required

## Run locally

1. Download `index.html` from this repository.
2. Open it in a modern browser, preferably Edge or Chrome.
3. Choose **LOAD MIX** and select a local audio file.
4. Allow the countdown to complete and enjoy the visualization.

Alternatively, open the GitHub Pages site if the repository owner has enabled Pages.

## Controls

| Control | Action |
| --- | --- |
| **LOAD MIX** | Choose an audio file from your device |
| **CAPTURE SYSTEM / TAB AUDIO** | Request browser screen/tab sharing with audio |
| **STOP CAPTURE** | Stop shared-audio capture |
| **FULLSCREEN** or **F** | Toggle fullscreen |
| **HIDE UI** or **H** | Toggle the control panel |

**Note:** To use system/tab capture, select an audio-sharing option in the browser prompt. Availability depends on the browser, operating system and sharing permissions. The visualizer does not record or export video; the countdown prepares playback for external screen recording.

## Technical notes

The visualizer uses the HTML Canvas 2D API and Web Audio API (`AudioContext`, `AnalyserNode`) for animation and audio analysis. Locally selected audio files are loaded with an in-browser object URL. The page itself does not upload the selected audio to a server.

## License

**Copyright (C) 2026 #BRANCHORKS contributors.**

This project is licensed under the **GNU General Public License version 3.0 only (GPL-3.0-only)**. You may use, study, modify and redistribute the source code under the conditions of that license, including its copyleft requirements for distribution of derivative works.

See the repository's `LICENSE` file for the complete license terms, or read the [official GNU GPL v3.0](https://www.gnu.org/licenses/gpl-3.0.en.html).

This software is provided **without warranty**, to the extent permitted by applicable law.

## Project

**#BRANCHORKS** · DnB / Techstep / Neurofunk · **DnB MiXX AudioVisualizer 1.0 Final**
