# D&D 5E Companion

A single-file, browser-based character sheet and session tracker for Dungeons & Dragons 5th Edition. No installation, no server, no build step — just open `index.html`.

![D&D 5E Companion](https://img.shields.io/badge/D%26D-5th%20Edition-8B0000?style=flat-square) ![Vanilla JS](https://img.shields.io/badge/Vanilla-JS-f7df1e?style=flat-square&logo=javascript&logoColor=black) ![No Dependencies](https://img.shields.io/badge/dependencies-none-brightgreen?style=flat-square)

## Features

| Tab | What it does |
|-----|-------------|
| **Character** | Ability scores, saving throws, skills, spell slots, prepared spells, passive abilities |
| **Equipment** | Weapons & armor, magic items (with charges), scrolls, consumables, inventory, gold/silver/copper — add & delete items inline |
| **Battle** | HP tracker, AC, initiative, death saves, status effects, action/bonus action/reaction reference |
| **Queue** | Initiative order tracker for combat — add allies and enemies, track HP with color-coded health bars, quick-add party members |
| **Dice** | Virtual dice roller with roll history |
| **Spells** | Spell reference wiki — import your own `spells.json`, browse by level (Cantrips–9th), expandable rows with full spell details |
| **Bestiary** | Creature reference (extensible) |

## Getting Started

1. Download or clone this repository
2. Open `index.html` in any modern browser
3. Click **Import** to load `silas.json` (example character) or your own character file
4. In the **Spells** tab, click **Import Spells** to load `spells.json`

No internet connection required after download.

## Character JSON

Your character data lives in a single `.json` file that you import/export at any time. The included `silas.json` is a fully set-up example — a Level 3 School of Divination Wizard.

Key sections:

```jsonc
{
  "character": { "name": "...", "level": 3, "race": "...", "class": "..." },
  "stats": { "STR": 8, "DEX": 12, ... },
  "combat": { "hp": 14, "hpMax": 14, "ac": 11, ... },
  "spellcasting": { "spellSlots": { "1": { "current": 4, "max": 4 } }, "preparedSpells": [...] },
  "equipment": { "weapons": [...], "magic": [...], "consumables": [...], "inventory": [...] },
  "actions": { "actions": [...], "bonusActions": [...], "reactions": [...] },
  "companions": [{ "name": "...", "race": "...", "class": "...", "hpMax": 10 }]
}
```

## Spells JSON

Spell data is stored separately from your character. The included `spells.json` contains 16 spells across 4 levels (Cantrips through 3rd). Add more spells following this schema:

```jsonc
{
  "name": "Fireball",
  "level": 3,
  "school": "Evocation",
  "castingTime": "1 Action",
  "range": "150 Feet",
  "duration": "Instantaneous",
  "components": "V, S, M (a tiny ball of bat guano and sulfur)",
  "concentration": false,
  "ritual": false,
  "description": "...",
  "higherLevels": "...",
  "spellLists": ["Sorcerer", "Wizard"]
}
```

## Battle Queue

During combat, use the **Queue** tab to:
- Add party members with one click from the quick-add bar
- Add enemies/unknown allies manually (HP is optional for creatures you don't know)
- Sort by initiative roll
- Watch HP color shift from green → yellow → orange → red as creatures take damage

## Design

Dark fantasy theme inspired by Baldur's Gate 3. Pure HTML + CSS + vanilla JavaScript — the entire app is one file with zero external dependencies.

## License

MIT — do whatever you want with it.
