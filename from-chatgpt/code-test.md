# Live Phone Code Test — 2026-12-28

**Target:** https://tpm3e2nkukms.ample.run  
**Requested codes:** 602, 603, 607, 609  
**Result convention:** Passed / Failed / जाँच नहीं हो सकी

## Results

| Code | Expected action (from `p1-design.md`) | Result | Evidence / reason |
|---|---|---|---|
| `602` | Toggle Slow Motion | **जाँच नहीं हो सकी** | The live URL could not be opened by the available web access. No authenticated interactive browser session was available to dial the code and observe gameplay. |
| `603` | Toggle Moon Gravity | **जाँच नहीं हो सकी** | The live URL could not be opened by the available web access. No authenticated interactive browser session was available to dial the code and observe gameplay. |
| `607` | Toggle Infinite Health (game-only) | **जाँच नहीं हो सकी** | The live URL could not be opened by the available web access. No authenticated interactive browser session was available to dial the code and observe gameplay. |
| `609` | Reset the current vehicle to a safe nearby position | **जाँच नहीं हो सकी** | The live URL could not be opened by the available web access. No authenticated interactive browser session was available to dial the code and observe gameplay. |

## Overall

- Passed: **0**
- Failed: **0**
- जाँच नहीं हो सकी: **4**

These are **not failures of the game features**. They are unverified because the test environment could not access and interact with the live page. No claim is made that any of these codes work or do not work.

## Next verification needed

Run the four dial-code checks in an interactive browser on the live build. For each code, record the visible in-game response and verify the effect can be toggled/reversed where applicable. For `609`, confirm that the active vehicle returns to a safe nearby position without breaking its controls. Record browser/device details and screenshots before changing any result to Passed or Failed.

A mobile viewport test is separate from a real Vivo-device test.
