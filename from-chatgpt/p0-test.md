# City Ride India — P0 phone-size test report

**Live build:** https://tpm3e2nkukms.ample.run  
**Repository:** https://github.com/alamsarfraj43005-droid/Indian-bike-driving-  
**Test date:** 2026-12-28  
**Requested phone viewport:** 390×844 portrait

## Test result summary

- **PASS:** 1 limited page-shell check.
- **FAIL:** 1 layout measurement (canvas width / document overflow).
- **जाँच नहीं हो सकी:** बाकी gameplay और वास्तविक touch checks.

> Important limitation: the available remote browser runner did not honor the requested 390×844 viewport. Its JavaScript environment reported 1920×100000. Therefore its button coordinates are not valid phone-screen coordinates. DOM inspection is useful evidence, but it is not a substitute for a real Android touch test.

## P0-1. Canvas sizing and horizontal overflow

| Check | Status | Evidence |
|---|---|---|
| Canvas fits the phone viewport | **फ़ेल** | Live DOM reports canvas width **100000 px**; CSS also reports width:100000px. |
| Canvas drawing buffer / CSS size are sensible | **फ़ेल** | Canvas attributes observed as 100000×1920 in the browser runner; earlier scrape returned 100000×360. Values are inconsistent, but both expose the 100000 px width. |
| No horizontal page overflow | **फ़ेल** | document.body.scrollWidth reported **100000 px**. |
| Canvas resizes on orientation change | **जाँच नहीं हो सकी** | No reliable 390×844 mobile viewport or orientation emulation was available. |
| HUD remains above the canvas | **जाँच नहीं हो सकी** | Layering could not be confirmed from a valid phone screenshot. |
| 100000 px value is only a scrape artifact | **जाँच नहीं हो सकी** | Repeated live DOM inspection returned the same width; however, the runner's viewport itself was malformed, so the real-device visual effect still needs confirmation. |

## P0-2. Player and on-foot movement

| Check | Status | Evidence |
|---|---|---|
| Full 3D player model is visible | **जाँच नहीं हो सकी** | No reliable rendered gameplay screenshot was available to inspect. |
| Joystick moves forward / backward / left / right | **जाँच नहीं हो सकी** | A real multi-direction touch/drag test could not be performed. |
| Walk / Run / stop / turn work | **जाँच नहीं हो सकी** | Button DOM exists, including a run icon, but DOM presence does not prove movement. |
| Player does not get stuck/fall at walls, doors, stairs or ground | **जाँच नहीं हो सकी** | Requires live gameplay input and observation. |
| Camera follows the player | **जाँच नहीं हो सकी** | Requires moving the player in the rendered game. |

## P0-3. Mobile HUD and Move buttons

| Check | Status | Evidence |
|---|---|---|
| Joystick, action buttons and health bar fit 390×844 | **जाँच नहीं हो सकी** | Requested viewport was not actually provided by the remote browser runner. |
| Move buttons are visible with clear icons/labels | **जाँच नहीं हो सकी** | DOM contains #l and #r arrow buttons plus #b, #g, #s, #w; however, their measured positions came from the invalid 1920×100000 runner viewport. |
| Move-button hit areas are correctly placed and large enough | **जाँच नहीं हो सकी** | Actual phone-sized hitboxes could not be measured. |
| Move buttons respond to touch and move the player | **जाँच नहीं हो सकी** | Synthetic DOM events are not proof of real touch response or player movement. |
| Buttons do not overlap or hide behind safe-area edges | **जाँच नहीं हो सकी** | Requires a valid mobile viewport / Android device. |
| Joystick and buttons do not block each other's input | **जाँच नहीं हो सकी** | Requires simultaneous real touch testing. |
| Page does not scroll/zoom accidentally | **जाँच नहीं हो सकी** | No genuine phone touch test. |
| HUD adapts to portrait/landscape | **जाँच नहीं हो सकी** | Orientation test unavailable. |

**Additional Move-buttons observation:** Settings contains a “Move buttons” option. The visible control DOM includes arrow buttons #l / #r, but their measured hitboxes were 0×0 in the current default mode. The option's UI responded with the instruction “Drag buttons. Open settings and tap Move buttons to finish.” This only confirms that a button-customization mode exists; it does **not** confirm that the movement buttons work.

## P0-4. Start-up and basic stability

| Check | Status | Evidence |
|---|---|---|
| Live page responds | **पास** | Live fetch returned HTTP 200 and page title “City Ride India”. This is only a page-load check. |
| Game actually starts and renders a playable scene | **जाँच नहीं हो सकी** | No reliable rendered screenshot or interactive gameplay session. |
| No blank/black/stuck screen after loading | **जाँच नहीं हो सकी** | Could not verify rendered frames. |
| Reload/restart restores working controls | **जाँच नहीं हो सकी** | No valid gameplay session to reload and retest. |
| Interaction prompt appears/disappears at the right time | **जाँच नहीं हो सकी** | Text “Door ahead. Stairs lead to the roof” exists in the DOM, but its in-game timing was not tested. |
| Five-minute play session has no freeze/crash/input lock | **जाँच नहीं हो सकी** | No sustained real gameplay session. |

## Recommended next actions

1. Fix the canvas sizing so its CSS width follows the actual viewport; verify document.documentElement.scrollWidth <= window.innerWidth on a real phone-sized browser.
2. Test on a real Android phone at portrait 390×844 (or the phone's actual CSS viewport): capture a screenshot and record canvas, joystick, Move-button and health-bar bounds.
3. Use real touch input to test each movement direction, Walk/Run, stop, and simultaneous joystick + action-button input.
4. Verify player visibility, camera follow, collisions and a five-minute stability run.
5. Re-run this report and change a status to **पास** only when there is direct evidence for that exact check.

**Honest conclusion:** The page shell loads, but the P0 movement controls and playable mobile experience are not yet verified. The 100000 px canvas width / document overflow is a concrete failure signal that should be investigated first; the actual appearance on a physical phone still needs confirmation.
