# City Ride India — GLB Asset Intake & Compatibility Test

Updated: 2026-12-28

## Purpose

This is the asset-side handoff for Claude. It defines how to accept a downloaded GLB into City Ride India without breaking the existing Three.js r128 game. It is a validation guide, not a claim that any listed model has already been integrated.

## Current candidate queue

| Role | Candidate | Licence | First test |
|---|---|---|---|
| Player rig | Vinish Mannequin Man | CC BY 4.0; credit required | Load rig, list clips, inspect skeleton |
| Player turn clip | KinemIQ Turn Around Left | CC0 1.0 | Retarget to chosen player rig and preview |
| Hero car | Tevy Family Sedan | CC0 1.0 | Download LOD2 first; inspect wheels and bounds |
| Police car | Tevy Police Patrol Car | CC0 1.0 | Download LOD2 first; inspect wheels and bounds |
| Auto-rickshaw | Mint Indian Auto Rickshaw | CC0 1.0 | Inspect mesh; wheel pivots are not confirmed |

See `from-chatgpt/asset-plan.md` for source pages, published dimensions, licence notes and direct download links.

## Intake gate — before an asset enters the game

For every downloaded file, record:

- Exact source URL and licence; keep the licence text or a dated copy in project records.
- Filename, byte size and SHA-256 hash.
- Whether the file opens in a GLB viewer and whether textures are embedded.
- Scene hierarchy, mesh count, material count, triangle count, node names and animation clip names.
- Bounding-box dimensions in metres; confirm the intended ground contact and forward direction.
- Whether moving parts are separate nodes with sensible pivots (especially wheels and steering).
- Whether the file contains external dependencies or unexpected content.

Reject or quarantine files that fail to open, contain missing textures, have implausible scale, or exceed the project's mobile memory/performance budget. Never execute scripts embedded in or downloaded alongside an asset.

## Three.js r128 loader smoke test

Use the project's existing Three.js r128 setup and its matching GLTFLoader build. Do not silently upgrade Three.js just to load one asset.

1. Load one GLB in an isolated test scene before adding it to gameplay.
2. Log `gltf.scene`, `gltf.animations`, mesh/material counts and all node names.
3. Compute a Box3 after updating world matrices; compare dimensions with the source page.
4. Display a ground grid and axis helper; verify the model sits on y=0 and points along the project's +Z convention. Rotate/offset the asset in a wrapper Group if needed; do not rewrite the project's global coordinate convention.
5. Check textures, transparency, normals, shadows and material appearance under the game's lighting.
6. For animated characters, create an AnimationMixer, list clip names/durations and preview each required clip. Check that the skeleton binds to the chosen rig.
7. For cars, verify all four wheel nodes can rotate around their own local axle; verify front steering pivots can turn without moving the body. Do not infer pivot names or axes from a webpage—inspect the actual GLB.
8. Remove the test asset and dispose of its geometries, materials and textures when the test scene is closed.

## Vehicle prefab contract

Claude should adapt the actual asset hierarchy to a stable gameplay prefab rather than make vehicle code depend on arbitrary artist node names:

- `root`: world transform and physics body.
- `visualRoot`: model orientation/scale correction only.
- `wheelFL`, `wheelFR`, `wheelRL`, `wheelRR`: optional wheel visual pivots.
- `steerFL`, `steerFR`: optional front steering pivots.
- `seat`: character attachment transform.
- `exitPoint`: safe character exit transform.
- `cameraTarget`: chase/POV camera reference.
- `headlights`, `brakeLights`, `sirenLights`: optional effect anchors.

If an asset lacks a required pivot, create a wrapper/pivot in code or Blender only after inspecting its actual geometry. Keep the collision shape independent of decorative body meshes. The GLB mesh itself must not become the only source of vehicle physics.

## Character prefab contract

- Keep the visual rig separate from the on-foot controller/collider.
- Required clip coverage must be checked by actual playback: Idle, Walk, Run, Jump, Turn and vehicle-entry/boarding.
- A generic Sit clip does not count as vehicle-entry. A generic Get Up clip does not automatically count as a safe vehicle exit.
- Use the chosen rig's actual bone names and retarget clips before wiring gameplay.
- On entering a vehicle, disable on-foot movement only after interaction succeeds; attach to the vehicle seat and switch to a seated pose. On exit, move to a safe exit point before restoring the on-foot controller.

## Mobile performance acceptance

Test the same asset at the intended on-screen size on a representative low-end Android device when available. Record device, browser, viewport, render scale, shadows, draw calls, triangles, memory symptoms and observed FPS.

- Start with the smallest suitable LOD; increase detail only if visual quality requires it.
- Prefer shared materials, compressed/small textures, instancing for repeated props and LOD/distance culling.
- Avoid loading all vehicles and all city props at startup; load/spawn on demand and dispose/despawn cleanly.
- Check for freezes, tab reloads, excessive memory growth and touch/UI regressions.
- A desktop browser viewport test is not a physical Vivo-device test. Report them separately.

## Required status labels

Every candidate must have exactly one current status:

- **Source checked** — source page and licence reviewed; file not downloaded.
- **Downloaded** — file saved; not yet opened/tested.
- **Viewer checked** — opens in a GLB viewer; hierarchy/clip inspection may still be incomplete.
- **Three.js r128 checked** — loads in an isolated project test scene.
- **Gameplay integrated** — connected to actual gameplay and interaction tested.
- **Android device tested** — tested on a physical Android device; include device/browser and observations.

Do not promote a candidate to a later status without evidence. At this update, all candidates in the asset plan remain at **Source checked** unless a later test is recorded.

## Immediate next asset-side actions

1. Obtain the Tevy Sedan LOD2 and Police Car LOD2 files when a download-capable environment is available; inspect actual GLB hierarchy, axes, pivots and textures.
2. Obtain the chosen player rig and KinemIQ turn clip; verify retargeting and actual clip playback.
3. Resolve the missing vehicle-entry animation with an original short transition on the chosen rig.
4. Feed Claude the validated node/clip names and a compact integration note; do not guess names from marketing pages.
5. Once editable game source is present in the repository, run the isolated r128 smoke test against that exact source before proposing code changes.

## Current blockers / honest limits

- The repository currently exposes planning documents, not the separately hosted game's editable HTML/JS/CSS source. Therefore this task does not change gameplay code.
- No candidate GLB has been downloaded, imported or tested on the user's Vivo phone in this work session.
- The asset websites' published claims are not substitutes for inspection of the downloaded files.
- No paid asset, API, hosting or credit-based service is required by this checklist.
