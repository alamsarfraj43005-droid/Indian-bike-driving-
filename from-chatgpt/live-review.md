# Live Game Review — City Ride India

**Review date:** 2026-12-27  
**Live URL:** https://tpm3e2nkukms.ample.run/  
**Repository:** https://github.com/alamsarfraj43005-droid/Indian-bike-driving-  
**Scope:** Live page fetched successfully (HTTP 200). Reviewed the delivered HTML and embedded JavaScript, including the mobile-oriented layout and Three.js setup. This is a source/DOM review of the deployed page, not a hands-on gameplay or device test.

## Verified findings

### High priority

1. **No Low/High graphics preset is implemented in the inspected page.**
   - The settings menu exposes joystick/arrow/steering, button size, vehicle colour, day/night, shadows, vehicle numbers and vehicle rotation.
   - There is no Low/High graphics selector or quality-preset handler in the inspected UI/code.
   - The renderer is created with antialiasing enabled and pixel ratio up to 2; the global shadow map is enabled. Several loaded GLTF meshes are marked castShadow = true.
   - This may be expensive on low-end phones. Add an actual Low preset (pixel ratio cap 1, antialias off where appropriate, real-time shadows disabled, lower NPC/update load) and a High preset; verify with measurements rather than assuming it is faster.

2. **Loaded GLTF meshes disable frustum culling.**
   - The load2() helper sets o.frustumCulled = false for every mesh in each loaded model.
   - This prevents Three.js from automatically skipping off-screen parts of those models. The existing distance culling only covers selected top-level groups (cars and people), not every loaded model mesh.
   - Keep frustum culling enabled by default; disable it only for a specific asset if a measured visual issue requires it.

3. **Repeated world objects still create many individual draw objects.**
   - The central town loop creates separate meshes for plot ground, building, roof and signs; roadside props are also added as individual meshes.
   - Instancing is already used for some outer scenery and the train sleepers, which is good, but the central building/prop groups are not batched in the inspected code.
   - Consider instancing compatible static parts by geometry/material in spatial chunks. Preserve collision behavior and compare renderer.info.render.calls, triangles and frame time before/after.

### Medium priority

4. **Settings menu contains duplicate entries.**
   - The initial HTML already contains buttons named Button size, Vehicle colour, Day / Night and Shadows on/off.
   - The script later appends new buttons with those same labels using extraBtn(...).
   - This creates duplicate visible options; the original HTML buttons have no action wired in the inspected source, while the appended buttons receive handlers. Remove the inert originals or wire one set only.

5. **Default Bike is a primitive blockout, not the detailed motorcycle asset requested.**
   - The default lean bike is built from basic box geometry and torus wheels in the page script.
   - The 500 order path selects this default Bike; the separate custom GLB path is used for the numbered car options, while the Toto/Jeep groups are also initialized with simple primitive geometry before their GLB assets are loaded.
   - Integrate the intended motorcycle GLB into the default Bike path and verify wheel pivots, rider fit and existing controls. Do not replace the controller/physics.

6. **Some model files are fetched repeatedly.**
   - load2() performs a fresh fetch('models/' + name + '.glb') each time it is called and does not use a shared promise/cache.
   - The hero asset is requested twice for separate walking/seated instances, and pedestrian assets are requested again for train passengers.
   - Add a small asset cache (one fetch/parse per file, then clone the loaded scene as appropriate) to reduce repeated downloads and parsing. Keep independent skeletons/animation mixers for clones.

7. **Language metadata and world signage are mixed-language.**
   - The document declares html lang="hi".
   - The town sign labels are hard-coded in Hindi, while the controls and most HUD/menu text are English.
   - If the intended product requirement is English UI, set the document language to en and confirm all interactive labels/help/phone screens are English. Decide separately whether decorative shop signs should remain Hindi.

## Positive observations

- The live page returned HTTP 200 and includes a Three.js r128 renderer, GLTFLoader and SkeletonUtils.
- The page includes portrait-to-landscape CSS handling, viewport-fit metadata and on-screen touch controls.
- The code includes a requestAnimationFrame game loop, a player on-foot mode, phone UI, vehicle order flow, basic collision checks, NPCs, traffic, a train and distance-based hiding for selected distant groups.
- Some repeated outer scenery and train sleepers already use THREE.InstancedMesh.
- A service-worker registration is present, but offline operation was not verified.

## Not verified / limitations

- I could not perform real pointer/touch interaction with the deployed game in this review. Phone dialing, entering/exiting vehicles, delivery landing, steering, braking, missions and settings are therefore **not runtime-tested**.
- I could not verify the actual rendered scene visually from the available browser capture. HTTP 200 and parsed HTML do not prove that WebGL rendered correctly.
- No FPS, draw-call, GPU-memory or load-time measurements were available. Performance comments above are source-based risks, not measured benchmark results.
- No physical Vivo Y15 test was performed.
- The GitHub repository still does not contain the deployed game source, so no source patch or regression test was made.
- The service-worker file and its cache list were not inspected; “Offline ready” behavior is unverified.
- The models/*.glb requests and their successful runtime loading were not individually verified.

## Recommended next steps

1. Add and test real Low/High graphics presets; make Low the default on constrained devices.
2. Restore frustum culling for GLTF meshes and add asset-fetch caching.
3. Remove duplicate settings buttons.
4. Replace the primitive default Bike with the intended motorcycle GLB without changing its physics/controller.
5. Batch compatible central-town static geometry, then capture before/after draw-call and FPS measurements.
6. Share the actual game source in the GitHub repository (or a source ZIP) so changes and regression tests can be reviewed.
7. Test the full room → exit → phone dial 500 → vehicle order → delivery → enter/drive flow on desktop and a real Android phone.

**Status:** Live page reachable and source/DOM review completed. Gameplay, visual quality, mobile-device performance and offline mode remain unverified.
