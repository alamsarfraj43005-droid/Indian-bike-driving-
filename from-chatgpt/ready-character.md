# Ready rigged human GLB: Idle + Walk + Sit

## Best match found: Low Poly Characters — 55 Rigged & Animated 3D People

**Source page:** https://kkyqr.itch.io/low-poly-characters-rigged-animated  
**Download page:** https://kkyqr.itch.io/low-poly-characters-rigged-animated/purchase  
**Creator/source repository:** https://github.com/kayquer/low-poly-characters-rigged-animated  
**License:** CC0 1.0 Universal (public domain dedication). Commercial use, modification and redistribution are allowed; attribution is not required. Credit is welcome.

### Why this matches the request

The opened asset page documents 55 ready-rigged human GLB characters. Each character is a separate binary glTF 2.0 file with mesh, skinning, skeleton, texture and all 10 animation clips embedded in that same GLB.

The three required clips are included:
- `parado` = Idle (3.20 seconds, standing/breathing loop)
- `andar` = Walk (1.00 second, in-place loop)
- `sentar` = Sit (3.20 seconds, seated loop)

Other included clips: run, push, celebrate, wave, jump, cheer and point.

### Technical details

- 55 human characters: named cast, rally driver avatars and crowd variants.
- One continuous skinned mesh per character.
- 19-bone humanoid skeleton; all characters share the same skeleton and animation clips.
- 1,058–1,806 triangles per character.
- Each GLB is 231–378 KB; mesh, texture and animations are embedded.
- Y-up, metres, faces +Z, origin on the ground between the feet.
- A-pose at rest.
- Animation clips are 15 fps; walk/run/push are in-place.
- The creator says every file was reopened, every clip played to check for joint tearing, and all files passed the glTF validator.

**Visual-style caveat:** These are deliberately retro 32-bit / low-poly characters, not realistic high-detail humans. This is the strongest exact match found for all three animations already included in one downloadable GLB. Preview the characters before choosing one for the player.

### Download on an Android phone

1. Open the [itch.io asset page](https://kkyqr.itch.io/low-poly-characters-rigged-animated) in Chrome.
2. Tap **Download Now**.
3. On the price page, choose **No thanks, just take me to the downloads**. The listed price is $0.00; donations are optional.
4. Download `low-poly-characters-rigged-animated-models-cast.zip` (5.6 MB) for the 31 named characters, or `low-poly-characters-rigged-animated-models-crowd.zip` (3.7 MB) for the 24 crowd characters.
5. Open the ZIP in the Android Files app and extract it. The character GLBs are in the `models/` folder.
6. Pick one character GLB and preview it in a GLB viewer. Confirm that the animation list contains `parado`, `andar` and `sentar`.
7. Keep the original ZIP and extracted files as backups.

The itch.io download page shows the free-download option and the two model ZIPs. The ZIP extraction and final file playback have not been physically tested on the user's Android phone; Android browser/device compatibility is therefore not claimed as device-tested.

### License and attribution

The asset page states CC0 1.0 and explicitly allows commercial projects without permission or credit. The pack also includes its LICENSE file. Optional credit: **Kayque Rotondo (kkyqr), Low Poly Characters: 55 Rigged & Animated 3D People, CC0 1.0.**

License reference: https://creativecommons.org/publicdomain/zero/1.0/

## Specific single GLB inspected for City Ride India

**Selected male candidate:** `rally_driver_man_01.glb`  
**Direct GitHub file page:** https://github.com/kayquer/low-poly-characters-rigged-animated/blob/main/models/rally_driver_man_01.glb  
**Direct raw download:** https://raw.githubusercontent.com/kayquer/low-poly-characters-rigged-animated/main/models/rally_driver_man_01.glb  
**Creator:** Kayque Rotondo (kkyqr) · **License:** CC0 1.0.

I fetched this exact GLB through the GitHub connector and inspected its binary glTF header and embedded JSON. Verified from the file itself:
- Valid GLB magic `glTF`, GLB version 2, glTF asset version 2.0.
- File size: 380,940 bytes (about 372 KiB).
- One skin, one mesh, 21 nodes.
- All 10 embedded animation clips are present: `acenar`, `andar`, `apontar`, `comemorar`, `correr`, `empurrar`, `parado`, `pular`, `sentar`, `torcer`.
- Required mapping: `parado` = Idle, `andar` = Walk, `sentar` = Sit.

**Appearance caveat:** This male file is a rally-driver avatar in the pack's retro low-poly style, not an everyday Indian civilian or realistic human. It is a practical ready-rigged test candidate, not a final art-direction match.

**Download on Android:** Open the direct raw download link in Chrome. If it displays binary text or does not start a download, open the GitHub file page and use **Download raw file**. The direct download was not physically tested on an Android phone.

## Alternative: Vinish.dev rigged mannequin GLB

**Page:** https://vinish.dev/free-3d-models/character-animations  
**Direct Mannequin Man GLB:** https://models.vinish.dev/animations/mannequin-man.glb  
**License:** CC BY 4.0; commercial use is allowed, but credit is required.

The opened page documents one Mannequin Man GLB with 65 bones and all 36 clips embedded, including:
- Idle (3.2 s, loop)
- Walk (1.06 s, loop)
- Sitting Idle (4 s, loop)

It is 3.2 MB, 1.79 m tall, in metres, T-pose, facing +Z, and has Mixamo-named bones. No login is required according to the page. The download link was opened, but the web inspection tool could not fetch the binary file itself. The page describes it as a smooth segmented mannequin, not a realistic clothed human.

Required attribution: **"Mannequin Man" by vinish.dev (https://vinish.dev/free-3d-models/), CC BY 4.0.** License: https://creativecommons.org/licenses/by/4.0/

## Recommendation for City Ride India

Try the kkyqr pack first if you want a small ready-to-use GLB with Idle, Walk and Sit all included, a +Z forward direction, ground-level origin and no attribution requirement. Its visual style is intentionally retro low-poly, so it may not satisfy the game's realistic-human art direction without replacing or improving the character mesh.

If a smoother mannequin is acceptable for a temporary test, the Vinish Mannequin Man is another direct GLB option with 36 clips and a Mixamo-compatible 65-bone skeleton. It requires CC BY 4.0 credit.

## What was and was not verified

- **Opened and checked:** kkyqr's asset page, its download/pricing page, the listed animation names, GLB contents, technical details and CC0 license statement.
- **Opened and checked:** Vinish.dev's character-animation page and CC BY 4.0 license deed.
- **Not tested:** Downloading and extracting either ZIP on a physical Android phone.
- **Not tested:** Importing either character into City Ride India's Three.js r128 build or checking animation playback in the live game.
- **Important:** kkyqr's clip names are Portuguese (`parado`, `andar`, `sentar`), not literal English names. The game code must request those exact clip names or map them to Idle, Walk and Sit.
