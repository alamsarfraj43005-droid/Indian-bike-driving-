# Helicopter Controls — City Ride India

**Scope:** Arcade-style helicopter controls for the existing Three.js r128 game. This is a design/code handoff; the live game and a real Android phone have not been tested.

## Mobile controls
- **Lift (▲):** hold to climb.
- **Descend (▼):** hold to lower altitude; clamp above ground.
- **Forward (↑):** tilt the nose forward and move ahead.
- **Back (↓):** tilt the nose back and slow/reverse.
- **Turn left / right (↶ / ↷):** yaw around the vertical axis.
- **Land:** descend gently; near the ground, settle and stop horizontal movement.
- **Take off:** hold Lift until safely clear of the ground.
- Show these controls only while piloting. Use large touch targets; release/cancel must clear each held input.

## Three.js r128 starter logic (under 40 lines)

Assumptions: `heli` is the helicopter THREE.Group, `dt` is frame delta in seconds, `groundY` is ground height, and `input` booleans are set by the UI. Call once per frame while piloted.

```js
const flight = { lift: 0, speed: 0 };
function updateHelicopter(dt, input) {
  const turn = (input.right ? 1 : 0) - (input.left ? 1 : 0);
  const vertical = (input.up ? 1 : 0) - (input.down ? 1 : 0);
  const forward = (input.forward ? 1 : 0) - (input.back ? 1 : 0);
  heli.rotation.y += turn * 1.35 * dt;
  flight.lift = THREE.MathUtils.clamp(flight.lift + vertical * 7 * dt, -5, 7);
  flight.speed = THREE.MathUtils.clamp(flight.speed + forward * 5 * dt, -4, 12);
  heli.position.y = Math.max(groundY + 1.2, heli.position.y + flight.lift * dt);
  heli.translateZ(-flight.speed * dt);
  heli.rotation.z = THREE.MathUtils.lerp(heli.rotation.z, -turn * 0.16, 4 * dt);
  heli.rotation.x = THREE.MathUtils.lerp(heli.rotation.x, -forward * 0.12, 3 * dt);
  if (heli.position.y <= groundY + 1.21 && input.land) {
    flight.lift = 0; flight.speed *= 0.85; heli.position.y = groundY + 1.2;
  }
}
```

## Integration notes
- Reset every held input on `pointerup`, `pointercancel`, window blur, and when exiting the helicopter.
- Apply terrain and collision checks before accepting the next position; this snippet is movement starter logic, not a physics/collision system.
- Tune lift, speed, tilt, and camera-follow values on a low-end Android device. Avoid per-frame object creation.
- Do not mark this implemented until buttons are wired, take-off/landing are playable, and a real Android phone test is recorded.