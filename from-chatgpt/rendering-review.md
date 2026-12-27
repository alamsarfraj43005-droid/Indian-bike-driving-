# City Ride India — ChatGPT Rendering & Asset Review

Review date: 2026-12-27  
Scope: review of the Three.js r128 town/vehicle code pasted into the Jetpost team note, plus the current asset/performance documents in this repository. This is a source-snippet/document review only; the full game source and a publicly testable build were not available in the repository during this review.

## Verified project constraints

- Three.js r128, mobile browser, low-end Android target.
- Game convention in `TASKS.md`: forward +Z, ground y=0, metres.
- English UI; original assets; no real-world vehicle brands.
- Preserve existing bike controller, physics, phone dial, delivery flow and controls.

## Rendering findings from the reviewed `buildCity(scene)` snippet

### 1. Instancing is already used for repeated trees and utility poles — positive

The snippet uses `THREE.InstancedMesh` for park tree trunks/crowns and utility poles/arms. It also shares materials and base geometries. Keep this approach for repeated static props.

### 2. Building meshes are the clearest draw-call optimization opportunity

Each ordinary building is assembled from separate meshes for walls, roof, door and windows; shops add more meshes. With roughly 31 ordinary plots plus special structures, the town can create well over 150 individual mesh objects before vehicles and UI. This is a source-level estimate, not a measured renderer draw-call count.

Recommended safe optimization:
- Batch compatible static box parts by material into InstancedMesh groups (walls, roofs, doors, windows, shop signs).
- Preserve per-building collision rectangles and landmark positions.
- Keep batches split by town chunk/plot so frustum culling remains useful; do not combine the entire town into one giant mesh.
- Compare `renderer.info.render.calls`, triangles and frame time before/after on the same camera route.

### 3. Lighting must be supplied by the caller

The snippet creates MeshLambertMaterials but intentionally creates no lights. It comments that the caller should add one ambient and one directional light. If the caller does not, the town may render very dark or black.

Recommended baseline for Low:
- One HemisphereLight or AmbientLight for fill.
- One DirectionalLight without real-time shadows.
- Set a simple scene background and light fog only if it improves depth without hiding road edges/targets.
- Avoid adding many point/spot lights on low-end devices.

### 4. Real-time shadows should remain off in the low preset

The existing performance plan already recommends disabling `renderer.shadowMap` on Low. For the first playable mobile build, keep shadows off and use a small number of cheap blob/contact-shadow cues only where needed. Do not enable shadows on every tree/building/vehicle.

### 5. Avoid unnecessary per-frame work

For static town meshes, build transforms once and do not update them every frame. Update dynamic objects only when needed. Keep distant NPC/vehicle logic paused or throttled if those systems exist; that behaviour cannot be confirmed from the reviewed snippet.

## Asset review

- `from-chatgpt/asset-plan.md` documents candidate character, car, police vehicle and auto-rickshaw assets, with licence caveats and axis checks.
- `from-chatgpt/jeep.md` documents a CC0 open-top off-road 4x4 GLB candidate (2.1 MB as published by its source page). It is a generic off-roader, not a Thar replica; garland and tricolour flags are not included. The binary was not independently downloaded/inspected in this review.
- Do not integrate an asset until its actual GLB is checked for +Z forward, y=0 ground contact, metre scale, materials and required wheel pivots. A static GLB is not automatically a drivable vehicle.

## Priority implementation plan for Claude

1. Obtain the current source repository/branch and current public playable URL; the linked GitHub repository currently contains task/docs but no game source files.
2. Record a baseline on a fixed route: renderer calls, triangles, memory, average frame time and major frame-time spikes.
3. Add/verify the minimal Low lighting setup; keep real-time shadows disabled.
4. Instance repeated building components in small spatial chunks while preserving collisions and landmarks.
5. Re-run the same route and report measured before/after values. Also test touch controls and existing gameplay for regressions.

## Verification status

- [x] Reviewed the town code snippet in the Jetpost team note.
- [x] Reviewed repository performance and asset planning documents.
- [x] Added findings and a safe implementation sequence.
- [ ] Full game source inspection — blocked: source files are not present in the linked repository.
- [ ] Live browser/mobile test — not performed; the build URL was not independently accessible to this review.
- [ ] Vivo Y15 device test — not performed.

No performance improvement or gameplay pass is claimed until actual source changes and measurements are available.
