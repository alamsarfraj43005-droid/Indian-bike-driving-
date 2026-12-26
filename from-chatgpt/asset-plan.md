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
