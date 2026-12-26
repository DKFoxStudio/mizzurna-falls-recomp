<p align="center">
  <img src="banner.png" alt="Mizzurna Falls Recomp — Native PC Port" width="100%">
</p>

# Mizzurna Falls Recomp — Christmas Edition

*A native PC recompilation of the 1998 PlayStation classic — released on Christmas Day, because that is where the story begins.*

> **Released on December 25, 2026 — a Christmas special.** 🎄❄️
> In *Mizzurna Falls*, the story itself takes place on December 25: a snowbound small town, a missing girl, and one Christmas Day to uncover the truth. This first version was released on that very date, as a tribute to the game's setting.

**Mizzurna Falls Recomp — Christmas Edition** is a static recompilation (recomp) of *Mizzurna Falls* (PlayStation, 1998, Human Entertainment) that runs natively on PC — no emulator required — with modern presentation, quality-of-life improvements, and a brand-new menu, while keeping the original game intact underneath.

> ⚠️ **You need your own copy of the game.** This project does **not** include the game disc, the PlayStation BIOS, or any original game data. You must supply your own legally obtained disc image (`.bin`/`.cue`) and BIOS file.

---

## ✨ What's in Version 1.0

- **New HD title menu** in the style of the game — real rendered lettering (no more pixelated painted text), new full-screen background artwork and logo, smooth logo rise animation, and a clean four-item menu: **NEW GAME / LOAD GAME / OPTIONS / EXIT**
- **OPTIONS menu** with language selection (English / Português — interface ready, dialogue translation on the roadmap), render mode, vibration toggle, and back
- **True 16:9 widescreen**, filling the screen without stretching the image
- **High internal resolution** with antialiasing and stable 3D geometry (PGXP) — no classic PS1 polygon wobble
- **Analog stick movement** fully working, alongside the D-pad
- **`data/` folder with a single game file**: on first launch you point the launcher to your disc and BIOS once; they are merged into one exclusive `data/game.data` file used by the recomp from then on
- **Direct game executable** (`MizzurnaFalls.exe`) that boots straight into the game, like a regular PC title — the launcher remains available for settings
- **Original city rendering by default** — faithful to the 1998 game; an enhanced render mode is available as an option (OPTIONS → RENDER) and is still experimental
- Skippable boot logos, sharp dialogue text, and a launcher themed to match the game

## 🕹️ How to play

1. Download the Windows package from the [Releases](../../releases) page.
2. Extract it into a **new folder**.
3. Open the launcher once and select your own game disc (`.bin`/`.cue`) and your PlayStation BIOS — this creates `data/game.data`.
4. From then on, just run **`MizzurnaFalls.exe`** and play.

When updating to a newer version, extract it into a new folder and copy your `data/` folder over — no need to select the disc and BIOS again.

### Which disc and BIOS?

Version 1.0 was developed and tested with:

- **Game disc:** the Japanese release (**SLPS-01783**) with a pre-existing **English fan translation** applied — this is the version shown in the trailer and screenshots, with English dialogue. **That English translation was not made by this project's author**; it is an earlier fan translation by other people, and all credit for it belongs to them. The translations planned by this project (Brazilian Portuguese, Spanish, and Japanese) are still to come.
- **BIOS:** the **American PlayStation BIOS (SCPH-1001)**.

The original pure Japanese disc (same serial, SLPS-01783) is expected to work as well, since the executable structure is the same — but it has not been tested yet in this version, and dialogue would be in Japanese. Other BIOS versions are also untested; SCPH-1001 is the recommended one for now.

## 🗺️ Roadmap

Version 1.0 is the beginning. Planned for upcoming releases:

- **Complete city rendering** — draw the whole town scenery at once, beyond the original draw distance
- **Remastered cutscenes** — 1080p remastered FMVs packaged inside the game, with a toggle
- **Gameplay and graphics improvements** — continued polish across the whole experience
- **Full translations** — Brazilian Portuguese 🇧🇷, Spanish 🇪🇸, and Japanese 🇯🇵, selectable from the OPTIONS language menu
- **In-game recomp options** — launcher settings available inside the game's OPTIONS screen
- **Free camera** — orbit the camera with the right stick to see the character's face, with a toggle back to the original camera

## ⚠️ Known limitations (Version 1.0)

- The city uses the **original rendering** by default; the enhanced mode is optional and experimental
- Dialogue is still in English — full translations are on the roadmap above
- The title menu may feel slightly slow on some systems at very high internal resolutions

## 🙏 Credits and license

- Built on the public **psxrecomp** framework and the **mizzurna-falls-recomp** project scaffold by Alexbeav and contributors, under the **PolyForm Noncommercial License 1.0.0** (see `LICENSE` and `THIRD_PARTY_NOTICES.md` in this repository)
- The `recomp-ui` launcher component is MIT-licensed
- New menu artwork, logo, background, and icon by the project author
- *Mizzurna Falls* is a trademark of its respective owners. This is a non-commercial fan project, not affiliated with or endorsed by Human Entertainment or any rights holder. This repository contains only recompilation code and tools — **no game data, disc images, or BIOS files are distributed here**.

---

*December 25. A quiet town under the snow. Somebody is missing. Welcome back to Mizzurna Falls.* ❄️
