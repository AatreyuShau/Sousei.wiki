
**Sousei** is a lightweight, server-side framework library designed to simplify biome generation and surface block placement across all Minecraft dimensions

It replaces standard noise-matching constraints with a cellular Voronoi sampling engine that supports multi-condition filtering and natural border distortion

---

## contents

| **Wiki Page** | **Description** |
| :--- | :--- |
| **[ Setup & Dependency](%5B1%5D-Dependency-Setup)** | Adding Sousei as a Gradle dependency in your mod project |
| **[ Voronoi Biomes Guide](%5B2%5D-Voronoi-Biomes)** | Complete JSON specification for placing biomes using Sousei |
| **[ Surface Rules Guide](%5B3%5D-Surface-Rules)** | Guide on custom Surface Rules |

---

## Core Features

- **Universal Dimension Support**: Inject biomes seamlessly into the Overworld, Nether, The End, or custom dimensions
- **Data-Driven Configuration**: Fully configurable via JSON datapacks loaded under `data/<namespace>/` for both biome and surface rules
- **Smooth Voronoi Boundaries**: Organic domain warping prevents harsh rectangular chunk edges
- **Fine Placement Control**: Minimize micro-biomes and provide better shaping control (size, spacing, rarity, y clamp, biome parenting)
- **Compatibility**: Designed to provide better compatibility with vanilla datapacks and other mods