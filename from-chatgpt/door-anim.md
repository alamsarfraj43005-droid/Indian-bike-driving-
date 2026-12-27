# Vehicle Door + Enter Animation (Three.js r128)

## Goal
On **Enter**, open the driver door, move the character to the seat, play a sitting pose, then close the door. Keep the existing vehicle controller and physics unchanged.

## 1. Find or create a door pivot
- Load the vehicle with `GLTFLoader`; inspect `gltf.scene` recursively for door nodes (for example `Door_LF`, `door_driver`).
- Put the door mesh under an `Object3D` pivot placed at the real hinge. Keep the mesh's world transform when re-parenting.
- Rotate the pivot around local Y (usually about 0.9–1.2 radians); check the model's axis and hinge side rather than assuming the sign.

## 2. GLB has no separate door
A merged body mesh cannot have only its door region rotated by changing a node transform.
- **Best:** split the door faces into a separate mesh in Blender, set the origin at the hinge, export again as GLB.
- **Runtime fallback:** add a simple door-panel mesh as a child of a hinge pivot; match the car's paint material, dimensions and door outline. This is an approximation, not the original door geometry.
- Do not rotate the whole car body or pretend a merged mesh has an independently animated door.

## 3. Character entry sequence
1. Save the character's current transform; disable walking input and vehicle input.
2. Open door pivot with a short eased tween (about 350 ms).
3. Move the character along a path to a seat-side entry point, then to the seat target; rotate toward the cabin.
4. Play the GLB's sit/enter clip if available; otherwise blend to a sitting pose. Hide the character only after it reaches the seat if the model cannot fit inside.
5. Attach the seated character to a seat `Object3D` (or keep it in world space if vehicle suspension is not inherited).
6. Close the door, enable vehicle control, and switch camera to the driving view.

## 4. Minimal pivot animation
```js
function rotateDoor(doorPivot, open, duration = 350) {
  const from = doorPivot.rotation.y;
  const to = open ? 1.05 : 0; // verify sign/angle per model
  const start = performance.now();
  function tick(now) {
    const t = Math.min(1, (now - start) / duration);
    const eased = t * t * (3 - 2 * t);
    doorPivot.rotation.y = from + (to - from) * eased;
    if (t < 1) requestAnimationFrame(tick);
  }
  requestAnimationFrame(tick);
}
```

## 5. Safety checks
- Guard against repeated Enter presses while the sequence is running.
- If the vehicle/door/seat node is missing, use a clear fallback (instant enter or no door animation); never crash.
- Test both driver sides, different vehicle scales, mobile touch input, and door clipping.
- Reset character, door angle, input locks and camera correctly on Exit.
