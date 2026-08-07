# stardew-mod

Custom Stardew Valley mods built with [Content Patcher](https://www.nexusmods.com/stardewvalley/mods/1915) + [SMAPI](https://smapi.io/).

## Mods

| Mod | Status | Description |
|-----|--------|-------------|
| **[CP] Xavier** | Round 1 (in progress) | Xavier Shen (*Love and Deepspace*) as a marriageable custom NPC — a Deepspace Hunter seconded to Pelican Town. Details in [`[CP] Xavier/README.md`](%5BCP%5D%20Xavier/README.md). |

## Install
1. Install **SMAPI** and **Content Patcher**.
2. Copy the mod folder(s) (e.g. `[CP] Xavier`) into `Stardew Valley/Mods/`.
3. Launch the game via SMAPI.

## Repository layout
```
stardew-mod/
├─ [CP] Xavier/      ← one self-contained mod per top-level folder
│  ├─ manifest.json
│  ├─ content.json
│  ├─ data/          ← all game-data edits (EditData)
│  ├─ i18n/          ← all player-facing text
│  └─ assets/        ← sprites, portraits, maps
└─ DISCLAIMER.md
```

See [`[CP] Xavier/README.md`](%5BCP%5D%20Xavier/README.md) for the full design notes and roadmap.
