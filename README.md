# STL Rebuild golden parts

The fixed reference parts for [STL Rebuild for SolidCraft](https://github.com/glitchau/stl-rebuild-solidcraft). Each is a SolidCraft design with named design dimensions. The test exports each one as an STL, rebuilds it with the plugin, and compares the rebuild with the original.

The originals here never change. A golden result only means something if the part it was measured against stays the same, so the plugin's runner checks each file's SHA-256 against `manifest.json` before using it. To add parts, append new numbered folders. Don't edit or replace existing ones. If a part's definition turns out to be wrong, add a corrected part under a new number and say which one it replaces.

## Layout

```
manifest.json              every part: number, name, folder, description, the SHA-256 of
                           original.sc, and its volume, bounding box and face types
parts/NN-<name>/
  original.sc              the design (SolidCraft 0.52.0)
  build.json               the SolidCraft command script it was built from
  design.json              what it is, its design dimensions, and the features it was made from
  measure.json             the original as SolidCraft measured it: volume, area, box, faces
```

Units are millimetres, and Z is up.

## The parts

| Numbers | Parts |
|---|---|
| 01–10 | A mounting plate, an L bracket, a flanged bushing, a V-pulley, a stepped shaft, a pillow block, a clamp block, a hex standoff, a slotted link, a shelled enclosure lid |
| 11–14 | Open racks like a printed storage box: a U-channel, a ribbed tray, a rail frame, an arch rack |
| 15–26 | A star plate, a keyhole plate, a countersunk strip, a pocket with an island, a stepped block, a T-slot block, a dovetail slide, a gusset angle, a cross plate, a washer, a flatted spacer, a domed knob |
| 27–38 | A keyed pulley and shaft, a hex bolt blank, a flanged pipe, a funnel, a round-end pin, an open box, a drafted boss, a chamfered cube, a filleted cube, a hinge leaf, a bearing housing |
| 39–50 | A lattice plate, a slotted disc, a cable clip, a corner bracket, a cross-drilled bar, a wedge, a rectangular tube, a grooved standoff, a U-handle, a snap hook, a heat sink, a sloped block |
| 51–60 | Fillets and chamfers: a whole top edge rounded, top-edge chamfers, a filleted boss, chamfered holes, a two-distance chamfer, a filleted pocket, a round beside a chamfer, a bent bracket, a rounded slot, a puck |

`manifest.json` has the full list.

## Using them

The plugin's repository includes this one as a submodule at `golden/originals`. Run the comparison with:

```
python -I golden/run.py              # every part
python -I golden/run.py --failing    # only the parts that didn't match last time
```

## Licence

Licensed under either of [Apache License, Version 2.0](LICENSE-APACHE) or [MIT licence](LICENSE-MIT), at your option.
