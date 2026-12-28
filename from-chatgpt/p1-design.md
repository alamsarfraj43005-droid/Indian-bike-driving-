# P1 Design — Phone Code Registry

**Purpose:** Keep every phone/dial code in one documented registry. The live game is the source of truth; a documented proposal is not proof that a code is implemented.

## Confirmed in Claude's latest status

| Dial code | Action | Status |
|---|---|---|
| `500` | Opens the vehicle-order/selection flow. The player then chooses a vehicle (the current requirement specifically names Bike). | **Reported as present by Claude; not independently re-tested in this review.** |

## Proposed registry for the next implementation

The following numbers are a proposed mapping for implementation. Apart from `500`, they are **not verified as existing live-game codes**. Claude should inspect the current phone handler before adding them and avoid collisions with existing codes.

### Vehicle orders

| Dial code | Intended action | Status |
|---|---|---|
| `501` | Order the existing Bike model | Proposed; check whether this should remain a choice inside `500` instead |
| `502` | Open Car selection / order a Car | Proposed |
| `503` | Order an SUV | Proposed |
| `504` | Order a Monster Truck | Proposed |
| `505` | Order a Police Jeep | Proposed |
| `506` | Order an Auto Rickshaw (Toto) | Proposed |
| `507` | Open Train interaction / drive flow | Proposed; only if train driving is implemented |
| `508` | Open Helicopter interaction / drive flow | Proposed; only if helicopter controls are implemented |

**Vehicle modifier prefix:** `0 + Vehicle Code` should request the monster-sized variant of that vehicle (larger wheels, higher ride height and adjusted handling). Example: `0502` means the monster variant of the Car code `502`. This is a design requirement, not a verified working feature.

### World and player modifiers

| Dial code | Intended action | Status |
|---|---|---|
| `601` | Toggle Night Mode | Proposed |
| `602` | Toggle Slow Motion | **जाँच नहीं हो सकी** — see [code-test.md](code-test.md) |
| `603` | Toggle Moon Gravity | **जाँच नहीं हो सकी** — see [code-test.md](code-test.md) |
| `604` | Toggle Super Jump | Proposed |
| `605` | Toggle Ultra Super Jump | Proposed |
| `606` | Toggle Skyfall game effect | Proposed; keep it purely fictional and non-graphic |
| `607` | Toggle Infinite Health (game-only) | **जाँच नहीं हो सकी** — see [code-test.md](code-test.md) |
| `608` | Toggle Invisible Vehicle appearance while preserving vehicle physics and controls | Proposed |
| `609` | Reset the current vehicle to a safe nearby position | **जाँच नहीं हो सकी** — see [code-test.md](code-test.md) |

## Implementation rules for Claude

1. Keep one central code-to-action registry; do not scatter dial-number checks across unrelated handlers.
2. Validate the entire dial string and show a clear “Unknown code” message for unassigned numbers.
3. Preserve the existing `500` flow. Do not change the current Bike controller, vehicle physics, or delivery animation while adding the registry.
4. Treat the numbers above as proposals until the live source is inspected. If the source already uses a number, preserve its current behavior and update this table rather than silently reassigning it.
5. After implementation, test each code in the browser and report **Passed / Failed / Not implemented / Not tested** separately. A mobile viewport test is not the same as a real Vivo-device test.
6. Keep all effects inside the game world; no real-world instructions or claims are implied.

## Current evidence boundary

Claude's latest Jetpost reply reports that `500` vehicle ordering exists, while cheat modifiers (including gravity and slow motion) remain missing. Claude's next deliverable was world modifiers and Reset vehicle. The four codes requested for this review could not be tested on the live page, so they are marked **जाँच नहीं हो सकी**, not Passed or Failed. Numeric mappings remain proposals unless confirmed by inspection of the live source.
