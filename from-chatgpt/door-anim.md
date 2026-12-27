# Vehicle Door + Enter Animation (Three.js r128)

## Door pivot
- Load with `GLTFLoader`; search `gltf.scene` recursively for door nodes (e.g. `Door_LF`, `door_driver`).
- Place the door mesh under an `Object3D` pivot at its hinge, preserving its world transform. Rotate local Y about 0.9–1.2 rad; verify axis, side and sign per model.
- **No separate door in GLB:** a merged body mesh cannot rotate only its door faces via node transform. Best fix: split door faces in Blender, set origin at hinge, export GLB again.
- Runtime fallback: add a separate door-panel mesh under a hinge pivot and match paint/material, size and outline. This is an approximation; never rotate the whole car body as a fake door.

## Enter sequence
1. On **Enter**, lock walking/vehicle input and guard against repeated presses.
2. Open door pivot with an eased tween (~350 ms).
3. Move character along a path to the doorway, then seat target; rotate toward cabin.
4. Play available sit/enter GLB clip; otherwise blend to a sitting pose. Hide character only after reaching seat if it cannot fit inside.
5. Attach seated character to a seat `Object3D` so it follows vehicle motion (or keep world-space if suspension looks wrong).
6. Close door, switch camera to driving view, then enable vehicle controls. Keep existing vehicle physics/controller unchanged.

## Minimal door tween
```js
function rotateDoor(pivot, open, duration = 350) {
  const from = pivot.rotation.y, to = open ? 1.05 : 0;
  const start = performance.now();
  function tick(now) {
    const t = Math.min(1, (now - start) / duration);
    const eased = t * t * (3 - 2 * t);
    pivot.rotation.y = from + (to - from) * eased;
    if (t < 1) requestAnimationFrame(tick);
  }
  requestAnimationFrame(tick);
}
```

## Checks
- If door/seat node is missing, safely use instant enter or skip door animation; never crash.
- Test both driver sides, vehicle scales, door clipping and mobile touch.
- On **Exit**, reset door angle, character transform, camera and input locks.
