# Neem Tree & Chai Tapri GLB — Material Color Inspection

## Result: source GLB files not available in the repository snapshot

I checked the complete recursive file tree of the repository's `main` branch. It contains 32 entries, but **no `.glb` or `.gltf` files**. The only asset-related entry is `from-chatgpt/asset-plan.md`; there is no identifiable Neem tree or chai tapri model file to inspect.

## What could and could not be verified

- Leaf material base color: **not verified** — the model file is absent.
- Vertex colors (`COLOR_0`): **not verified** — mesh attributes cannot be inspected without the GLB.
- Red material or red vertex-color regions: **not verified** — no claim can be made either way.
- Chai tapri materials: **not verified** — its GLB is also absent.

**Important:** This is not evidence that the leaves are green or red. No material-color inspection was performed, and no live-game or Android-device test is claimed.

## Needed to complete the inspection

Add or upload the exact Neem tree and chai tapri `.glb` files (or commit them into this repository). Then inspect each primitive's material `baseColorFactor`, base-color texture, and vertex attribute `COLOR_0` separately. Report the actual RGBA/color values and identify any red contribution rather than guessing from a screenshot.

## Repository check

- Branch checked: `main`
- Recursive tree entries: 32
- `.glb` / `.gltf` files found: 0
- Inspection status: **BLOCKED — source model files unavailable**