# Original driving HUD SVG designs

A fresh compact control set for our own 3D Indian driving game. These are original generic symbols, not copied from another game's interface. Each standalone SVG uses a 96×96 viewBox and has no external assets, fonts, scripts or dependencies.

## SVG assets

Raw SVG source sizes are measured in UTF-8 bytes. Every icon is below 1 KB.

### Steering wheel — 326 bytes

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 96 96"><g fill="none" stroke="#EAF2FF" stroke-width="6" stroke-linecap="round" stroke-linejoin="round"><circle cx="48" cy="48" r="34"/><circle cx="48" cy="48" r="7" fill="#38BDF8" stroke="none"/><path d="M16 39q15 10 32 10t32-10M48 55v25M18 40l-2 13M78 40l2 13"/></g></svg>
```

### Accelerator pedal — 401 bytes

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 96 96"><path d="M34 13h28l12 66H22z" fill="#14263D" stroke="#EAF2FF" stroke-width="5" stroke-linejoin="round"/><path d="M35 27h26M32 40h32M29 53h38M26 66h44" stroke="#38BDF8" stroke-width="5" stroke-linecap="round"/><path d="M48 7v12m-7-7 7 7 7-7" fill="none" stroke="#A7F3D0" stroke-width="4" stroke-linecap="round" stroke-linejoin="round"/></svg>
```

### Brake pedal — 401 bytes

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 96 96"><path d="M34 13h28l12 66H22z" fill="#14263D" stroke="#EAF2FF" stroke-width="5" stroke-linejoin="round"/><path d="M35 27h26M32 40h32M29 53h38M26 66h44" stroke="#FB7185" stroke-width="5" stroke-linecap="round"/><path d="M48 7v12m-7-7 7 7 7-7" fill="none" stroke="#FCA5A5" stroke-width="4" stroke-linecap="round" stroke-linejoin="round"/></svg>
```

### Speedometer — 484 bytes

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 96 96"><path d="M15 70a36 36 0 1 1 66 0" fill="none" stroke="#EAF2FF" stroke-width="7" stroke-linecap="round"/><path d="M25 57l-7-4m20-20-3-8m29 8 3-8m11 28 7-4" stroke="#38BDF8" stroke-width="5" stroke-linecap="round"/><path d="M48 61 68 35" stroke="#FB7185" stroke-width="5" stroke-linecap="round"/><circle cx="48" cy="61" r="6" fill="#EAF2FF"/><path d="M27 79h42" stroke="#A7F3D0" stroke-width="5" stroke-linecap="round"/></svg>
```

### Headlight toggle — 337 bytes

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 96 96"><path d="M17 29q25-17 25 19T17 67z" fill="#FDE68A" stroke="#EAF2FF" stroke-width="5"/><path d="M52 29h27M55 48h32M52 67h27" stroke="#FDE68A" stroke-width="5" stroke-linecap="round"/><path d="M10 17 5 10m9 75-9 7" stroke="#EAF2FF" stroke-width="4" stroke-linecap="round"/></svg>
```

### Camera button — 387 bytes

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 96 96"><path d="M15 30h17l7-9h19l7 9h16q6 0 6 6v36q0 6-6 6H15q-6 0-6-6V36q0-6 6-6z" fill="#14263D" stroke="#EAF2FF" stroke-width="5" stroke-linejoin="round"/><circle cx="49" cy="52" r="16" fill="none" stroke="#38BDF8" stroke-width="6"/><circle cx="49" cy="52" r="6" fill="#A7F3D0"/><circle cx="75" cy="40" r="3" fill="#FDE68A"/></svg>
```

# Mobile HUD placement and behavior

- **Steering:** bottom-left circular touch zone; support drag/hold and smoothly recenter when released.
- **Accelerator and brake:** bottom-right as two separate, clearly spaced touch targets. Hold applies input; release returns it to zero. Use cyan/mint for accelerator feedback and rose for brake feedback.
- **Speedometer:** upper-right HUD; show the live speed number and unit in the game UI. The SVG is only the gauge symbol.
- **Headlight:** tap to toggle; visibly distinguish ON and OFF using tint or a small state label.
- **Camera:** tap to cycle available views; show the current view label outside the icon.

## Implementation notes

- Keep each touch hit area at least 56×56 CSS px even when the visible icon is smaller; leave a gap between pedals.
- Use accessible labels: Steer, Accelerate, Brake, Speed, Toggle headlights, Change camera.
- Game code owns input handling, speed calculation, headlight state and camera switching; the SVGs are visual assets only.
- Suggested icon display size: 36–44 px, adjusted for viewport and safe-area insets.

## Color palette

- Dark HUD surface: #14263D
- Primary outline: #EAF2FF
- Cyan accent: #38BDF8
- Accelerator cue: #A7F3D0
- Brake cue: #FB7185
- Headlight cue: #FDE68A

This commit adds design documentation only; it does not modify game source code or wire the controls into gameplay.
