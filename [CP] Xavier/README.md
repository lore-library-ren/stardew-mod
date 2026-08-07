# `[CP] Xavier` — Round 1

Xavier Shen (Love and Deepspace) as a Stardew Valley custom NPC.
A Deepspace Hunter seconded to Pelican Town by the Adventure's Guild to handle
a threat deep beneath the valley. Proud / quiet / kind. ~300 years old.

## Requirements (install once)
- [SMAPI](https://smapi.io/) · [Content Patcher](https://www.nexusmods.com/stardewvalley/mods/1915)

## Install
Drop `[CP] Xavier` into `Stardew Valley/Mods/`, launch via SMAPI.

## How to meet him in-game
Kill 10 slimes → the **Adventurer's Guild** unlocks → walk inside → the intro
event fires (Marlon introduces him). For the next 7 days, **Marlon, Demetrius,
Abigail, and Clint** will each have a line about him (conversation topic).

## Test fast
- **CJB Cheats Menu**: warp anywhere, set time/season, friendship sliders.
- SMAPI console: `debug friendship Xavier 4` (4 hearts), `debug warp Mountain`.
- SMAPI log (`StardewValley/ErrorLogs/SMAPI-latest.txt`) lists every patch CP applied.
- Validate JSON: https://contentpatcher.smapi.io/

---

## What's in round 1 (works now)
- ✅ NPC exists, romanceable, birthday **Fall 16**
- ✅ Home in the Adventurer's Guild + weekly rhythm:
     Mon/Tue/Fri/Sat wandering · **Wed** scouts the mines · **Thu** researches at the museum · **Sun** at the Guild
- ✅ Gift tastes (themed: starfruit, battery, flowers… **favorites: cherry, green tea, bean hotpot**)
- ✅ Dialogue in voice (proud/quiet/kind, 300-yr astrophysicist)
- ✅ Intro event (Marlon) + 2-heart (stargazing) + 4-heart (sword lesson)
- ✅ Town reactions from Marlon / Demetrius / Abigail / Clint
- ✅ **Bunny Plushie** furniture, buyable at the Egg Festival
- ✅ **Clay Windchimes** furniture (defined; gifting wired in phase 2)

## Phase 2 roadmap (the next rounds)
1. **Custom room above the Guild** — new `XavierRoom.tmx` (Tiled) + `Data/Locations`
   entry + an `EditMap` warp tile cut into the Guild. Move his `Home` there.
2. **Windchimes on the player's real birthday** — `Data/TriggerActions` firing
   `AddMail` on the birthday condition (verify exact 1.6 query in the SMAPI log).
3. **Marriage path** — spouse room, marriage dialogue, patio lines, a farm
   **gardening event** (his plants/balcony theme from LADS).
4. **The Skull Cavern confrontation** — 8/10-heart event chain with a custom
   monster map + Wanderer sprite; the payoff that resolves his "assignment."
5. **(Optional) real Wanderer monster** via `Data/Monsters` spawning in Skull Cavern.
6. Festivals, movie/concession reactions, mail, more heart events (6/8/10/14).

## Rename to your own author handle
```bash
grep -rl 'YourName' . | xargs sed -i 's/YourName/yourhandle/g'
```
(folder name + UniqueID will then match.)

## Files
```
[CP] Xavier/
├─ manifest.json            content.json (master)
├─ data/  character / gifts / schedule / dialogue / events
│         town_reactions / furniture / animations   (.json)
├─ i18n/default.json        ALL text (Xavier's voice lives here)
└─ assets/  sprites/Xavier.png · portraits/Xavier.png · BunnyPlush.png  (placeholders — replace)
```

## Pitfalls avoided (vs. the Caleb mod)
- No duplicated dialogue folders · no Portraiture hard-dependency · no SMAPI DLL
- Qualified item IDs `(O)268` · single `EditData`+`Include` data model
- Town reactions are **additive** (topic-keyed), never replacing vanilla lines
