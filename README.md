# Wood Stairs — Fabric, Minecraft 26.2

Adds stairs with plank treads and bark sides for all 12 vanilla wood families and 14 Biomes O’ Plenty families.

Mod ID: `bark_stairs`.

## Download

[Download on CurseForge](https://www.curseforge.com/minecraft/mc-mods/wood-stairs)
| [GitHub releases](https://github.com/LieutenantKhaos/Wood-Stairs/releases)
| [Changelog](CHANGELOG.md)

| Minecraft | Mod version | Loader | Source |
|---|---|---|---|
| 26.3 | 1.1.0 | Fabric | [minecraft-26.3](https://github.com/LieutenantKhaos/Wood-Stairs/tree/minecraft-26.3) |
| 26.2 | 1.0.0 | Fabric | [main](https://github.com/LieutenantKhaos/Wood-Stairs/tree/main) |

## Features

- Straight, inner-corner, and outer-corner stair shapes.
- Vanilla stair placement, upside-down stairs, and waterlogging.

## Install

This branch targets **Minecraft 26.2**, **Java 25**, **Fabric Loader 0.19.3+**, and **Fabric API 0.156.0+26.2**.

Put one matching JAR in `mods`. Biomes O’ Plenty is optional and enables its own wood variants.

Wood Stairs adds blocks and items, so install the mod on both client and server when playing multiplayer.

## Built-in resource packs

Open **Options > Resource Packs** to select a style. Both packs are already included in the mod JAR; no separate ZIP is needed.

- **Default:** plank tops and vertical risers; bark exterior sides.
- **Wood Stairs (Alternative):** plank tops; bark exterior sides and vertical risers.
- **Wood Stairs (Programmer Art):** follows Minecraft's Programmer Art textures. Enable Minecraft's Programmer Art pack too. Vanilla families only.

If using Alternative and Programmer Art together, place **Alternative above Programmer Art**.

## Preview

### Default

![Wood Stairs with plank risers](docs/images/WoodStairs-all-types-labeled.png)

### Alternative

![Wood Stairs with bark risers](docs/images/WoodStairs-bark-risers-labeled.png)

The previews show outer-corner, inner-corner, and straight stairs for each wood family.

## Build

Use Java 25 and the included Gradle wrapper:

Windows: `gradlew.bat clean build`

Other systems: `./gradlew clean build`

Output: `build/libs/wood-stairs-1.0.0.jar`.

Sources and resource definitions are under `src/main`. The Java entrypoint was recovered from the supplied compiled mod and rebuilt against Fabric; registry IDs and existing block behavior are retained.

See [VALIDATION.md](VALIDATION.md) for checks and remaining in-game testing.

## Credits and license

Design and maintenance by LieutenantKhaos, with AI assistance for development, debugging, and documentation. The supplied mod declares **CC0-1.0**, preserved in [LICENSE](LICENSE). Minecraft and Biomes O' Plenty textures shown in the previews belong to their respective authors; their texture PNGs are not bundled with this project.
