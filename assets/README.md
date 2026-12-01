# Custom assets

Add custom robot models, fields and joysticks here; folders with the same name as a bundled asset
replace it. This is optional — if you add nothing, the viewer uses the default bundled assets
(including the FRC KitBot and the current-season field).

Format (same as AdvantageScope custom assets): one folder per asset, named with a type prefix:

- `Robot_<Name>/config.json` + `model.glb` (+ optional component models)
- `Field3d_<Name>/config.json` + `model.glb`
- `Field2d_<Name>/config.json` + `image.png`
- `Joystick_<Name>/config.json` + images

Docs: https://docs.advantagescope.org/more-features/custom-assets

The build merges these over the bundled assets and generates `viewer/assets/index.json`.
Dotfiles and README files are ignored.

## Adding team 9609's robot

To show 9609's actual robot in the 3D field, export a `.glb` of the robot and add a
`Robot_9609/config.json` + `model.glb` folder here. Names that start with a year sort first in
Lite's list, so naming it e.g. `"2026 Mantis"` in `config.json` makes it the default when you
add a robot item.

## Keeping models small

GitHub Pages sites are limited to 1 GB, so large CAD exports are worth shrinking. Lite does not
register Draco or Meshopt decoders, so don't use those; mesh quantization works and roughly
halves file size:

```
npx @gltf-transform/cli dedup in.glb a.glb
npx @gltf-transform/cli weld a.glb b.glb
npx @gltf-transform/cli quantize b.glb out.glb
```

Unused bundled assets can be left out of the build with `excludeBundledAssets` in
`site.config.json`.
