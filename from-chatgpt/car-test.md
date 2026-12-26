# City Ride India — Phone Vehicle Test Checklist

Purpose: manually test the phone-dial vehicle codes in the live mobile game.

Test codes: **50, 51, 200, 201, 300, 301, 302, 303, 304, 2000**

Live game: https://tpm3e2nkukms.ample.run

## Before testing
- [ ] Open the game in Chrome/Brave on the phone and wait for the scene to finish loading.
- [ ] Confirm the player can move and the in-game phone/dial pad opens.
- [ ] Keep the phone in the same orientation for the whole test (record portrait/landscape).
- [ ] Test one code at a time; wait for the vehicle delivery/spawn to finish before entering the next code.
- [ ] Record device, browser, date, and any lag or error.

## Per-code checklist

For each code below, enter it exactly, submit/call it, and complete the checks. Write the actual vehicle name/type observed; do not assume a code's vehicle from its number.

| Code | Vehicle seen (fill in) | Correct vehicle appears | Delivery/spawn completes | Can enter/exit | Drives + steering works | Mobile controls work | Pass/Fail |
|---|---|---|---|---|---|---|---|
| 50 | __________ | [ ] | [ ] | [ ] | [ ] | [ ] | ______ |
| 51 | __________ | [ ] | [ ] | [ ] | [ ] | [ ] | ______ |
| 200 | __________ | [ ] | [ ] | [ ] | [ ] | [ ] | ______ |
| 201 | __________ | [ ] | [ ] | [ ] | [ ] | [ ] | ______ |
| 300 | __________ | [ ] | [ ] | [ ] | [ ] | [ ] | ______ |
| 301 | __________ | [ ] | [ ] | [ ] | [ ] | [ ] | ______ |
| 302 | __________ | [ ] | [ ] | [ ] | [ ] | [ ] | ______ |
| 303 | __________ | [ ] | [ ] | [ ] | [ ] | [ ] | ______ |
| 304 | __________ | [ ] | [ ] | [ ] | [ ] | [ ] | ______ |
| 2000 | __________ | [ ] | [ ] | [ ] | [ ] | [ ] | ______ |

## Quick checks for every spawned vehicle
- [ ] Vehicle is visible and is the expected model (not a placeholder, missing mesh, or invisible).
- [ ] Vehicle arrives/spawns safely, settles on the ground, and does not fall through or float.
- [ ] Wheels are attached, rotate while moving, and do not wobble or detach.
- [ ] Player can enter and exit; camera switches correctly.
- [ ] Accelerate, brake/reverse, steering, and any on-screen buttons respond to touch.
- [ ] Vehicle moves on the road without getting stuck, jumping, or rotating unexpectedly.
- [ ] No severe frame drops, freezing, blank screen, console-visible error (if available), or repeated duplicate vehicles.
- [ ] After exiting, player movement still works and another code can be tested.

## Record failures
For each failure, note:
- Code and vehicle observed:
- Exact step that failed:
- What happened vs. what should happen:
- Screenshot or short screen recording:
- Does retrying the same code reproduce it?:
- Severity: Blocker / Major / Minor

## Final result
- Codes passed: ____ / 10
- Codes failed: ____
- Codes not tested: ____
- Worst issue:
- Phone/browser:
- Overall: PASS / PARTIAL / FAIL

**Important:** This is a manual test checklist, not a claim that these codes or vehicles have already been tested. Vehicle names and expected mappings must be filled from the actual game behavior/source.
