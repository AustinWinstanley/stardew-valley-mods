# Stardew Valley Mods

This repo contains fun Stardew Valley mods. Each mod lives in its own top-level folder.

## Stack

- **SMAPI** — the Stardew Valley modding API (required by all mods)
- **Content Patcher** — data-driven mod framework; preferred over raw C# for new fish, items, events, and asset edits
- **C# / .NET** — used for mods that need custom game logic beyond what Content Patcher supports

## Repo structure

```
stardew-valley-mods/
├── SharkMod/          # Adds sharks as a catchable ocean fish
│   ├── manifest.json  # SMAPI mod metadata and Content Patcher dependency
│   ├── content.json   # Content Patcher patches (objects, fish, locations)
│   ├── i18n/          # Localisation strings
│   └── assets/        # Sprites (16×16 RGBA PNGs)
└── ...                # Future mods follow the same pattern
```

## Adding a new mod

1. Create a new folder at the repo root named after the mod.
2. Add a `manifest.json` with a unique `UniqueID` in the form `austin.<ModName>`.
3. If Content Patcher is sufficient, add a `content.json` and `assets/` as needed.
4. Add an `i18n/default.json` for any player-visible strings.
5. Add a `README.md` covering requirements, installation, and what the mod does.
6. Register the new mod in the root `README.md` table.

## Content Patcher quick reference

- **Data/Objects** — define a new item (fish, crops, etc.)
- **Data/Fish** — fishing minigame behaviour (difficulty, movement pattern, size)
- **Data/Locations → Fish** — where and when a fish spawns (`Condition`, `MinFishingLevel`, `Chance`)
- Use `TargetField` to patch nested arrays without clobbering the whole entry.
- Qualify item IDs with `(O)` when referencing them from location data (e.g. `(O)austin.SharkFishing_Shark`).

## Conventions

- Item IDs: `austin.<ModName>_<ItemName>` (matches `UniqueID` prefix)
- Sprite size: 16×16 RGBA PNG for fish and most items
- Fish sell price ballpark: common 50–200g, uncommon 200–400g, rare 400–800g
- Keep `Chance` values small for rare fish (0.03–0.08); it makes catching them feel rewarding
