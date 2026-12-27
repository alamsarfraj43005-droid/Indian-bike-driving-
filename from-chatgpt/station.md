# Railway Station — Simple 3D Design Specification

## Placement and coordinate convention

- Use metres for all dimensions.
- Existing railway track centreline is approximately **z = -165 m**.
- Platform occupies **z = -160 m to z = -151 m** (9 m along the Z axis).
- Keep all new station geometry clear of the rail corridor. Do not move or rebuild the existing track.
- Assume the platform extends along the X axis. Adjust its length to fit the available X span.
- Ground level is **y = 0**. Suggested platform top is **y = 0.45 m**.

## Main layout

| Element | Suggested dimensions (metres) | Placement / notes |
|---|---:|---|
| Platform | 36 L × 9 W × 0.45 H | Platform width runs from z = -160 to -151; length runs along X. |
| Ticket office | 6 W × 4 D × 3.2 H | Behind the platform, on the side away from the track; ticket window faces the platform. |
| Ticket window | 1.8 W × 1.1 H; sill at y = 1.0 | Counter opening with a shallow 0.35 m canopy and a “TICKETS” sign. |
| Foot-over bridge (FOB) | 3.0 m wide; deck underside target y = 6.5 m | Crosses over track and platform; span runs along Z. Confirm clearance against the actual train height. |
| FOB stairs | 2.0 m wide; 0.17 m riser × 0.28 m tread | Stairs descend to the platform and to the safe outside-of-track side; railings about 1.0 m high. |
| Platform roof | 24 L × 5 W; underside y = 3.2 m | Flat or slightly sloped canopy, columns at roughly 4 m intervals. Keep platform edge and track visible. |
| Bench | 1.8 W × 0.45 D × 0.45 seat height | Under roof, set back from platform edge; simple metal frame and 3–4 slats. |
| Station name board | 5.0 W × 1.2 H | Above platform roofline or on a post; face the player/camera and track. Text configurable, e.g. “CITY RAILWAY STATION”. |
| Platform information board | 2.0 W × 1.4 H | Near stairs; destination/platform text configurable. |
| Lighting | 0.25 m diameter fixtures | Simple roof-mounted lights; keep light count modest for mobile performance. |

## Suggested relative placement

- Use platform X centre x = 0 unless the existing station area requires another centre.
- Platform centre: z = -155.5, top at y = 0.45.
- Platform footprint: x = -18..18, z = -160..-151.
- Ticket office: behind the platform on the side away from the track, approximately z = -146; adjust to avoid overlap.
- Centre the FOB near z = -155.5; its deck crosses the track corridor in Z and connects to stairs on both sides.
- Put benches and information boards under the canopy, preferably around z = -153.5, away from the platform edge.
- Keep a clear walking path at least 1.8 m wide between the ticket office/stairs and waiting area.

## Simple visual style

- Platform: muted grey concrete; add a tactile warning strip near the track edge without extending it into the rail corridor.
- Ticket office: small cream/white plaster building, dark window frame, red or blue ticket sign.
- FOB and roof: painted steel supports, simple deck slab and basic railings.
- Bench: dark metal supports with brown or neutral slats.
- Boards: high-contrast configurable lettering; avoid logos or real railway branding.

## Mobile-game implementation notes

- Use basic box/cylinder geometry and a small number of shared materials.
- Reuse geometry/materials for repeated roof columns, lights, benches and railings; use InstancedMesh for identical repeated parts where practical.
- Keep the station as one parent Group with named child groups: Platform, TicketOffice, FootOverBridge, Roof, Benches, Signs, and Lights.
- Use descriptive mesh names and keep the station origin at the platform centre at ground level.
- Avoid excessive small decorative meshes and real-time shadow casters. Place all visible station pieces outside the track clearance envelope.
- This is a design specification only; do not alter vehicle physics, train movement, existing track coordinates, or unrelated game systems.

## Coordinate reminder

- Existing track: **z ≈ -165 m**
- Platform: **z = -160 m to -151 m**
- Platform centre: **z = -155.5 m**
