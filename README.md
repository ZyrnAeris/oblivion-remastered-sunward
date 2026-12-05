# Sunward

**Sunward** is a mod for *The Elder Scrolls IV: Oblivion Remastered* that gives vampires a way to protect themselves from sunlight without sacrificing their other vampiric abilities.

## Features

- **Sunward Ring** — Grants immunity to sunlight damage while equipped.
- **Sunward Amulet** — Grants immunity to sunlight damage while equipped.
- Either item works independently, and wearing both is supported.
- Protection updates automatically when either item is equipped or removed.
- All other vampire abilities and weaknesses are preserved.
- Protection adjusts automatically to the player's current vampirism stage.
- Removing both items restores normal sunlight vulnerability.

## Requirements

- The Elder Scrolls IV: Oblivion Remastered
- [TES SyncMap Injector](https://www.nexusmods.com/oblivionremastered/mods/1272)
- The injector's required dependencies, including UE4SS if required by your installed version.

## Installation

Install using your preferred mod manager, such as Vortex, or install manually.

The archive must preserve this directory structure:

```text
Data/
├── Sunward.esp
└── SyncMap/
    └── Sunward.ini
```

Both files are required. The plugin provides the items and gameplay functionality; the SyncMap file provides the mesh mappings needed for the jewelry models to display correctly.

## Usage

The Sunward Ring and Sunward Amulet must currently be added to the player's inventory manually.

Open the console and use the following commands:

| Item | Original model | Form ID |
|---|---|---|
| Sunward Ring | Gold Sapphire Ring | `XX000EDC` |
| Sunward Amulet | Arnora's Amulet | `XX000EDE` |

For example:

```text
player.additem XX000EDC 1
player.additem XX000EDE 1
```

**Note:** Replace XX with the plugin's load-order prefix. This value depends on your load order.

Equip either item to gain protection from sunlight damage while retaining your other vampiric abilities. You can equip or remove either item at any time; protection updates automatically.

## Planned Content

Future development may introduce an in-world location to discover the jewelry, potentially accompanied by an associated quest and lore.

## Compatibility

Sunward modifies vampire spell handling to replace the vanilla vampire ability spells with copies that omit the sunlight damage effect while protected.

Compatibility with other mods that modify vampire abilities or the same records has not been established.

## Source

The `Source/` directory contains the exported quest script source.

## License

Original source code and original mod content are licensed under the MIT License. This license does not grant rights to Bethesda's game assets or other third-party content.
