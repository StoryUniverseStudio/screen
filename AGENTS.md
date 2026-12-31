# Screen: notes for AI agents

Flat computer screens for Blender and Cycles: off, or on with a plain fade. There are no models here. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Screen.blend", link=True, relative=False) as (src, dst):
    dst.materials = ['Screen off', 'Blue screen on', 'White screen on', 'Dark screen on']
material = dst.materials[0]
```

## What to rely on

- **Materials:** **Screen off**, **Blue screen on**, **White screen on**, **Dark screen on**.
- **UVs:** `UVMap`, where 1 unit is 1 metre.
- **Optional point attributes, 0 to 1:** `grime`.

## Change it

The script is `screen/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Look at it close up and from a few metres away.
