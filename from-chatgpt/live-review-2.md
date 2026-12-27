# Live Review 2 — City Ride India

**Reviewed:** 2026-12-27  
**Live URL:** https://tpm3e2nkukms.ample.run  
**Repository:** https://github.com/alamsarfraj43005-droid/Indian-bike-driving-  
**Method:** Fresh live-page fetch (HTTP 200), inspection of the returned HTML and embedded JavaScript. A mobile viewport was requested for the fetch.

## Executive summary

- The live page now contains a **Graphics: High/Low** control. Its code changes the renderer pixel ratio and the directional light's shadow casting, and saves the selection in local storage.
- This is a limited two-setting preset, not a complete quality profile: antialiasing remains enabled, the shadow map remains enabled, and the code does not reduce geometry, scene density, view distance, or asset quality.
- The settings menu contains repeated controls: one set is already in the menu HTML and another set is appended by JavaScript. The repeated controls are therefore present in the rendered menu, even though the second set is generated at runtime.
- The default motorcycle is still assembled from primitive geometry in the inspected code. I found no motorcycle GLB loader for that bike. The embedded GLB array's first model is the walking character, not the motorcycle.

## 1. Graphics: High / Low

**Verified in source:**
- The menu HTML contains a Graphics: High button.
- JavaScript appends another Graphics button with extraBtn('Graphics', ...).
- The initial state is read from localStorage.getItem('gfx'); the setting is written back as low or high.
- Low calls R.setPixelRatio(1).
- High calls R.setPixelRatio(Math.min(devicePixelRatio, 2)).
- Both paths dispatch a resize event.
- Low sets sun.castShadow = false; High sets it to true.
- The renderer has antialias: true and R.shadowMap.enabled = true. The graphics toggle does not switch either of those off.

**Assessment:** The toggle is present and has real code behind it. It should reduce pixel workload on high-density screens and disable directional-light shadow casting in Low mode. It is not a full low-end-device preset and no measured FPS improvement is claimed.

**Suggested improvement:** In Low mode, also consider disabling antialiasing at renderer creation (requires renderer recreation or a startup choice), reducing shadow-map work, and lowering expensive scene detail only where it is safe. Measure frame time/FPS before and after on a representative low-end Android device.

## 2. Other settings

The inspected code contains these controls and handlers:

| Setting | Source-level behavior |
|---|---|
| Joystick / Arrow Buttons / Steering | Calls mode() to switch the control layout; saves the selected mode. |
| Button size | Cycles scale values for the touch-control elements. |
| Vehicle colour | Calls phone code 900, which searches vehicle meshes/material names for paint and changes matching material colours. |
| Day / Night | Calls code('101') / code('102') and changes the time-of-day value. |
| Shadows on/off | Toggles sun.castShadow. |
| Vehicle numbers | Opens the phone-number help list. |
| Turn vehicle around | Rotates the custom vehicle group by 180 degrees. |
| Graphics | Changes pixel ratio and directional-light shadow casting as described above. |

These are code-path findings, not confirmation that every control works correctly in a live play session. In particular, the default primitive motorcycle's generated meshes are not given paint-oriented names in the inspected construction code, so the vehicle-colour handler may not recolour that default bike.

## 3. Recheck of previous report point 4 — duplicate settings buttons

**Correction/clarification: duplicates are present in the current menu.**

The menu's HTML already contains buttons for:
- Button size
- Vehicle colour
- Day / Night
- Shadows on/off
- Vehicle numbers
- Turn vehicle around
- Graphics: High

Later, JavaScript creates additional buttons with extraBtn() for the same seven settings. The Graphics handler then selects all menu buttons whose text starts with Graphics, so both Graphics-labelled controls are updated together.

There is also a wiring issue: the early generic menu button handler assigns the original HTML placeholders the control-mode handler mode(o.dataset.m). Those settings placeholders have no data-m, so they do not invoke their intended setting. The later JavaScript-created controls receive the actual setting handlers. This means the menu can show duplicated labels, with the generated copy being the one wired to the setting action.

**Recommendation:** Keep one source of truth. Remove the seven placeholder settings buttons from the static HTML, or wire those existing HTML buttons directly and stop appending duplicates. Keep the three control-mode buttons (Joystick, Arrow Buttons, Steering) separate.

## 4. Recheck of previous report point 5 — default motorcycle GLB

**The current inspected source does not support the claim that the default motorcycle is loaded from a GLB.**

The default bike is created as a THREE.Group; its visible motorcycle-like parts are constructed using THREE.TorusGeometry wheels and box() calls for the body and other parts. The code then builds rides from the primitive bike, Toto, and Jeep groups.

The embedded GLB array does exist, but its first entry identifies a Walking_Man_Root model, and load(0, ...) attaches that model to the on-foot character group (me). Other GLB-loading paths in the inspected source are for other characters/vehicles; I found no motorcycle-specific GLB load call replacing the default bike.

**Recommendation:** If a detailed motorcycle GLB has now been prepared, it still needs to be connected to the default bike/ride selection explicitly. Preserve the existing bike transform, movement, collision, wheel rotation, and rider attachment behavior when integrating it.

## 5. Verification limits

- The live page fetch returned **HTTP 200**.
- HTML and embedded JavaScript were inspected from a fresh fetch.
- I did not perform a real tap/click-through of the menu or verify the Low/High transition in an interactive browser session.
- I did not measure FPS, frame time, memory, or GPU load.
- I did not test on a physical Vivo/Android device.
- Therefore, this report distinguishes source-level behavior from runtime/device verification; it does not claim the controls or performance gains have passed gameplay testing.

## Next actions

1. Remove or correctly wire the duplicate static settings placeholders.
2. Confirm the intended motorcycle GLB asset and integrate it into the default bike path without changing physics or controls.
3. Test High → Low → High in an interactive browser and verify the saved preference after reload.
4. Measure the same scene in both modes on a low-end Android phone.
