<p align="center">
  <img src="switch/vitasim-logo.png" width="420" alt="VitaSim NX">
</p>

<h1 align="center">VitaSim NX</h1>

<p align="center">
  <b>A port of The Sims 1 (PC) to the Nintendo Switch</b><br>
  plays every complete PC edition, with all expansion packs, from your own game files<br>
  <i>Vita</i> is Latin for "life" &middot; the Nintendo Switch port of VitaSim
</p>

<p align="center">
  <a href="https://github.com/Reyanon/VitaSim"><b>&#127918; Looking for the PS Vita version? &rarr; Reyanon/VitaSim</b></a><br>
  <sub>Platform-specific fixes may have separate releases.</sub>
</p>

<div align="center">
  <video src="https://github.com/user-attachments/assets/88efea2e-ad06-4220-b98e-960583aacfaf" controls width="720"></video>
  <p><a href="https://youtu.be/VcT5PNLP-e8">Watch on YouTube</a></p>
</div>

<p align="center">
  <img src="media/zoom.gif" width="720" alt="Smooth two-finger zoom on the Switch touch screen"><br>
  <b>Smooth two-finger zoom</b>: pinch the touch screen to zoom in and out continuously, not in fixed steps
  (<a href="media/zoom.mp4">full-quality video</a>)
</p>

<table align="center">
  <tr>
    <td><img src="media/live.jpg" width="420" alt="Live mode"></td>
    <td><img src="media/pip.jpg" width="420" alt="Picture-in-picture view of a Sim"></td>
  </tr>
  <tr>
    <td align="center">Live mode with the new touch interface</td>
    <td align="center">Picture-in-picture: keep an eye on another Sim</td>
  </tr>
  <tr>
    <td><img src="media/buy.jpg" width="420" alt="Buy mode"></td>
    <td><img src="media/build.jpg" width="420" alt="Build mode"></td>
  </tr>
  <tr>
    <td align="center">Buy mode: every object, with its catalogue card</td>
    <td align="center">Build mode: every tool, with its catalogue card</td>
  </tr>
</table>

> **VitaSim NX is a port of The Sims 1 for PC to the Nintendo Switch.** It works with every complete edition of the PC game: **The Sims Legacy Collection** (Steam / Epic Games Store),
> **The Sims Complete Collection**, and the earlier all-in-one editions. Copy the files of your own
> installed game; VitaSim NX contains no game files.

---

> The VitaSim logo is an original design inspired by The Sims. VitaSim NX is an unofficial fan project. It is not
> affiliated with, endorsed or sponsored by Electronic Arts, Maxis or Nintendo. The Sims is a trademark of Electronic
> Arts Inc.; Nintendo Switch is a trademark of Nintendo. VitaSim NX contains no game files and none are distributed
> with it: it needs your own, legally obtained copy of the game. To play, use your own installed copy of **The Sims
> Legacy Collection** (Steam / Epic Games Store), **The Sims Complete Collection** or an earlier complete edition, and
> copy its files to the Switch.

## Table of Contents

1. [Introduction](#1-introduction)
2. [Status](#2-status)
3. [Requirements](#3-requirements)
4. [Installation](#4-installation)
5. [Controls](#5-controls)
6. [Known Issues](#6-known-issues)
7. [License and Credits](#7-license-and-credits)
8. [Support](#8-support)

---

## 1. Introduction

VitaSim NX is a port of The Sims 1 (PC) to the Nintendo Switch. It runs on VitaSim, a new engine written from scratch that plays The Sims (2000) from the files of your own copy of the game:
The Sims Legacy Collection, The Sims Complete Collection or an earlier complete edition. It aims to look and behave as closely as possible to the original PC game. VitaSim NX is that
engine on the Nintendo Switch; the PS Vita version is at [Reyanon/VitaSim](https://github.com/Reyanon/VitaSim).
Platform-specific fixes may have separate releases.

The game is shown on the Switch's 1280x720 screen with a choice of interface: the original screens, or the new
touch-friendly interface with movable windows, a picture-in-picture view of a Sim and smooth two-finger zoom.

## 2. Status

The port of The Sims 1 (PC) is playable from the neighbourhood through every expansion pack's areas (Downtown, Vacation Island, Old Town,
Studio Town, Magic Town), with live, buy and build modes, Create-A-Family, the family bin, the photo album,
saving and loading.

- 60 fps, using the Switch's CPU cores for drawing the lot.
- Interface size 1x / 1.2x / 1.3x (Settings > Graphics).
- The new interface's neighbourhood is a full-screen, scrollable map with a top bar, lot cards, the family bin and
  its own Create-A-Family / Create-A-Sim screens.
- 17 languages: English, French, German, Italian, Spanish, Dutch, Danish, Swedish, Norwegian, Finnish,
  Portuguese, Polish, Japanese, Korean, Simplified Chinese, Traditional Chinese and Thai, plus Vietnamese with the
  translation pack.
- Standard two-floor saves use the original format and can be copied between Switch, PS Vita and the PC game.
- Optional **Maximum 12-floor houses** (Settings > Tweaks, off by default): in New UI, building on the upper floor
  unlocks the next floor, up to 12; the view follows the selected floor. Original UI keeps two-floor controls. Disabling the tweak preserves upper floors.
  High-rise saves are for Switch: Vita refuses to load them, and PC compatibility is not guaranteed. Back up saves first.
- The app checks GitHub for new releases and can update itself.

This is a work in progress: see [Known Issues](#6-known-issues).

## 3. Requirements

- A Nintendo Switch with custom firmware (Atmosphère) and a homebrew menu (hbmenu or sphaira).
- Your own copy of The Sims for the PC (not included), any complete edition:
  - **The Sims Legacy Collection** (Steam / Epic Games Store),
  - **The Sims Complete Collection**,
  - or an earlier all-in-one edition of the game with its expansion packs.
- About 2.5 GB free on the microSD card for your installed files, plus about 200 MB for caches.

## 4. Installation

The port runs on the files of your own installed copy of The Sims 1 for PC; nothing of the game is included.

The step-by-step guide, with pictures of the folder layout, is [INSTALL.md](INSTALL.md). In short:

1. Download `VitaSimNX-vX.Y.Z.zip` from the [latest release](../../releases/latest) and unzip it to the root of the
   microSD card (its `switch` folder merges with the card's).
2. Copy the files of your own installed game (`GameData`, `UIGraphics`, `SoundData`, `Music`,
   `ExpansionShared`, `ExpansionPack` ... `ExpansionPack7`, `Downloads`, the `Template*` folders and `UserData` ...
   `UserData8`) to `sdmc:/switch/vitasim/`. `Sims.exe` is not needed.
3. Start the homebrew menu in **title mode** (hold R while starting a game) and choose VitaSim NX, or install a
   home-screen shortcut with sphaira. Starting from the Album leaves too little memory.

The first start builds caches and takes a minute or two.

## 5. Controls

| Input | Action |
|---|---|
| Touch screen (handheld) | Tap, drag to scroll, two fingers to zoom |
| Left stick | Move the cursor |
| Right stick | Scroll the lot |
| A / B | Click, confirm / back, cancel |
| D-pad | Zoom and rotate; moves the highlight in menus and pie menus |
| L / R | Floor up / down, wall mode |
| X | Delete / sell the object in hand (the original's Delete key) |
| Y | Next Sim; held: modifier for build tools (the original's Shift) |
| ZL / ZR | Zoom out / in |
| L3 / R3 (stick click) | Follow the selected Sim / hide or show the HUD |
| − / + | Next game speed / pause |
| − and + together | Settings: language, controls, graphics, family helpers, cheats, About |

Buttons, including L3, R3, ZL and ZR, can be reassigned in Settings > Controls. Assigning one of these buttons
disables its default shortcut. The − and + combination remains reserved for Settings.

## 6. Known Issues

VitaSim NX is a work in progress. Occasional short hitches remain, mostly in the first minute after a lot opens.

Please report problems on the [issue tracker](https://github.com/Reyanon/VitaSim-NX/issues): your Switch model and
firmware, how you started the app, what you did and on which lot, and a screenshot if you can.

## 7. License and Credits

VitaSim NX, the Nintendo Switch port of The Sims 1 (PC), is closed source. The parts by others and their licences are listed in [NOTICES.md](NOTICES.md); the
licence texts are in [LICENSES](LICENSES). The release zip carries this README, INSTALL.md, NOTICES.md and LICENSES
in `switch/vitasimnx/docs/`.

The Sims, its files and artwork are the property of Electronic Arts Inc. and are not part of this project.
VitaSim NX is an unofficial fan project, not affiliated with or endorsed by Electronic Arts, Maxis or Nintendo.

## 8. Support

If you enjoy VitaSim, you can support its development on [Patreon](https://www.patreon.com/Reyanon) or Ko-fi:

<a href="https://ko-fi.com/reyanon"><img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="Support me on Ko-fi"></a>
