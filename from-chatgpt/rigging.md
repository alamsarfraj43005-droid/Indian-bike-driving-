# Android-only: GLB character → Mixamo rig → Idle, Walk, Sit → GLB

**Goal:** Rig an upright humanoid GLB using only an Android phone, download Idle, Walk and sitting animations, and combine them into one animated GLB for City Ride India.

**Important:** Mixamo does not accept GLB directly. Adobe documents FBX, OBJ and ZIP as upload formats. The workflow is therefore GLB → FBX → Mixamo → animation FBX files → one animated GLB. [Adobe: Upload and rig a custom character](https://helpx.adobe.com/creative-cloud/help/mixamo-rigging-animation.html)

## Verification status

- **Verified in Adobe documentation:** Mixamo accepts FBX, OBJ and ZIP; its rigging flow asks for wrist, elbow, knee and groin markers; after rigging, users can download the rigged character or apply animations. [Adobe guide](https://helpx.adobe.com/creative-cloud/help/mixamo-rigging-animation.html)
- **Verified in Adobe documentation:** Mixamo is free with an Adobe ID and its auto-rigger is for bipedal humanoids. Adobe recommends a neutral/default pose, centered character, clean mesh, no extra scene objects and no gaps between body parts. [Adobe FAQ](https://helpx.adobe.com/creative-cloud/faq/mixamo-faq.html)
- **Verified from converter documentation:** Almighty says its GLB→FBX converter preserves skeleton, skin weights, textures and animations; its Mixamo→GLB page describes merging one character FBX and multiple animation FBXs into one GLB, naming clips after filenames. [GLB→FBX](https://almighty.you/glb-to-fbx) · [Mixamo→GLB](https://almighty.you/mixamo-to-glb)
- **Verified from converter documentation:** Vertia says its FBX→GLB converter keeps supported skeletons and animation clips, runs locally, is free, needs no account, and supports current Android browsers. [Vertia FBX→GLB](https://vertia.tools/en/convert/fbx-to-glb)
- **Not tested on a physical Android phone:** I could not execute this complete workflow on your phone, test Mixamo's marker editor in mobile Chrome, or verify that Mixamo's full interface works reliably in Android Chrome. Adobe's help page does not promise Android/mobile-browser support. Treat the Mixamo step as unverified on phone.
- **Not tested with your character:** Whether your particular GLB will pass Mixamo depends on its mesh, pose, materials and proportions.
- **Animation-name uncertainty:** Search for **Sitting Idle** for a seated loop. Search for **Sit Down** if you need the transition from standing to sitting. I have not confirmed that these exact clips are currently available in your Mixamo account/library. A seated idle loop does not itself animate the character into the chair.

## Prepare the standing GLB

1. Keep an untouched backup of the original GLB in Downloads.
2. Open it in a 3D viewer. Check for a complete human with a distinguishable head, torso, two arms and two legs.
3. A neutral T-pose or A-pose, with arms slightly away from the torso, is preferable. If both arms are pressed against the sides, Mixamo may have difficulty identifying the limbs.
4. Make sure body parts meet cleanly. Remove props, extra scene objects and detached parts from the upload copy.
5. Keep the character centered near the origin. Do not overwrite the original file.

These are based on Adobe's [Mixamo FAQ](https://helpx.adobe.com/creative-cloud/faq/mixamo-faq.html).

## Step 1 — Convert GLB to FBX on Android

1. Open [Almighty GLB to FBX](https://almighty.you/glb-to-fbx) in Chrome.
2. Tap **Choose a file** and select the character GLB from Downloads.
3. Wait for the 3D preview/report. Check that the character appears upright.
4. Choose FBX as the output format. Keep textures enabled/embedded if that option is available.
5. Convert and download the FBX. Rename it **CityRide_Character.fbx**.

The converter says it runs in the browser and preserves skeleton/skin/animation data where present. Its page also says free downloads are limited to two models per day without an account; do not buy a plan for this workflow.

**Phone verification gap:** The converter is browser-based, but its page does not explicitly certify Android compatibility. Conversion on your specific phone remains untested. If the page fails or exports a broken file, stop here.

## Step 2 — Upload and auto-rig in Mixamo

1. Open [Mixamo](https://www.mixamo.com/) in Chrome and sign in with an Adobe ID.
2. If the page layout is too narrow, try Chrome's **Desktop site** setting. This is only a display workaround; it does not guarantee Mixamo supports the phone browser.
3. Choose **Upload Character** and select CityRide_Character.fbx.
4. Wait for the character preview and orientation screen. Correct the facing direction only if the preview shows it facing incorrectly.
5. Place the markers on the anatomical points indicated by Mixamo: chin, wrists, elbows, knees and groin/hip area. Follow the on-screen marker labels.
6. Confirm the markers and wait for auto-rigging.
7. Preview the rig. Check that shoulders, elbows, hips and knees bend in the right places and feet remain attached.
8. If the rig is visibly broken, stop and retry with a cleaner neutral-pose file. Do not download animations from a bad rig.

Adobe documents the wrist, elbow, knee and groin markers and says rigging starts after marker confirmation. [Adobe guide](https://helpx.adobe.com/creative-cloud/help/mixamo-rigging-animation.html)

**Phone verification gap:** Adobe's general rigging instructions are verified; Android Chrome's ability to complete 3D marker placement is not. If the marker editor will not let you place markers accurately, this workflow cannot be completed reliably on that phone/browser.

## Step 3 — Download the base rigged character

1. Open **Download** after rigging.
2. Choose **FBX Binary (.fbx)**.
3. Choose **With Skin** so the mesh and rig are included.
4. If a pose option is shown, choose the neutral/T-pose option.
5. Download and rename the file **CityRide_Character_Rig.fbx**.

Keep this file safe; it supplies the character mesh and skeleton for the final GLB.

The FBX Binary / With Skin / T-pose combination is described in Almighty's [Mixamo→GLB instructions](https://almighty.you/mixamo-to-glb). Adobe confirms that the rigged character can be downloaded, but does not prescribe those exact dropdown settings in the cited guide.

## Step 4 — Download Idle, Walk and Sit clips

Repeat these steps for each animation using the same rigged character in Mixamo:

1. Open **Find Animations**.
2. Search for **Idle**, preview a natural standing idle, then open Download.
3. Choose **FBX Binary (.fbx)** and **Without Skin**. Download and rename it **Idle.fbx**.
4. Search for **Walk**, preview a suitable walking cycle, and download with the same settings. Rename it **Walk.fbx**.
5. Search for **Sitting Idle** and preview it. If a suitable clip is available, download it with the same settings and rename it **Sit.fbx**.
6. If you need the character to move from standing into a seated pose, search **Sit Down** as a separate clip. Its current availability is unverified.
7. Keep the files together in one folder:
   - CityRide_Character_Rig.fbx
   - Idle.fbx
   - Walk.fbx
   - Sit.fbx

Use animation FBXs from the same Mixamo-rigged character/skeleton. Do not mix unrelated rigs unless you deliberately retarget and test them.

Almighty says to download the character once as FBX Binary / With Skin, then each animation as FBX Binary / Without Skin. It uses each animation filename as the clip name in the merged GLB. [Mixamo→GLB instructions](https://almighty.you/mixamo-to-glb)

## Step 5 — Merge the FBX files into one animated GLB

1. Open [Almighty Mixamo to GLB](https://almighty.you/mixamo-to-glb) in Chrome.
2. Select CityRide_Character_Rig.fbx, Idle.fbx, Walk.fbx and Sit.fbx together. If the Android file picker does not allow multi-select, put the files in one ZIP and select that ZIP.
3. Wait for the 3D preview and animation list.
4. Select each animation in the page's menu and preview it. Confirm the names appear as Idle, Walk and Sit.
5. If a clip is missing, do not assume it was included. Check that its FBX was selected and valid.
6. Download the merged GLB as **CityRide_Human_Idle_Walk_Sit.glb**.

The page documents selecting the character FBX plus all animation FBXs, previewing each clip and downloading one GLB with one named clip per animation file. It says processing happens in the browser and files are not uploaded. [Almighty Mixamo→GLB](https://almighty.you/mixamo-to-glb)

## Step 6 — Validate the final GLB

1. Reopen the final GLB in a viewer that can list and play animation clips.
2. Confirm the character is still skinned/rigged, not a rigid statue.
3. Play Idle, Walk and Sit separately. Check for stretching, detached limbs, flipping or feet sinking through the floor.
4. Confirm the clip names are exactly Idle, Walk and Sit. If the game expects other names, tell the game developer the actual names.
5. Check scale and orientation inside City Ride India. The project convention is metres, ground at y=0 and forward +Z. Conversion can affect scale/orientation, so verify in the game.
6. Keep the original GLB, base rig FBX and animation FBXs as backups.

**Fallback:** If the Almighty merge page does not work on the phone, [Vertia FBX to GLB](https://vertia.tools/en/convert/fbx-to-glb) is documented as Android-compatible and keeps supported FBX animation clips. However, its page does not document the same multi-file Mixamo clip-merging process, so it is not a verified replacement for Step 5.

## Final pass/fail checklist

- [ ] Original GLB backed up
- [ ] GLB converted to FBX
- [ ] Mixamo upload completed in Android browser
- [ ] Markers placed and rig preview checked
- [ ] Base character downloaded as FBX Binary / With Skin
- [ ] Idle FBX downloaded
- [ ] Walk FBX downloaded
- [ ] Sitting-idle FBX downloaded, or marked unavailable
- [ ] FBX files merged into one GLB
- [ ] Final GLB previewed and every included clip played
- [ ] Scale, ground contact and +Z orientation checked in City Ride India

**Honest completion status:** The official Mixamo requirements and converter instructions were opened and checked. The workflow has **not** been physically executed on an Android phone or on your character file. This is a source-checked procedure, not a guarantee that every mobile-browser step will work or a claim that a finished animated GLB already exists.
