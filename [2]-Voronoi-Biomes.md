
Sousei uses a custom cellular Voronoi sampling engine to place biomes. This system offers precise control over biome scale, rarity, height ranges, climate conditions, and valid dimensions.

---

## File Location

Place your Voronoi biome JSON files under: `data/<namespace>/voronoi_biomes/<entryname>.json`

> **Note**: `<entryname>` can be named **anything** (e.g., `volcanic_peaks.json`, `biome.json`). All JSON files inside `voronoi_biomes/` are loaded automatically.

---

## Field Reference

| Field | Type | Required / Optional | Default Value | Description |
| :--- | :--- | :--- | :--- | :--- |
| `biome` | String | **Required** | N/A | The registry identifier of the target biome (e.g. `<namespace>:<custom_biome>`) |
| `max_radius` | Double | **Required** | N/A | The maximum extent/radius of the biome blob in blocks |
| `salt` | Long | **Required** | N/A | Seed salt used to hash cellular positions and roll biome placement randomness |
| `rarity` | Float | **Required** | N/A | Generation chance multiplier between `0.0` ($0\%$) and `1.0` ($100\%$) |
| `grid_cell_size` | Integer | **Required** | N/A | Grid density scalar. Multiplies the base sector size ($400$ blocks) to dictate grid spacing |
| `priority` | Integer | *Optional* | `0` | Higher priority entries take precedence over lower priority entries when Voronoi cells overlap |
| `min_radius` | Double | *Optional* | `0.0` | Minimum radius from the cell center where the biome starts generating (useful for ring shapes) |
| `inner_radius` | Double | *Optional* | `0.0` | Inner radius ratio threshold ($0.0$ to $1.0$) |
| `min_y` | Integer | *Optional* | `-64` | Minimum height ($Y$-level) bound for 3D sampling |
| `max_y` | Integer | *Optional* | `320` | Maximum height ($Y$-level) bound for 3D sampling |
| `climate` | Object | *Optional* | All ranges `[-1.0, 1.0]` | Contains climate bound objects (`min` / `max`) for `temperature`, `humidity`, `continentalness`, `erosion`, `depth`, and `weirdness` |
| `valid_parent_biomes` | Array | *Optional* | `null` (All) | Array of biome registry keys this entry is allowed to override or replace |
| `dimensions` | Array | *Optional* | Overworld, Nether, End, Custom | Array of dimension registry keys where this entry is allowed to generate |

---

## Climate Bounds Reference

Inside the `climate` object, you can specify `min` and `max` floating-point bounds for any of the following 6 parameters:

- `temperature`: Temperature range (`-1.0` to `1.0`).
- `humidity`: Humidity range (`-1.0` to `1.0`).
- `continentalness`: Continentalness noise range (`-1.0` to `1.0`).
- `erosion`: Erosion noise range (`-1.0` to `1.0`).
- `depth`: Depth noise range (`-1.0` to `1.0`).
- `weirdness`: Weirdness noise range (`-1.0` to `1.0`).

> **Note**: Omitted climate parameters automatically default to full coverage (`-1.0` to `1.0`).

---

## Complete Example

`data/<namespace>/voronoi_biomes/<entryname>.json`

```json
{
  "biome": "<namespace>:<custom_biome>",
  "priority": 10,
  "grid_cell_size": 1,
  "min_radius": 0.0,
  "max_radius": 150.0,
  "inner_radius": 0.0,
  "salt": 70707,
  "rarity": 1.0,
  "min_y": 50,
  "max_y": 85,
  "climate": {
    "continentalness": {
      "min": -0.15,
      "max": 0.45
    },
    "erosion": {
      "min": 0.25,
      "max": 1.0
    }
  },
  "dimensions": [
    "minecraft:overworld",
    "minecraft:the_end",
    "<namespace>:<dimension_name>"
  ]
}
```
