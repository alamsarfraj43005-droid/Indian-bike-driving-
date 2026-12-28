# Recast Navigation JS in City Ride India (Three.js r128, no build tool)

**Purpose:** practical integration guidance for a plain browser game using Three.js r128, plus honest low-end Android performance expectations.

**Research checked:** 2026-12-28. This is a technical plan, not proof that the library has been integrated or tested in this game.

## Short recommendation

Use **Recast Navigation JS for pedestrian navigation only** (the player on foot and a small number of walking NPCs), not for bike/car steering or vehicle physics.

For a mostly static town, the best low-end-phone design is:

1. Build the NavMesh from simplified walkable/collision geometry during development or in an offline asset step.
2. Save/load the baked navigation data at runtime.
3. Do path queries when a destination changes, not every animation frame.
4. Move characters with the game's existing character controller, following returned waypoints.
5. Start with one player path query and one NPC. Add crowd simulation only after measuring it on the target phone.

The library is a WebAssembly port of Recast/Detour. It supports browser ES modules, NavMesh generation, path queries, crowd simulation and temporary obstacles. The official docs explicitly recommend offline generation for static environments when runtime generation would be too slow or when avoiding runtime generation overhead matters.

## Can it run without Vite/Webpack/build tools?

**Yes, in a modern browser:** the official project documents a no-bundler setup using an HTML import map and `<script type="module">`. Its own vanilla Three.js example uses this approach.

A plain HTML page can map the package names to CDN ES-module files. Keep all Recast package versions identical. The example below pins the known official vanilla-example version **0.38.0** rather than mixing versions. The example in the upstream repository pairs Recast 0.38.0 with Three.js 0.169.0; it does **not** prove compatibility with this game's older Three.js r128.

### Import map example

Place this before the module script in the HTML page. Keep the game's existing Three.js r128 version; do not silently upgrade the renderer just to add navigation.

```html
<script type="importmap">
{
  "imports": {
    "three": "https://unpkg.com/three@0.128.0/build/three.module.js",
    "@recast-navigation/core": "https://unpkg.com/@recast-navigation/core@0.38.0/dist/index.mjs",
    "@recast-navigation/wasm": "https://unpkg.com/@recast-navigation/wasm@0.38.0/dist/recast-navigation.wasm-compat.js",
    "@recast-navigation/generators": "https://unpkg.com/@recast-navigation/generators@0.38.0/dist/index.mjs"
  }
}
</script>

<script type="module">
  import * as THREE from "three";
  import { init, NavMeshQuery } from "@recast-navigation/core";
  import { generateSoloNavMesh } from "@recast-navigation/generators";

  await init(); // asynchronous WASM initialization

  // Build or load the NavMesh after the static walkable geometry is ready.
  // Example input format: flat XYZ numbers + flat triangle indices.
  const positions = [/* x,y,z, x,y,z, ... */];
  const indices = [/* i0,i1,i2, ... */];

  const { success, navMesh } = generateSoloNavMesh(
    positions,
    indices,
    {
      cs: 0.20,
      ch: 0.10,
      walkableRadius: 2
    }
  );

  if (!success || !navMesh) {
    console.error("NavMesh generation failed");
  } else {
    const query = new NavMeshQuery(navMesh);
    const result = query.computePath(
      { x: 0, y: 0, z: 0 },
      { x: 12, y: 0, z: 8 }
    );
    console.log("Path points:", result.path);
    // Feed waypoints to the existing on-foot movement controller.
  }
</script>
```

**Important about the sample config:** `cs`, `ch`, and `walkableRadius` are starting example values, not final settings for the game's map. The upstream vanilla example uses a radius expressed in voxel cells (`Math.round(agentRadius / ch)`). Tune cell size, agent height/radius, slope and step settings against actual character dimensions and town geometry. The exact full config should be taken from the pinned package's generator docs before implementation.

Serve the game over HTTP(S), not by opening an HTML file as `file://`. The browser must support ES modules and import maps. CDN access is required on first load unless the package files are hosted with the game. Test CORS, MIME type and WASM initialization in the actual hosting environment.

## How to connect it to Three.js r128

### 1. Keep navigation geometry separate from render geometry

Do not generate a NavMesh from every visible GLB and every decorative mesh. Create simple invisible navigation/collision proxies for:

- pavements and open walkable ground;
- safe paths through yards and open areas;
- ramps or steps that the character can actually climb.

Exclude roofs, walls as walkable surfaces, trees, vehicles, props, interiors that are not accessible, and decorative details. Use simple low-poly collision shapes. The rendered town can remain detailed; the NavMesh input should be small and clean.

The official `@recast-navigation/three` helper package has `getPositionsAndIndices()` for extracting geometry from Three.js meshes. However, its official vanilla example uses Three.js 0.169.0. **Compatibility of that helper with Three.js r128 was not verified.** Safer first integration: extract transformed vertex positions and triangle indices from the simplified proxy BufferGeometry yourself, then pass the flat arrays to the generator. Apply each mesh's world matrix before collecting vertices, account for indexed and non-indexed geometry, and ensure triangle winding follows the documented right-handed/CCW convention.

### 2. Initialize once

Call `await init()` once during game startup, then keep the resulting NavMesh and `NavMeshQuery` available. Do not initialize WASM again for every NPC or every destination.

Show a loading state while WASM initializes. If initialization fails (offline CDN, blocked request, unsupported browser), keep the game playable with its existing simple movement fallback.

### 3. Ask for paths only when needed

For example, request a path when the player taps a destination or when an NPC chooses a new goal. Do not call `computePath()` on every render frame. Recalculate only if the destination changes, the route becomes blocked, or the agent strays too far from its route.

The returned path points are waypoints, not a finished character controller. The game's own movement code must:
- move at a capped walking speed;
- turn the character toward the next waypoint;
- advance to the next waypoint when close enough;
- keep gravity, ground contact and animation in sync;
- stop safely if no valid path is returned.

Do not replace the existing bike controller or vehicle physics with NavMesh path following.

### 4. Start with a single NavMesh

The docs describe `generateSoloNavMesh` for smaller environments and `generateTiledNavMesh` for larger ones. For a small first test, one NavMesh is simpler. If the town grows, split the world into tiles/streaming areas rather than attempting to bake the entire city at startup.

## Low-end Android: expected cost

There is no trustworthy device-specific benchmark in the sources reviewed for a Vivo V15 or this game's scene. Do not promise a particular FPS, memory amount, startup time, or download size.

| Workload | Expected cost | Recommendation |
|---|---|---|
| Downloading and initializing WASM | One-time network + startup cost; can be noticeable on slow mobile data | Cache/static-host files; show loading; initialize once |
| Runtime NavMesh generation from town geometry | Potentially the heaviest part; CPU and temporary memory can spike | **Avoid on every game launch**; bake offline |
| One path query on an already-built NavMesh | Usually much lighter than building the NavMesh, but depends on map/path complexity | Query on demand, not per frame |
| Following a short waypoint list | Small game-side CPU cost | Use the existing character controller |
| Many agents/crowd simulation | Cost grows with agent count and update frequency | Begin with 1 NPC; cap agent count and update at a fixed, lower rate |
| Debug NavMesh drawing | Extra draw calls/geometry | Development only; disable in release |

### Performance rules for this game

- Prefer offline/baked NavMesh data for the static Indian town.
- If runtime generation is unavoidable, generate only a small region and investigate a Web Worker. The library does not ship a ready-made worker; the upstream README says a custom worker can be created. Worker/WASM wiring has **not** been tested here.
- Never rebuild the NavMesh every frame or whenever a vehicle moves.
- Do not include moving vehicles in the static NavMesh. For temporary blockers, evaluate the library's TileCache/obstacle support later; it adds complexity and should not be the first milestone.
- Keep crowd simulation off until the single-agent test is smooth.
- Use coarse navigation cells appropriate to character scale; excessively fine cells increase build work and data.
- Keep a fallback movement mode if the CDN/WASM or NavMesh data is unavailable.
- Measure on the actual low-end Android target with Chrome DevTools/remote debugging if available: cold start, WASM init, NavMesh load, path-query time, frame-time while walking, memory and long-session stability.

## Version and compatibility cautions

- Three.js r128 is an older release. The upstream vanilla example currently shown in the repository maps Three.js 0.169.0, so it is not an r128 compatibility test.
- The core/generator APIs are not Three.js renderer APIs; they operate on numeric geometry and Detour data. This reduces direct coupling to Three.js, but does not guarantee that every integration helper works with r128.
- Use the same pinned version for `core`, `wasm`, and `generators`; do not copy a 0.38.0 import map and mix it with 0.44.x files.
- Import maps are not supported by every old browser. Verify the actual Android browser/WebView target. If unsupported, host a pre-bundled build or use a different compatible integration strategy; that would no longer be the simplest no-build-tool setup.
- Do not load two different Three.js module instances. If the game currently uses only the global non-module `THREE` script, importing `three` as an ES module creates a separate module instance. The safest route is to make the app's Three.js usage consistently module-based, or write a small adapter that only passes plain numeric arrays into Recast and does not pass Three.js objects across the two instances.

## Suggested staged test for Claude

1. Inspect the actual game entry HTML and confirm whether Three.js r128 is loaded as a global script or an ES module. Do not assume.
2. Add a separate test page with a flat ground plane and two simple obstacles. Keep the production game untouched.
3. Load the pinned Recast packages with an import map; verify WASM init and one path query.
4. Confirm path points avoid obstacles and that the character reaches the destination without teleporting.
5. Test the same page on the target Android phone. Record cold-start time, query time, frame-time and memory if measurable.
6. Only after this passes, build a small NavMesh from one town block's simplified proxy geometry.
7. Keep a fallback if navigation fails. Do not change bike/car controls, physics, camera or existing touch HUD as part of this experiment.

## What was and was not verified

**Verified from upstream documentation/source:**
- Recast Navigation JS is a WebAssembly port of Recast/Detour.
- Browser use and a no-bundler import-map pattern are documented.
- The upstream vanilla Three.js example uses an import map, calls asynchronous `init()`, extracts geometry, generates a solo NavMesh and calls `NavMeshQuery.computePath()`.
- The docs distinguish runtime generation from offline NavMesh generation and recommend offline data for static/larger environments when avoiding runtime build cost matters.
- The upstream vanilla example uses Three.js 0.169.0 with Recast packages 0.38.0.

**Not verified:**
- Recast Navigation JS 0.38.0 or 0.44.x running with this game's Three.js r128.
- The `@recast-navigation/three` helper working with r128.
- Import-map/WASM behavior on the exact hosting URL or the user's Android browser.
- Runtime CPU, memory, startup time, WASM download size, FPS or battery use on the target phone.
- NavMesh generation from this game's real town geometry.
- Any integration into the production game. This file is guidance only; no game source code was changed.

## Sources

- Official docs and no-bundler/import-map instructions: https://recast-navigation-js-docs.isaacmason.com/
- Official vanilla Three.js example: https://github.com/isaac-mason/recast-navigation-js/blob/main/examples/three-vanilla-example/index.html
- Official package README and usage modes: https://github.com/isaac-mason/recast-navigation-js/blob/main/packages/recast-navigation/README.md
- Three.js r128 module build reference: https://unpkg.com/three@0.128.0/build/three.module.js
