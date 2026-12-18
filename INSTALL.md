# VitaSim NX: installing on the Nintendo Switch

VitaSim NX is the Nintendo Switch port of VitaSim. It plays The Sims (2000) from the files of **your own, legally
obtained copy of The Sims**: The Sims Legacy Collection, The Sims Complete Collection or an earlier complete edition. It contains no game files and none are distributed with it.

VitaSim NX is an unofficial fan project, not affiliated with or endorsed by Electronic Arts or Maxis. The Sims is a
trademark of Electronic Arts Inc.

This guide is also inside the release zip, in `switch/vitasimnx/docs/` (with README.md, NOTICES.md and LICENSES).

---

## 0. What you need

| | |
|---|---|
| Console | A Nintendo Switch with custom firmware and the homebrew menu. **Atmosphère** |
| Homebrew menu | hbmenu (comes with Atmosphère) or **sphaira** |
| Game files | Your own copy of The Sims installed on a PC (not included), any complete edition: **The Sims Legacy Collection** (Steam / Epic Games Store), **The Sims Complete Collection**, or an earlier all-in-one edition with its expansion packs. |
| microSD space | about **2.5 GB** for the game files, plus about 200 MB for caches (more with a big custom content folder) |
| microSD card | exFAT or FAT32; a fast card (A1 / U3 or better) makes the loading faster |
| Release package | `VitaSimNX-vX.Y.Z.zip` from the [latest release](../../releases/latest) |

## 1. Copy the app to the microSD card

The zip is laid out for the **root** of the microSD card. Unzip it so that its `switch` folder merges with the
`switch` folder already on the card:

```
SD card root
└── switch/
    ├── vitasimnx/
    │   ├── vitasimnx.nro      the app
    │   ├── fonts/             bundled font (Comic Neue) and its licence
    │   └── docs/              this guide, README, NOTICES and licences
    └── vitasim/
        └── README.txt         this is where your game files go (step 2)
```

Pick one way to copy:

- **PC card reader**: power the Switch off, put the microSD card in the PC, unzip the zip to the card's root, put the
  card back.
- **USB (MTP)**: start DBI (or sphaira's MTP mode) on the Switch, connect it to the PC with a USB cable, and unzip
  into the SD card drive that appears on the PC.
- **FTP (Wi-Fi)**: run an FTP server on the Switch (the ftpsrv system module, or sphaira's FTP option), connect with
  an FTP client (for example FileZilla) to the address the Switch shows, and upload the unzipped `switch` folder to
  `/`.

For several gigabytes of game files (step 2), the card reader is by far the fastest.

## 2. Copy your game files

Copy these folders from your PC's installation of the game (for example
`C:\Program Files (x86)\Steam\steamapps\common\The Sims Legacy Collection` for the Legacy Collection, or
`C:\Program Files (x86)\Maxis\The Sims` for the Complete Collection and the earlier disc editions) into `sdmc:/switch/vitasim/`,
keeping their names and their contents as they are:

```
switch/vitasim/
├── GameData/
├── UIGraphics/
├── SoundData/
├── Music/
├── ExpansionShared/
├── ExpansionPack/
├── ExpansionPack2/ ... ExpansionPack7/
├── Downloads/             custom content (optional, see below)
├── TemplateA/ ...         every Template* folder
├── UserData/              the first neighbourhood (and your saves)
├── UserData2/ ... UserData8/   the other neighbourhoods
└── README.txt
```

- `Sims.exe` and the other `.exe` / `.dll` files are not needed.
- This is the same layout as `ux0:data/vitasim/` on the PS Vita: saves (`UserData*`) can be copied between the two,
  and to and from the PC game.
- **Custom content** (objects, skins, walls, floors) goes in `switch/vitasim/Downloads/`, as on the PC: copy your PC
  game's `Downloads` folder (subfolders are fine). Hacks that replace game files go where their readme says (usually
  `GameData/Objects/` or `ExpansionShared/`).
- **Windows fonts** for the original look (optional): copy `comic.ttf`, `times.ttf`, `cour.ttf`, `lucon.ttf` (and
  `gulim.ttc` for Korean) from `C:\Windows\Fonts` of a Windows PC you own to `switch/vitasim/Fonts/`. Without them
  the bundled Comic Neue and the Switch's system fonts are used, and every language works.
- **Translation pack** (optional): some lines have no translation in the game files of non-English editions and are
  shown in English. `VitaSimNX-vX.Y.Z-translations.zip` from the same release fills them in: unzip it to the root of
  the microSD card (it adds `switch/vitasim/lang/`). The pack also adds Vietnamese (with its font) to
  Settings > Language.

## 3. Start VitaSim NX

Start the homebrew menu **in title mode**: on the HOME menu, **hold R** while you start any game (keep holding until
the homebrew menu appears), then choose **VitaSim NX**. Or use a home-screen shortcut (step 5).

Do **not** start it from the Album: there the homebrew menu runs as an applet with about 440 MB of memory, which is
not enough (title mode has about 3.2 GB). VitaSim NX shows a warning when it was started that way.

## 4. The first start takes longer

The first start reads every game file and builds caches in `switch/vitasim/` (and indexes your Downloads folder):
expect **one to two minutes** before the neighbourhood, much longer with thousands of custom content files. Do not
switch the console off meanwhile. From the second start on it takes a few seconds.

## 5. Home-screen icon (optional)

With **sphaira**: highlight VitaSim NX in its list, press **X**, choose **Install shortcut** (forwarder), and confirm.
A VitaSim NX icon appears on the HOME menu; it starts the app in title mode with the full memory.

## 6. Updating

Replace `switch/vitasimnx/vitasimnx.nro` with the one in the new `VitaSimNX-vX.Y.Z.zip` (unzipping the whole new zip
over the old one as in step 1 does the same). Your game files, saves and settings in `switch/vitasim/` stay as they
are, and a home-screen shortcut keeps working.

## 7. Controls

| Input | Action |
|---|---|
| Left stick / touch (handheld) | Move the cursor / tap |
| Right stick | Scroll the lot |
| A | Click / confirm (OK, Yes) |
| B | Back / cancel (No, Cancel) |
| D-pad | Zoom and rotate; moves the highlight in menus and pie menus |
| L / R | Floor up / down, wall mode |
| X | Delete / sell the object in hand (the original's Delete key) |
| Y | Next Sim; held: modifier for build tools (the original's Shift) |
| ZL / ZR | Zoom out / in |
| − | Next game speed |
| + | Pause |
| − and + together | Settings: language, controls, graphics (**UI size** 1x / 1.2x / 1.3x), family helpers, cheats, About |
| HOME → Close | Quit (or the game's own Quit) |

The touch screen works in handheld mode only; docked, use the cursor. Buttons can be reassigned in Settings > Controls.

## 8. Common problems

| Problem | What to do |
|---|---|
| "Limited memory mode" warning | It was started from the Album. Start it as in step 3 (hold R on a game) or from a home-screen shortcut. |
| "Game data not found", the app closes | The game files are not in `switch/vitasim/`. Check that `switch/vitasim/GameData` and `switch/vitasim/UIGraphics` exist (not `switch/vitasim/The Sims Legacy Collection/GameData`). |
| Black screen or a long wait at the first start | Normal the first time (step 4); wait a few minutes. With a very big Downloads folder it can take much longer. |
| Slow loading | A slow microSD card makes loading slower; a fast card (A1 / U3 or better) helps. |
| Text or buttons too small / too big | Settings (− and +) > Graphics > UI size. |
| Custom content missing | It must be in `switch/vitasim/Downloads/`. New files are picked up at the next start. |

## 9. Reporting a problem

Please use the [issue tracker](https://github.com/Reyanon/VitaSim-NX/issues) and include: your Switch model and firmware,
the Atmosphère version, how you started the app (title mode / shortcut), what you did and on which lot, and a
screenshot (Capture button) if you can. Release builds do not write a log file.

See also the Known Issues in the [README](README.md#6-known-issues).
