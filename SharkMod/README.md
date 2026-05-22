# Shark Fishing

A Stardew Valley mod that adds sharks as a rare catchable fish in the ocean.

## Requirements

- [SMAPI](https://smapi.io/) 3.2.0+
- [Content Patcher](https://www.nexusmods.com/stardewvalley/mods/1915) 2.0.0+

## Installation

1. Install SMAPI and Content Patcher if you haven't already.
2. Copy the `SharkMod` folder into your `Stardew Valley/Mods/` directory.
3. Launch the game via SMAPI.

## The Shark

| Stat | Value |
|------|-------|
| Location | Ocean (Beach) |
| Seasons | Summer, Fall |
| Fishing Level | 6+ |
| Difficulty | 85 (dart) |
| Size | 36–72 inches |
| Sell Price | 600g |
| Spawn Chance | 5% (summer), 3% (fall) |

## Customization

All values are in `content.json`:

- **Rarity** — adjust `Chance` under each season entry (0.0–1.0)
- **Unlock level** — adjust `MinFishingLevel`
- **Sell price** — adjust `Price` in the Objects entry
- **Sprite** — replace `assets/shark.png` with your own 16×16 RGBA PNG

## Compatibility

Should be compatible with any other mod that doesn't also add an item named `austin.SharkFishing_Shark`.

## Credits

Created by **Austin Kate Winstanley**.
