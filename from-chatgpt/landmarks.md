# City Ride India — Simple Landmark Designs

All dimensions are in metres. Build each landmark using only box and cylinder primitives. Part counts include the base, walls, roof, signs, pillars and visible props. Keep each landmark under 15 parts; do not add separate meshes for text or decoration. Use simple materials/colors on the listed parts.

## 1. City Bus Stand — 9 parts

| Part | Primitive | Dimensions (m) | Placement |
|---|---|---:|---|
| Ground pad | Box | 18 × 12 × 0.2 | Centre, y=0 |
| Main hall | Box | 10 × 5 × 3.2 | Centre, on pad |
| Roof | Box | 12 × 7 × 0.35 | Above hall, y=3.4 |
| Front canopy | Box | 8 × 2 × 0.25 | Front side, y=2.8 |
| Left pillar | Cylinder | radius 0.16, height 2.8 | Under canopy |
| Right pillar | Cylinder | radius 0.16, height 2.8 | Under canopy |
| Sign board | Box | 4 × 0.8 × 0.18 | Above front entrance |
| Bench | Box | 2 × 0.45 × 0.5 | Waiting area |
| Bus bay marker | Box | 6 × 0.12 × 0.08 | Curbside ground |

**Look:** Cream hall, blue roof edge, yellow sign, grey pad. Keep the front open for vehicle access.

## 2. Central Market — 10 parts

| Part | Primitive | Dimensions (m) | Placement |
|---|---|---:|---|
| Ground pad | Box | 16 × 12 × 0.2 | Centre, y=0 |
| Main shop block | Box | 12 × 5 × 3 | Centre |
| Roof slab | Box | 13 × 6 × 0.3 | Above shop block |
| Left awning | Box | 4 × 1.2 × 0.18 | Front-left, y=2.5 |
| Right awning | Box | 4 × 1.2 × 0.18 | Front-right, y=2.5 |
| Left support | Cylinder | radius 0.12, height 2.4 | Under left awning |
| Right support | Cylinder | radius 0.12, height 2.4 | Under right awning |
| Market sign | Box | 5 × 0.8 × 0.18 | Front fascia |
| Display counter | Box | 2.5 × 0.8 × 1 | Front-left |
| Display counter | Box | 2.5 × 0.8 × 1 | Front-right |

**Look:** Warm shop walls, muted red/brown awnings, bright sign. Leave a wide central approach.

## 3. Temple Square — 9 parts

| Part | Primitive | Dimensions (m) | Placement |
|---|---|---:|---|
| Square platform | Box | 12 × 12 × 0.35 | Centre, y=0 |
| Main sanctum | Box | 5 × 4 × 4 | Centre |
| Roof base | Box | 6 × 5 × 0.5 | On sanctum |
| Upper tower block | Box | 2.5 × 2.5 × 2 | Above roof base |
| Tower cap | Cylinder | radius 0.65, height 0.8 | Top centre |
| Front porch roof | Box | 4 × 2 × 0.25 | Entrance side |
| Porch pillar 1 | Cylinder | radius 0.14, height 2.4 | Front-left |
| Porch pillar 2 | Cylinder | radius 0.14, height 2.4 | Front-right |
| Entrance step | Box | 3 × 1 × 0.25 | In front of porch |

**Look:** Sandstone/orange walls with a simple red roof. Keep the design respectful and uncluttered; no figurines required.

## 4. Health Centre — 10 parts

| Part | Primitive | Dimensions (m) | Placement |
|---|---|---:|---|
| Ground pad | Box | 14 × 10 × 0.2 | Centre, y=0 |
| Main building | Box | 10 × 6 × 3.4 | Centre |
| Roof slab | Box | 10.5 × 6.5 × 0.25 | Top |
| Entrance canopy | Box | 3.5 × 1.5 × 0.2 | Front, y=2.8 |
| Left canopy post | Cylinder | radius 0.12, height 2.5 | Under canopy |
| Right canopy post | Cylinder | radius 0.12, height 2.5 | Under canopy |
| Sign board | Box | 4 × 0.8 × 0.18 | Above entrance |
| Ramp | Box | 3 × 1.5 × 0.18 | Front approach |
| Window 1 | Box | 1.5 × 1.1 × 0.08 | Front wall |
| Window 2 | Box | 1.5 × 1.1 × 0.08 | Side wall |

**Look:** White walls, pale blue roof, green/blue sign. Use a simple cross symbol as a material/texture on the sign, not as extra geometry.

## 5. Guest House — 11 parts

| Part | Primitive | Dimensions (m) | Placement |
|---|---|---:|---|
| Ground pad | Box | 14 × 11 × 0.2 | Centre, y=0 |
| Main building | Box | 9 × 6 × 3.2 | Centre |
| Roof slab | Box | 10 × 7 × 0.35 | Top |
| Front balcony slab | Box | 5 × 1.4 × 0.2 | Front, y=1.8 |
| Balcony rail | Box | 5 × 0.12 × 0.8 | Balcony front edge |
| Entrance canopy | Box | 2.8 × 1.2 × 0.2 | Above entrance |
| Canopy post 1 | Cylinder | radius 0.1, height 2.2 | Front-left |
| Canopy post 2 | Cylinder | radius 0.1, height 2.2 | Front-right |
| Name board | Box | 3.5 × 0.7 × 0.15 | Above entrance |
| Window 1 | Box | 1.4 × 1.2 × 0.08 | Front wall |
| Window 2 | Box | 1.4 × 1.2 × 0.08 | Front wall |

**Look:** Light cream walls, dark brown roof, muted green balcony rail. Keep the entrance and road-facing side easy to identify.

## Shared implementation rules

- Primitive geometry only: `BoxGeometry` and `CylinderGeometry`; no imported models, spheres, cones, planes or text meshes.
- Dimensions are width × depth × height for boxes. Cylinder dimensions are radius and height.
- Treat each listed row as one mesh; total parts per landmark must stay below 15.
- Use flat/simple materials; put labels and symbols on box faces using material color or a lightweight texture, not extra geometry.
- Group each landmark under one parent object so it can be moved, rotated or enabled/disabled as a unit.
- Reuse geometries/materials across repeated landmarks where dimensions match. Use shadow casting selectively and keep collision shapes simple.
- Keep vehicle entrances and nearby roads unobstructed. Dimensions are design targets; align exact positions to the game's road layout during integration.
