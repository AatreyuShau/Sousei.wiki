Sousei allows you to register custom block rules for terrain tops, subsurface layers, underwater beds, and complex noise patterns using JSON files

It uses Vanilla Minecraft's native `SurfaceRules.RuleSource` codec (`SurfaceRules.RuleSource.CODEC`).. This means any surface rule structure supported in vanilla noise generator settings (`noise_settings`) works natively in Sousei

During chunk generation, Sousei prepends your custom JSON surface rules directly into the dimension's active surface rule sequence

---

## File Location

Place your surface rule JSON files anywhere under the following datapack path: `data//surface_rules/.json`

> **Note**: `<entryname>` can be named **anything** (e.g., `desert_sand.json`, `crystal_peaks_surface.json`) Sousei automatically loads and merges all valid files found inside the `surface_rules/` folder..

---

## Examples

### Ex 1: Simple Underwater Block Replacement (Vanilla Biome)
This rule targets `minecraft:ocean` and places `minecraft:gravel` underwater whenever the block is submerged

`data/<namespace>/surface_rules/ocean_underwater.json`
```json
{
  "type": "minecraft:sequence",
  "sequence": [
    {
      "type": "minecraft:condition",
      "if_true": {
        "type": "minecraft:biome",
        "biome_is": [
          "minecraft:ocean"
        ]
      },
      "then_run": {
        "type": "minecraft:condition",
        "if_true": {
          "type": "minecraft:water",
          "offset": -1,
          "surface_depth_multiplier": 0,
          "add_stone_depth": false
        },
        "then_run": {
          "type": "minecraft:block",
          "result_state": {
            "Name": "minecraft:gravel"
          }
        }
      }
    }
  ]
}
```

Ex 2: Noise Pattern Surface Layer (:<custom_biome>)
This rule targets a custom biome (<namespace>:<custom_biome>) and uses a vanilla noise condition to create alternating patches of minecraft:calcite and minecraft:smooth_basalt on the surface

`data/<namespace>/surface_rules/custom_peaks.json`
```json
{
  "type": "minecraft:sequence",
  "sequence": [
    {
      "type": "minecraft:condition",
      "if_true": {
        "type": "minecraft:biome",
        "biome_is": [
          "<namespace>:<custom_biome>"
        ]
      },
      "then_run": {
        "type": "minecraft:condition",
        "if_true": {
          "type": "minecraft:above_preliminary_surface"
        },
        "then_run": {
          "type": "minecraft:sequence",
          "sequence": [
            {
              "type": "minecraft:condition",
              "if_true": {
                "type": "minecraft:noise_threshold",
                "noise": "minecraft:surface",
                "min_threshold": 0.1,
                "max_threshold": 1.0
              },
              "then_run": {
                "type": "minecraft:block",
                "result_state": {
                  "Name": "minecraft:calcite"
                }
              }
            },
            {
              "type": "minecraft:block",
              "result_state": {
                "Name": "minecraft:smooth_basalt"
              }
            }
          ]
        }
      }
    }
  ]
}
```