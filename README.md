<p align="center">
  <img src="banner.png" alt="Mizzurna Falls Recomp — Native PC Port" width="100%">
</p>

# Mizzurna Falls Christmas Edition v2

*A native PC recompilation of the 1998 PlayStation classic — released on Christmas Day, because that is where the story begins.*

> **Version 1.0 was released on December 25, 2026 — a Christmas special.** 🎄❄️
> In *Mizzurna Falls*, the story itself takes place on December 25: a snowbound small town, a missing girl, and one Christmas Day to uncover the truth.
>
> **Version 2** is the big language and presentation update: the whole game in four languages, a modern pause menu, a remastered prologue, and a long list of polish fixes.

**Mizzurna Falls Christmas Edition** is a static recompilation (recomp) of *Mizzurna Falls* (PlayStation, 1998, Human Entertainment) that runs natively on PC — no emulator required — with modern presentation and quality-of-life improvements, while keeping the original game intact underneath.

> ⚠️ **You need your own copy of the game.** This project does **not** include the game disc, the PlayStation BIOS, or any original game data. You must supply your own legally obtained disc image (`.bin`/`.cue`) and BIOS file.

---

## ✨ What's new in Version 2

### 🌍 Four languages, the whole game

- **English, Português (Brazilian Portuguese), Español, and 日本語 (Japanese)** — selectable in-game at **OPTIONS → LANGUAGE**
- **9,370 dialogue/system messages + 105 MDT texts per language**, covering the whole game, not just the menus
- **New clean HD dialogue font** — the old pixelated dialogue font was replaced with a new clean HD font, clean and sharp in every language
- The language can also be changed from the pause menu (◀ ▶ selectors), without leaving the game

### 🎬 Presentation

- **Remastered HD prologue** with subtitles in all four languages
- **DK Fox → Human Entertainment logo sequence** at boot, with matching timing and fade
- **HD title menu** — real rendered lettering, full-screen background artwork and logo, and a clean four-item menu: **NEW GAME / LOAD GAME / OPTIONS / EXIT**, with **PRESS START** in the same large menu font
- Title-menu navigation reworked so moving through the menu no longer stutters
- **Accept/back sounds** in the title menu, OPTIONS, and the pause menu, using the game's own menu sounds
- **True 16:9 widescreen** in gameplay, filling the screen without stretching the image; menus and videos keep their correct proportions
- **High internal resolution** with **FXAA HQ anti-aliasing** and stable 3D geometry (PGXP) — no classic PS1 polygon wobble
- **Original camera** and **original city rendering by default**, faithful to the 1998 game (city rendering can be switched with the ◀ ▶ selector in the pause menu)

### ⏸️ Modern pause menu

Press **Start** during gameplay for a modern pause menu that freezes the game and the music:

- **OPÇÕES / VOLTAR AO MENU / SAIR** (Options / Back to Menu / Exit — shown in the selected language)
- ◀ ▶ selectors for language and city rendering, right inside the pause menu
- **Back to Menu** returns to the PRESS START screen without closing the game
- Confirm/cancel sounds matching the title menu

### 💾 Saves and controls

- **Saves live in your Documents folder**: `Documents\Games\Mizzurna Falls Christmas Edition\Save`, with save states in the `Save States` subfolder — updating the game folder never erases your progress
- **Modern keyboard controls**: **WASD** to move, **F** to accept/confirm (Circle), **C** to examine (Square), **Shift** to cancel/go back
- **Analog stick movement** fully working, alongside the D-pad; controller recommended
- **`data/` folder with a single game file**: on first launch you point the launcher to your disc and BIOS once; they are merged into one exclusive `data/game.data` file used by the recomp from then on
- **Direct game executable** (`MizzurnaFalls.exe`) that boots straight into the game, like a regular PC title — the launcher remains available for settings

## 🕹️ How to play

1. Download the Windows package from the [Releases](../../releases) page.
2. Extract it into a **new folder**.
3. Open the launcher once and select your own game disc (`.bin`/`.cue`) and your PlayStation BIOS — this creates `data/game.data`.
4. From then on, just run **`MizzurnaFalls.exe`** and play.

Your saves are kept separately in `Documents\Games\Mizzurna Falls Christmas Edition\Save`, so they survive updates.

## 💿 Tested disc and BIOS

- **Disc:** Japanese release **SLPS-01783** carrying the English fan translation (see Credits), as CUE/BIN — **only** this version works for now; the pure Japanese disc does **not** work yet
- **BIOS:** American **SCPH-1001**

Other dumps or BIOS versions have not been tested and are not guaranteed to work.

## 🗺️ Roadmap

- **Complete city rendering** — draw the whole town scenery at once, beyond the original draw distance
- **Remastered cutscenes** — the remaining FMVs remastered like the prologue
- **In-game recomp options** — launcher settings available inside the game's OPTIONS screen
- Continued gameplay and graphics polish

## ⚠️ Known limitations (Version 2)

- Only the tested disc (SLPS-01783 with the English fan translation — the pure Japanese disc does not work yet) and the American BIOS (SCPH-1001) are guaranteed; other dumps/BIOS may not work
- The city uses the **original rendering** by default; complete city rendering is still on the roadmap
- Only the **prologue** is remastered so far; the other cutscenes are still the original videos
- The Japanese text is our translation **from English**, not the original Japanese script, and has not had a full literary review
- If a session starts directly in gameplay from a save state without passing through the title screen, the pause-menu sounds may be silent in that session

## 🙏 Credits and license

- **Portuguese, Spanish and Japanese translations**: by **DK Fox** (Marcos Ferreira / DK Fox Studio), based on the English translation. The Japanese text was translated from English — it is **not** the original Japanese script.
- **English fan translation** (on the translated disc): by **Cirosan and nikita600**, based on the script by **Resident Evie**. This translation is **not** by DK Fox / the author of this recomp — all credit to them.
- Built on the public **psxrecomp** framework and the **mizzurna-falls-recomp** project scaffold by Alexbeav and contributors, under the **PolyForm Noncommercial License 1.0.0** (see `LICENSE` and `THIRD_PARTY_NOTICES.md` in this repository)
- The `recomp-ui` launcher component is MIT-licensed
- New menu artwork, logo, background, and icon by the project author
- *Mizzurna Falls* is a trademark of its respective owners. This is a non-commercial fan project, not affiliated with or endorsed by Human Entertainment or any rights holder. This repository contains only recompilation code and tools — **no game data, disc images, or BIOS files are distributed here**.

## 📸 Screenshots

### English

<img src="screenshots/in01.jpg" width="49%"> <img src="screenshots/in02.jpg" width="49%">
<img src="screenshots/in03.jpg" width="49%"> <img src="screenshots/in04.jpg" width="49%">
<img src="screenshots/in05.jpg" width="49%"> <img src="screenshots/in06.jpg" width="49%">

### Português

<img src="screenshots/pt01.jpg" width="49%"> <img src="screenshots/pt02.jpg" width="49%">
<img src="screenshots/pt03.jpg" width="49%"> <img src="screenshots/pt04.jpg" width="49%">
<img src="screenshots/pt05.jpg" width="49%"> <img src="screenshots/pt06.jpg" width="49%">

### Español

<img src="screenshots/s01.jpg" width="49%"> <img src="screenshots/s02.jpg" width="49%">
<img src="screenshots/s03.jpg" width="49%"> <img src="screenshots/s04.jpg" width="49%">
<img src="screenshots/s05.jpg" width="49%"> <img src="screenshots/s06.jpg" width="49%">

### 日本語

<img src="screenshots/ja01.jpg" width="49%"> <img src="screenshots/ja02.jpg" width="49%">
<img src="screenshots/ja03.jpg" width="49%"> <img src="screenshots/ja04.jpg" width="49%">
<img src="screenshots/ja06.jpg" width="49%">

---

*December 25. A quiet town under the snow. Somebody is missing. Welcome back to Mizzurna Falls.* ❄️
