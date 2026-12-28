# City Ride India — ChatGPT Asset Plan

Research checked: 2026-12-26

Project constraints from TASKS.md: Three.js r128, mobile browser, forward +Z, ground y=0, metres, English UI, original content, no real brands. Do not change the game's established coordinate convention without checking the source.

## 1. Rigged human character and required animations

### Recommended base: Poly Molly — Road Driver
Source: https://polymolly.dev/characters/road-driver

- Licence: Poly Molly Free License. The opened page says commercial use is included and no credit is required. Read the linked licence before release.
- Rig/format: 25-bone humanoid skeleton with Mixamo bone names; GLB download is offered for Three.js/Blender; default model is 3,608 triangles.
- Listed clips: Idle, Walk, Run, Sit, Carry, Chop, Eat, Drink, Sit Eat, Sit Drink, Sit Desk, Drive Low, Sit Low and Wave. The page also describes extra Quaternius CC0 animation clips; selecting the full library requires a free account.
- Requirement coverage: Idle, Walk and Run are explicitly listed. A dedicated Turn-in-place and vehicle-entry/boarding animation are NOT listed on the opened page. Do not mark those two requirements complete based on Drive Low or Sit.
- Android download steps: open the source page in Chrome/Brave; wait for the character editor to load; use its download/export controls and select GLB. If controls are hidden on mobile, try the browser's Desktop site view. Save to Downloads. The exact mobile download interaction was not device-tested; verify that a .glb file is actually saved.

### Alternative base: Vinish.dev — Mannequin Man
Source: https://vinish.dev/free-3d-models/character-animations

- Licence: CC BY 4.0; attribution is required. The opened page supplies a credit line: “Mannequin Man” by vinish.dev (https://vinish.dev/free-3d-models/), CC BY 4.0.
- Format/rig: GLB, 65-bone humanoid skeleton with Mixamo bone names, 1.79 m tall, 41,068 triangles, about 3.2 MB.
- Clips explicitly shown include Idle, Walk and Run; the page lists 36 clips in total. It also lists gestures such as Talking On Phone.
- Requirement coverage: Turn-in-place and vehicle-entry/boarding were not identified in the opened animation list; treat them as missing until obtained/created.
- Android download steps: open the page, tap “Download both characters ZIP”; in Files > Downloads extract the ZIP and use the Mannequin Man GLB. The page says no login is required. Download/extraction was not tested on a physical Android device.

### Add/retarget animations: Adobe Mixamo
Site: https://www.mixamo.com/
Official FAQ: https://helpx.adobe.com/creative-cloud/faq/mixamo-faq.html
Rigging guide: https://helpx.adobe.com/creative-cloud/help/mixamo-rigging-animation.html

- Adobe says Mixamo is free with an Adobe ID, does not require a Creative Cloud subscription, and characters/animations may be used royalty-free in personal, commercial and non-profit projects including video games.
- Use a humanoid character, upload/auto-rig if needed, then search the animation library and download selected clips for retargeting.
- The official FAQ confirms general use/licensing, but this research did not verify a specific Mixamo clip named Turn-in-place or Enter Vehicle/Vehicle Entry. Search the library before relying on those exact actions. If no suitable clip exists, create those two clips in a rigging/animation tool.
- Do not redistribute raw Mixamo character/animation files as a standalone asset pack.

## 2. Free licensed vehicle GLBs

### Car — Vinish.dev Sedan 01
Source: https://vinish.dev/free-3d-models/low-poly-cars

- Licence: CC BY 4.0; attribution required. Suggested credit: “Sedan 01” by vinish.dev (https://vinish.dev/free-3d-models/), CC BY 4.0.
- Opened page lists 2,565 triangles, 99 KB, 4.8 m long, four separate wheel nodes, +Y up, front +Z, origin at ground, and GLB download.
- Android: open the page, scroll to Sedan 01, tap “Download GLB”, then check Files > Downloads.

### Police vehicle — Vinish.dev Police Car 01
Source: https://vinish.dev/free-3d-models/low-poly-cars

- Licence: CC BY 4.0; attribution required. Suggested credit: “Police Car 01” by vinish.dev (https://vinish.dev/free-3d-models/), CC BY 4.0.
- Opened page lists 2,705 triangles, 107 KB, 4.9 m long, four separate wheel nodes, +Y up, front +Z, origin at ground, and GLB download.
- Android: open the page, scroll to Police Car 01, tap “Download GLB”, then check Files > Downloads.

### Auto-rickshaw — Mint Indian Auto Rickshaw
Source: https://mint.gg/free-3d-models/indian-auto-rickshaw

- Licence: CC0 1.0; page says commercial use, modification and redistribution are allowed without attribution.
- Opened page lists a static 19,616-triangle GLB, 1.6 MB, three embedded textures, plus low-poly alternatives listed at 490 or 1,198 triangles. Prefer the lower-poly version for low-end Android after visual review.
- Android: open the page and tap “Download GLB” or choose the low-poly version if its download option is available; check Files > Downloads.
- Limitation: the page confirms Y-up and dimensions, but the opened text does not explicitly confirm the model's forward axis or separate wheel pivots. Verify orientation, wheel separation and scale before integration. The delivered main GLB is static and has no animation/skeleton.

## 3. Convert FBX to GLB on Android (no PC)

Converter: https://vertia.tools/en/convert/fbx-to-glb/

- The opened page says conversion is free, no account is required, files are processed locally in the browser, Android browsers are supported, and FBX skeleton/animation data and embedded textures are retained.
- Steps:
  1. Save the FBX and any separate texture images to Downloads.
  2. Open Vertia in Chrome/Brave.
  3. Tap Browse/Choose files and select the FBX; select associated texture files too, or the containing folder if the browser offers that.
  4. Confirm GLB is selected and tap Convert.
  5. Download the resulting .glb and open it in a GLB viewer before game integration.
  6. In Three.js r128, verify animation clips, skeleton binding, scale, +Z forward, y=0 ground contact and materials.
- Caveat: the converter's claims were read from its page; this exact project's FBX has not been converted/tested. Large files may be slow on a low-memory phone.

## 4. Integration checklist for Claude

- Preserve Three.js r128 and the existing gameplay/vehicle controller.
- Check each imported asset's forward axis (+Z), ground baseline (y=0), metre scale and wheel pivots; do not assume all sources use the same axis.
- Confirm material names and animation clip names in the GLB before writing integration code.
- Keep CC BY 4.0 credits in the game's credits/about screen; retain CC0 assets' licence record.
- Prefer low-poly vehicle variants on low-end Android and measure frame rate.
- Do not mark the human-animation task complete until Idle, Walk, Run, Turn and vehicle-entry clips have all been confirmed and played in-game.

## Verification status

- Source pages above were opened on 2026-12-26 and the listed visible claims/licences were checked.
- No asset files were downloaded or imported into the game during this task.
- Android download steps are page-based instructions, not physical-device test results.
- Turn-in-place and vehicle-entry animations remain unverified gaps.
- Auto-rickshaw +Z orientation and separate wheel pivots remain unverified.
- Three.js r128 integration, animation playback and mobile performance remain untested.


---

## 5. Freshly verified additions — 2026-12-28

These are extra options discovered after the original shortlist. They do not replace the earlier models automatically; inspect the visual style and test the actual GLB before integration.

### Better CC0 sedan option — Tevy Family Sedan

- Source page: https://tevy.dev/models/family-sedan
- Pinned GLB download: https://tevy.dev/models/family-sedan/v1/lod0.glb
- License: CC0 1.0; commercial use and modification allowed, no attribution required.
- Published facts: 149,996 triangles, 2.4 MB, three LODs. The page lists separate nodes for all four wheels, front steering, steering wheel, four doors, bonnet and boot.
- LOD choices: LOD0 2.4 MB / 149,996 tris; LOD1 983 KB / 60,300 tris; LOD2 120 KB / 5,632 tris.
- Use: promising hero-car candidate because the page describes a full cabin and opening panels. For low-end Android, begin by testing LOD2, then compare visual quality before choosing LOD1/LOD0.
- Not verified: actual +Z forward direction, y=0 ground contact, wheel pivot orientation and Three.js r128 playback. Inspect the downloaded GLB hierarchy before using the node names in code.

### Better CC0 police patrol car — Tevy Police Patrol Car

- Source page: https://tevy.dev/models/police-car
- Pinned GLB download: https://tevy.dev/models/police-car/v1/lod0.glb
- License: CC0 1.0; no attribution required.
- Published facts: 56,738 triangles, 1.5 MB, three LODs. The page lists wheel_FL / wheel_FR / wheel_RL / wheel_RR, steer_FL / steer_FR, steering_wheel, four doors, bonnet and boot.
- LOD choices: LOD0 1.5 MB / 56,738 tris; LOD1 327 KB / 15,444 tris; LOD2 135 KB / 5,517 tris.
- Use: better option for a player-driven police vehicle than the tiny static Car Kit police mesh, because the page lists separate moving parts and a detailed cabin. Test LOD2 first for Android.
- Not verified: +Z direction, y=0 ground baseline, pivot axes, siren/light animation or Three.js r128 integration. The light bar is geometry; do not assume it flashes without implementing that effect.

### Human turn animation — KinemIQ / Quaternius CC0

- Turn-around-left: https://kinemiq.app/animations/move-turn-around-left/
- Turn 90 degrees right: https://kinemiq.app/animations/turn90-r/
- Both pages list GLB / glTF export, 30 fps, in-place motion and CC0 1.0. The first is 1.7 seconds / 51 frames; the second is 2.0 seconds / 61 frames.
- KinemIQ says its clips share one humanoid skeleton and can be exported onto an uploaded rigged character's skeleton. This gives a practical browser-based route to test a turn clip on the chosen player rig.
- Android workflow to try: open the animation page in Chrome, tap Open in KinemIQ Studio, upload the rigged character GLB, preview the turn, then export the character/clip as GLB. Check that the export actually downloads and opens in a GLB viewer.
- Android browser operation and export have not been physically tested on the user's Vivo phone. Do not treat the clip as integrated until its skeleton, animation name and playback are checked in Three.js r128.

### Optional CC0 animation pack

- GitHub source: https://github.com/Kinemiq/free-game-animations
- Releases/download page: https://github.com/Kinemiq/free-game-animations/releases
- License: CC0 1.0 according to the repository README and release page.
- The repository documents 35 humanoid animations on one 66-bone skeleton at 30 fps, with both FBX and GLB ZIP downloads. Listed motion categories include idle, walk, run, jump, sit/stand, climb and get-up.
- This is a useful extra source for common locomotion and interaction clips. Its skeleton is not proven identical to the 65-bone Vinish rig; use KinemIQ's retarget/export workflow or inspect the bone mapping before mixing clips.
- The opened release page displayed the release and asset filenames, but its asset list failed to load in the web view. Use the Releases page to obtain the ZIP; if the downloadable asset is unavailable, mark it blocked rather than guessing a direct asset URL.

### Remaining animation gap — entering a vehicle

No opened source page in this check confirmed a dedicated, named vehicle-entry / boarding clip. A generic sit-down clip is not proof of a vehicle-entry animation.

Recommended implementation path:
1. Keep the character outside the vehicle while the approach/interaction starts.
2. Use a dedicated boarding animation when one is obtained, or have Claude create a short original transition on the selected rig.
3. Align the final pose to the vehicle's seat transform, then parent/attach the character and switch to the correct seated loop.
4. On exit, reverse through a suitable get-up/exit transition and restore the on-foot controller only after reaching the safe exit point.

Do not mark vehicle-entry animation complete until the transition has been previewed on the actual player rig and tested in the game.

### Revised asset decision

- Player rig candidate: keep Vinish Mannequin Man as a rig/animation test candidate (65 bones, 3.2 MB, CC BY 4.0 attribution required); it is still not the final realistic-human art choice.
- Turn animation: try the KinemIQ CC0 turn-around-left clip on that rig via retarget/export.
- Hero car: test Tevy Family Sedan, starting with LOD2.
- Police vehicle: test Tevy Police Patrol Car, starting with LOD2.
- Auto-rickshaw: keep Mint Indian Auto Rickshaw as the most recognizably Indian and realistic option in the current shortlist, but it is a single static mesh with no confirmed wheel pivots. It needs wheel/steering pivots or a separate wheel rig before it can be treated as a drivable vehicle.
- Nothing in this update has been downloaded, imported or device-tested. These are source-page and license checks, not integration results.
