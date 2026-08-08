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
  - `Xavier.png` = **Deepspace uniform** (primary); `Xavier_Harness.png` = **Harness + earring** (switch in-game — press `P` in dialogue).
  - Each sheet is a 2-column grid of 256×256 cells (512×768), 6 frames row-major.
  - `source/` holds the original 1254×1254 art for both outfits.
- **`[CP] Xavier/assets/portraits/Xavier.png`** — 64×64 **multi-frame fallback** (single column, 6 frames). Used if Portraiture isn't installed; same emotion mapping, lower-res.

### Emotion → expression map
Drop these codes into any dialogue or event line to switch the portrait:

| Code | Emotion | Expression |
|------|---------|------------|
| *(none)* | neutral | neutral |
| `$h` | happy | amused |
| `$s` | sad | embarrassed |
| `$a` | angry | anger |
| `$l` | love | desire |
| `$u` | unique | surprise |

Frame order on both sheets = `[neutral, amused, embarrassed, anger, desire, surprise]` (indices 0–5). This assumes the game maps the emotion codes to frames in that index order — if a code shows the wrong face in-game, the order just needs rotating (a one-line fix).

## Repository layout
```
stardew-mod/
├─ [CP] Xavier/                       ← the NPC (Content Patcher)
│  └─ assets/portraits/Xavier.png     ← 64x384 multi-frame native fallback
├─ [Portraiture] Xavier Portraits/    ← high-res portraits (Portraiture data)
│  ├─ Xavier.png / Xavier_Harness.png
│  └─ source/                         ← original art
└─ DISCLAIMER.md
```

See [`[CP] Xavier/README.md`](%5BCP%5D%20Xavier/README.md) for the full design notes and roadmap.
