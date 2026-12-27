# Collect Cars — Wheel Node Names and Pivot Centres

जाँच: 2026-12-27  
Source: https://github.com/drcollect/collect-cars  
Files inspected: `models/full/*.glb` (uncompressed GLB)

## Coordinate convention

- glTF Y-up, vehicle forward +Z, units metres.
- Model root node (`Collect_*`) has identity transform; wheel coordinates below are in model-root space.
- Wheel rolling axis: **X axis** (axle direction). Rotate each wheel assembly about a pivot at the listed centre.
- The GLBs do **not** contain dedicated named pivot/empty nodes. The pivot centres below are derived from the combined transformed POSITION-accessor bounds of all mesh nodes in that wheel assembly. They are not guessed from node names.
- Node suffixes `FL`, `FR`, `RL`, `RR` are kept exactly as authored by the model. Do not infer the suffix from X sign: Rally and Endurance have FL at positive X and FR at negative X, unlike the other three.
- Pivot format: `(x, y, z)` metres.

## 1. Hypercar — `models/full/hypercar.glb`

| Wheel | Nodes to group and rotate together | Pivot centre (m) |
|---|---|---|
| FL | `Hypercar_Wheel_FL_Cap`, `Hypercar_Wheel_FL_Disc`, `Hypercar_Wheel_FL_Ring`, `Hypercar_Wheel_FL_Tyre` | `(-0.8120, 0.3860, 1.4664)` |
| FR | `Hypercar_Wheel_FR_Cap`, `Hypercar_Wheel_FR_Disc`, `Hypercar_Wheel_FR_Ring`, `Hypercar_Wheel_FR_Tyre` | `(0.8120, 0.3860, 1.4664)` |
| RL | `Hypercar_Wheel_RL_Cap`, `Hypercar_Wheel_RL_Disc`, `Hypercar_Wheel_RL_Ring`, `Hypercar_Wheel_RL_Tyre` | `(-0.8120, 0.4140, -1.7625)` |
| RR | `Hypercar_Wheel_RR_Cap`, `Hypercar_Wheel_RR_Disc`, `Hypercar_Wheel_RR_Ring`, `Hypercar_Wheel_RR_Tyre` | `(0.8120, 0.4140, -1.7625)` |

## 2. 80s Wedge — `models/full/wedge.glb`

| Wheel | Nodes to group and rotate together | Pivot centre (m) |
|---|---|---|
| FL | `Wedge_Wheel_FL_Cover`, `Wedge_Wheel_FL_Lip`, `Wedge_Wheel_FL_Tyre` | `(-0.8150, 0.3500, 1.2628)` |
| FR | `Wedge_Wheel_FR_Cover`, `Wedge_Wheel_FR_Lip`, `Wedge_Wheel_FR_Tyre` | `(0.8150, 0.3500, 1.2628)` |
| RL | `Wedge_Wheel_RL_Cover`, `Wedge_Wheel_RL_Lip`, `Wedge_Wheel_RL_Tyre` | `(-0.8000, 0.3650, -1.4828)` |
| RR | `Wedge_Wheel_RR_Cover`, `Wedge_Wheel_RR_Lip`, `Wedge_Wheel_RR_Tyre` | `(0.8000, 0.3650, -1.4828)` |

## 3. Rally-Raid — `models/full/rally.glb`

| Wheel | Nodes to group and rotate together | Pivot centre (m) |
|---|---|---|
| FL | `Rally_Wheel_FL_Brake`, `Rally_Wheel_FL_Cap`, `Rally_Wheel_FL_Hub`, `Rally_Wheel_FL_Nuts`, `Rally_Wheel_FL_Rim`, `Rally_Wheel_FL_Spokes`, `Rally_Wheel_FL_Tread`, `Rally_Wheel_FL_Tyre` | `(0.8710, 0.5198, 1.6422)` |
| FR | `Rally_Wheel_FR_Brake`, `Rally_Wheel_FR_Cap`, `Rally_Wheel_FR_Hub`, `Rally_Wheel_FR_Nuts`, `Rally_Wheel_FR_Rim`, `Rally_Wheel_FR_Spokes`, `Rally_Wheel_FR_Tread`, `Rally_Wheel_FR_Tyre` | `(-0.8710, 0.5198, 1.6422)` |
| RL | `Rally_Wheel_RL_Brake`, `Rally_Wheel_RL_Cap`, `Rally_Wheel_RL_Hub`, `Rally_Wheel_RL_Nuts`, `Rally_Wheel_RL_Rim`, `Rally_Wheel_RL_Spokes`, `Rally_Wheel_RL_Tread`, `Rally_Wheel_RL_Tyre` | `(0.8710, 0.5198, -1.6008)` |
| RR | `Rally_Wheel_RR_Brake`, `Rally_Wheel_RR_Cap`, `Rally_Wheel_RR_Hub`, `Rally_Wheel_RR_Nuts`, `Rally_Wheel_RR_Rim`, `Rally_Wheel_RR_Spokes`, `Rally_Wheel_RR_Tread`, `Rally_Wheel_RR_Tyre` | `(-0.8710, 0.5198, -1.6008)` |

## 4. Endurance — `models/full/endurance.glb`

| Wheel | Nodes to group and rotate together | Pivot centre (m) |
|---|---|---|
| FL | `Endurance_Wheel_FL_Cap`, `Endurance_Wheel_FL_Disc`, `Endurance_Wheel_FL_Nut`, `Endurance_Wheel_FL_Tyre` | `(0.8125, 0.3753, 1.5876)` |
| FR | `Endurance_Wheel_FR_Cap`, `Endurance_Wheel_FR_Disc`, `Endurance_Wheel_FR_Nut`, `Endurance_Wheel_FR_Tyre` | `(-0.8125, 0.3753, 1.5876)` |
| RL | `Endurance_Wheel_RL_Cap`, `Endurance_Wheel_RL_Disc`, `Endurance_Wheel_RL_Nut`, `Endurance_Wheel_RL_Tyre` | `(0.7925, 0.4038, -1.6562)` |
| RR | `Endurance_Wheel_RR_Cap`, `Endurance_Wheel_RR_Disc`, `Endurance_Wheel_RR_Nut`, `Endurance_Wheel_RR_Tyre` | `(-0.7925, 0.4038, -1.6562)` |

## 5. Streamliner — `models/full/streamliner.glb`

| Wheel | Nodes to group and rotate together | Pivot centre (m) |
|---|---|---|
| FL | `Streamliner_Wheel_FL_Axle`, `Streamliner_Wheel_FL_Back`, `Streamliner_Wheel_FL_Cover`, `Streamliner_Wheel_FL_Ring`, `Streamliner_Wheel_FL_Tyre` | `(-0.7100, 0.3484, 2.0332)` |
| FR | `Streamliner_Wheel_FR_Axle`, `Streamliner_Wheel_FR_Back`, `Streamliner_Wheel_FR_Cover`, `Streamliner_Wheel_FR_Ring`, `Streamliner_Wheel_FR_Tyre` | `(0.7100, 0.3484, 2.0332)` |
| RL | `Streamliner_Wheel_RL_In`, `Streamliner_Wheel_RL_Out`, `Streamliner_Wheel_RL_Tyre` | `(-0.2850, 0.3484, -0.9360)` |
| RR | `Streamliner_Wheel_RR_In`, `Streamliner_Wheel_RR_Out`, `Streamliner_Wheel_RR_Tyre` | `(0.2850, 0.3484, -0.9360)` |

## Integration notes for City Ride India

1. Treat each wheel's listed nodes as one rigid assembly. Do not rotate only the tyre if the rim, cap, spokes, cover or brake are separate visible meshes.
2. Create a pivot Object3D at the listed model-space centre, attach the wheel component nodes while preserving their world transforms, then rotate the pivot about X. Avoid resetting the child meshes' transforms.
3. Steering is separate from rolling: front wheel assemblies may additionally steer about the vertical Y axis at the steering joint. Do not use the rolling pivot for steering unless the vehicle rig explicitly requires it.
4. Test a small rotation in a temporary scene first. Confirm that the wheel spins in place and that no component drifts. The node names and pivot centres are structurally inspected; actual runtime animation has not been tested in the City Ride India project.
5. If the vehicle root is scaled/rotated after import, transform the pivot centre into the same parent coordinate space before creating the pivot.

## Source files

- [Collect Cars repository](https://github.com/drcollect/collect-cars)
- [Hypercar full GLB](https://github.com/drcollect/collect-cars/blob/main/models/full/hypercar.glb)
- [80s Wedge full GLB](https://github.com/drcollect/collect-cars/blob/main/models/full/wedge.glb)
- [Rally-Raid full GLB](https://github.com/drcollect/collect-cars/blob/main/models/full/rally.glb)
- [Endurance full GLB](https://github.com/drcollect/collect-cars/blob/main/models/full/endurance.glb)
- [Streamliner full GLB](https://github.com/drcollect/collect-cars/blob/main/models/full/streamliner.glb)

**Method:** Parsed the GLB JSON chunks and POSITION accessor min/max bounds; applied each mesh node's translation, rotation and scale; grouped nodes by the exact `Wheel_FL/FR/RL/RR` suffix; then used the centre of the combined transformed bounds as the wheel assembly pivot estimate. This is a geometry-derived pivot estimate, not an authored pivot node supplied by the source asset.
