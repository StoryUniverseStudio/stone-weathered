# Weathered stone: notes for AI agents

Plain grey-brown weathered stone for Blender and Cycles. There are no models here. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | Textures |
|---|---|
| `Weathered stone.blend` | 8K |
| `Weathered stone - 4K.blend` | 4K |
| `Weathered stone - 1K.blend` | 1K |
| `maps/` | The images. Every `.blend` finds them by relative path, so keep the folder beside the files |
| `asset.json` | The version, and where the textures came from. It needs no other repositories. [Format](https://github.com/StoryUniverseStudio/asset-format) |

Material names are the same in all three files, so one can be swapped for another.

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Weathered stone.blend", link=True, relative=False) as (src, dst):
    dst.materials = ['Weathered stone']
material = dst.materials[0]
```

Link rather than append where you can. The 8K images are large, and linking avoids copies.

## What to rely on

- **No UVs needed.** It uses object coordinates with box projection, so the object's scale should be 1.
- **It shifts for each object,** using Object Info's Random. Renaming or copying an object can change which part shows.
- **The surface comes from the height map** as bump, not from a normal map, because normal maps don't work with box projection.
- **Optional point attributes, 0 to 1:** `wear`, `cavity` and `soot`. A model without them looks clean, not broken.

## Change it

- There's no build script. Edit the material in Blender, and make the same change in all three files.
- Test on a model such as [Stone](https://github.com/StoryUniverseStudio/stone), close up and from a few metres away.
- Keep the material names the same, because other scenes link to them by name.
- The 8K images are the maker's originals. Adjust colours in the material, not in the images.
