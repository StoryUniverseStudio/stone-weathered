# Weathered stone

Plain grey-brown weathered stone for Blender and Cycles. Use it for fieldstones, boulders, hearths and rough walls.

This repository has materials only, with no models.

![Weathered stone, clean and blackened by a fire](images/preview.jpg)

## Files

| File | Textures |
|---|---|
| `Weathered stone.blend` | 8K, for close-ups |
| `Weathered stone - 4K.blend` | 4K |
| `Weathered stone - 1K.blend` | 1K, for backgrounds |

Each has the same material, **Weathered stone**. Keep the `maps` folder beside the files.

## How to use it

1. Link or append **Weathered stone** from one of the files.
2. That's all. It's wrapped on from all sides, so your model doesn't need a UV map. Apply the object's scale first.

[Stone](https://github.com/StoryUniverseStudio/stone) is an adjustable stone that already has everything set up.

**Scale:** the texture repeats every 80 cm, a size chosen by eye. Each object shows a different part of it.

### Optional: wear and dirt

If your model has these point attributes, from 0 to 1, the material responds to them. Without them, it looks clean.

| Attribute | Shows |
|---|---|
| `wear` | Paler edges |
| `cavity` | Dark cracks |
| `soot` | Smoke black |

The original has spots of yellow lichen, which are toned down here.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and texture sources are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

The 8K images are unchanged apart from their file names. The smaller sizes were made from them. Colours are adjusted in the material.

All textures were made by [ambientCG](https://ambientcg.com/) and released under CC0. No credit is required, but they deserve it.

| Used for | Texture | Original | Also listed at | Download used |
|---|---|---|---|---|
| Stone | Rock 050 | [ambientCG](https://ambientcg.com/a/Rock050) | [CC0 Textures](https://cc0-textures.com/t/cc0t-rock-050) | [8K JPG](https://ambientcg.com/get?file=Rock050_8K-JPG.zip) |

See [ambientCG's licence page](https://docs.ambientcg.com/license/) for their terms.

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Blender Python scripts that generate the models and materials, chose the textures, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.
- **What isn't from this process:** the texture images, which are ambientCG's work, as credited above.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.0.2:** `asset.json` now lists every material and its settings. The materials are the same
- **1.0.1:** adds tags and a thumbnail to asset.json. The Blender files are the same
- **1.0.0:** first version
