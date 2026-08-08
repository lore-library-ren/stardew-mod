# stardew-mod

Custom Stardew Valley mods built with [Content Patcher](https://www.nexusmods.com/stardewvalley/mods/1915) + [SMAPI](https://smapi.io/).

## Mods

| Mod | Status | Description |
|-----|--------|-------------|
| **[CP] Xavier** | Round 1 (in progress) | Xavier Shen (*Love and Deepspace*) as a marriageable custom NPC — a Deepspace Hunter seconded to Pelican Town. Details in [`[CP] Xavier/README.md`](%5BCP%5D%20Xavier/README.md). |
| **[Portraiture] Xavier Portraits** | Round 1 | High-res portrait pack (2 outfits × 10 expressions) for use with the [Portraiture](https://www.nexusmods.com/stardewvalley/mods/999) mod. |

## Install
1. Install **SMAPI**, **Content Patcher**, and (for high-res portraits) **[Portraiture](https://www.nexusmods.com/stardewvalley/mods/999)**.
2. Copy `[CP] Xavier` into `Stardew Valley/Mods/`.
3. Copy `[Portraiture] Xavier Portraits` into `Stardew Valley/Mods/Portraiture/Portraits/` (⚠️ **not** directly into `Mods/` — it's Portraiture data, not a standalone mod).
4. Launch the game via SMAPI.

> Without Portraiture, Xavier still works — he'll just use the low-res 64×64 fallback portrait bundled inside `[CP] Xavier`.

## Portraits
Xavier ships **two portrait systems** (mirrors how the Caleb mod does it):

- **`[Portraiture] Xavier Portraits/`** — high-res sheets for the Portraiture mod.
  - `Xavier.png` = **Deepspace uniform** (primary).
  - `Xavier_Harness.png` = **Harness + earring** outfit (switchable in-game via Portraiture's cycle key).
  - Each sheet is a 2-column grid of 256×256 expression cells (512×1280), order:
    `neutral, pride, amused, annoyed, anger, surprise, embarrassed, love, desire, disgust` (row-major, neutral top-left = frame 0).
  - `source/` holds the original 1254×1254 art for both outfits.
- **`[CP] Xavier/assets/portraits/Xavier.png`** — 64×64 neutral **fallback** (used only if Portraiture isn't installed).

> Expression-to-frame mapping is a best guess based on the Caleb pack's working format. After testing, tell me which expressions actually animate vs. stay neutral and I'll correct the order.

## Repository layout
```
stardew-mod/
├─ [CP] Xavier/                       ← the NPC (Content Patcher)
│  └─ assets/portraits/Xavier.png     ← 64x64 native fallback
├─ [Portraiture] Xavier Portraits/    ← high-res portraits (Portraiture data)
│  ├─ Xavier.png / Xavier_Harness.png
│  └─ source/                         ← original art
└─ DISCLAIMER.md
```

See [`[CP] Xavier/README.md`](%5BCP%5D%20Xavier/README.md) for the full design notes and roadmap.
