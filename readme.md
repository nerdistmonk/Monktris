# Monktris

An authentic, retro-faithful falling-block puzzle engine built in C11 using **SDL3** and `libvorbisfile`. 

---

## Features

- High Score Tables
- 3 Unique Music Tracks
- Colorful design
- Gamepad support

---

## Default Controls

| Action | Keyboard | Gamepad (Standard Layout) |
|---|---|---|
| **Move Left / Right** | Left / Right Arrow | D-Pad Left / Right or Left Stick |
| **Soft Drop** | Down Arrow | D-Pad Down or Left Stick Down |
| **Rotate Clockwise (A)** | `X` | South Button (`A` / Cross) or East Button (`B` / Circle) |
| **Rotate Counter-Clockwise (B)** | `Z` | West Button (`X` / Square) |
| **Start / Pause** | `Enter` | `Start` |
| **Select** | Right `Shift` | `Back` / `Select` |
| **Toggle Fullscreen** | `F11` | — |

---

## Prerequisites (Linux)

Install the required build tools, SDL3 development packages, and Vorbis libraries:

Builds on GCC with cmake

---

## Building and Running

1. Clone or navigate to the project directory:
   ```bash
   cd Monktris
   ```

2. Run the build_release script

*(The CMake build process automatically copies the `snd/` audio assets and `gamecontrollerdb.txt` directly to the `build/` directory.)*

---

## Licensing and Credit

Released under GPL2, designed by R.Shaklfrd, programmed by Google Gemini with additional work by Claude.

Original Tetris concept, design, and programming: Alexey L. Pajitnov

Not associated with The Tetris Company, ELORG or Nintendo.
