# World Assets — Mountain Open World

Verified on 2026-12-30. These are lightweight, standalone GLB files hosted directly in a public GitHub repository. The source repository's root `LICENSE` is CC0 1.0 Universal; its manifest also marks each listed model `CC0-1.0`.

## 1) Pine tree

- **Asset:** Creekside pine (`pine-tree.glb`)
- **Direct GitHub download:** https://raw.githubusercontent.com/GenAIStack/lowpoly3d-cc0-godot-pack/main/models/forest/pine-tree.glb
- **GitHub file page:** https://github.com/GenAIStack/lowpoly3d-cc0-godot-pack/blob/main/models/forest/pine-tree.glb
- **License:** CC0 1.0 Universal
- **File size:** 168,264 bytes (about 164.3 KiB)
- **Geometry:** 2,616 triangles
- **Dimensions:** 3.309 × 6.671 × 3.463 m (X × Y × Z)
- **Technical notes:** Y-up, origin at ground-centre, 10 materials, no embedded textures.

## 2) Rock — single stone

- **Asset:** River stone (`river-stone.glb`)
- **Direct GitHub download:** https://raw.githubusercontent.com/GenAIStack/lowpoly3d-cc0-godot-pack/main/models/forest/river-stone.glb
- **GitHub file page:** https://github.com/GenAIStack/lowpoly3d-cc0-godot-pack/blob/main/models/forest/river-stone.glb
- **License:** CC0 1.0 Universal
- **File size:** 103,056 bytes (about 100.6 KiB)
- **Geometry:** 500 triangles
- **Dimensions:** 2.044 × 0.953 × 1.429 m (X × Y × Z)
- **Technical notes:** Y-up, origin at ground-centre, 1 material, 1 embedded texture.

## 3) Rock — rubble / boulder cluster

- **Asset:** Rubble pile (`rubble-pile.glb`)
- **Direct GitHub download:** https://raw.githubusercontent.com/GenAIStack/lowpoly3d-cc0-godot-pack/main/models/ruins/rubble-pile.glb
- **GitHub file page:** https://github.com/GenAIStack/lowpoly3d-cc0-godot-pack/blob/main/models/ruins/rubble-pile.glb
- **License:** CC0 1.0 Universal
- **File size:** 172,040 bytes (about 168.0 KiB)
- **Geometry:** 620 triangles
- **Dimensions:** 1.153 × 0.476 × 1.234 m (X × Y × Z)
- **Technical notes:** Y-up, origin at ground-centre, 1 material, 1 embedded texture.

## License and source

- **Source repository:** https://github.com/GenAIStack/lowpoly3d-cc0-godot-pack
- **CC0 license file:** https://github.com/GenAIStack/lowpoly3d-cc0-godot-pack/blob/main/LICENSE
- **Machine-readable manifest (paths, sizes, triangle counts, dimensions, hashes and per-model license):** https://github.com/GenAIStack/lowpoly3d-cc0-godot-pack/blob/main/manifest.json

CC0 permits reuse, modification and redistribution, including commercial use, without attribution requirements. Keeping this source/license record in our project is still recommended.

## City Ride India / Three.js integration notes

- The source models are Y-up and use a ground-centred origin. Keep their vertical axis aligned with the game's Y-up world; do not rotate them onto their sides.
- The project convention says vehicle/model forward is +Z and ground level is y=0. Confirm the pine/rock's visual orientation in a GLB viewer before placing them; these are environment props, not directional vehicles.
- For the low-end Android target, start with the 2,616-triangle pine and 500/620-triangle rocks. Reuse shared materials and instance repeated trees/rocks where practical.
- The pine has 10 materials but no embedded textures; inspect material count and draw calls after import. The two rock models each include one embedded texture.
- These are asset-source checks only. They have not yet been integrated into City Ride India or tested on the target phone.

## Motorcycle model

A motorcycle model is intentionally not listed here. This document records the safe environment assets above only.

## Verification status

- Repository, CC0 license, model paths, file sizes, triangle counts, dimensions, axis/origin and per-model license values were checked against the source repository's README/manifest on 2026-12-30.
- Direct raw GitHub download URLs are derived from the exact manifest file paths.
- No GLB was imported into City Ride India; no visual fit, material, collision, performance or phone test has been performed.
