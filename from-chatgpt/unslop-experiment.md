# Unslop UI experiment — City Ride India

**Status:** Audit and direction proposal first; no game-code changes yet.  
**Target live build:** https://tpm3e2nkukms.ample.run  
**Repository:** https://github.com/alamsarfraj43005-droid/Indian-bike-driving-  
**Upstream skill:** https://github.com/heydamir/unslop  
**Skill file:** https://github.com/heydamir/unslop/blob/main/skills/unslop/SKILL.md  
**License:** CC BY 4.0. If copying or adapting any Unslop material, retain attribution to Damir Sokolovsky and link to the upstream repository.

## Goal

Run a small, reversible design experiment on **only** the game's Main Menu and Garage / vehicle-selection UI. Use the upstream Unslop skill and its design-review process where the coding environment supports it. This is a visual/UI-quality experiment, not a game redesign.

## Important repository and access finding

At the time this task was prepared, the connected GitHub repository contains planning/review Markdown files only; it does **not** contain the game's HTML, JavaScript, CSS, or asset source. The live game is hosted separately at the URL above. Do not pretend that repository files contain the live game's implementation.

First determine whether you can access the actual source through the game's owning editor/workspace or another authorized project connection. If only the live URL is available, use Unslop's live-site audit/snapshot workflow and produce a proposed redesign/report. Do not claim that a generated standalone snapshot has been integrated into the hosted game.

## Scope — allowed

- Main Menu layout, hierarchy, typography, copy, spacing, color, button treatment and UI icons.
- Garage / vehicle-selection screen layout and UI presentation.
- Mobile touch-target sizing, safe spacing and portrait-screen readability.
- A restrained visual identity drawn from City Ride India's Indian-town driving/exploration world.
- Before/after screenshots or equivalent visual evidence, where the environment permits.

## Scope — forbidden without a separate explicit request

- Do not change gameplay, physics, vehicle handling, camera, controls, spawn logic, missions, traffic, NPCs, train, map, collision, asset loading or 3D world geometry.
- Do not remove or rename any existing feature, vehicle, button action, phone code or menu option.
- Do not replace existing vehicle/character 3D models or generate new paid visuals.
- Do not introduce paid APIs, subscriptions, credits, analytics, telemetry or new external dependencies.
- Do not publish/deploy, merge to `main`, or overwrite the live build as part of this first experiment.
- Do not make broad changes to settings or the in-game HUD; they are outside this experiment.

## Required process

1. **Inspect first.** Read the current project direction and latest live review. Inspect the live Main Menu and Garage at mobile-sized viewports. If source access is available, identify the exact files and existing event handlers before proposing changes.
2. **Baseline.** Record the current appearance and note existing actions/features that must remain. Capture baseline screenshots if possible.
3. **Audit honestly.** Use the Unslop skill's audit guidance. List concrete UI issues and their exact screen/element locations. If a screen is already good, say so and recommend only small refinements.
4. **Propose direction before editing.** Give five concise lines:
   - Product: what City Ride India does and who it is for.
   - Character: 2–3 concrete traits grounded in this game.
   - World: the visual/material world that informs the UI.
   - Moments: one or two places where richer visual detail belongs.
   - Signature: one repeatable detail specific to this game.
5. **Stop for user direction approval before editing.** Show the audit and five-line direction in the handoff. Do not implement the redesign until the user approves that direction.
6. **After approval only:** apply the Unslop passes to the two scoped screens, preserving all existing behavior and feature labels. Keep changes small and reversible.
7. **Verify.** Compare before/after at mobile portrait and landscape sizes where possible. Test every affected button/action and confirm that no gameplay files or systems were changed. Report exactly what was and was not tested; do not claim physical-device testing unless it was actually performed.
8. **Deliver.** Provide changed file paths, screenshots/evidence, test results, remaining blockers and a concise rollback method. Keep the experiment on this branch; do not merge it.

## Design guardrails

- Avoid generic purple gradients, excessive glow, emoji labels, noisy badges and shouty AI-style headlines.
- Do not force a generic dark SaaS dashboard aesthetic onto a driving game. The interface should belong to an Indian 3D town-driving game.
- Use restrained surfaces and clear contrast; reserve richer color for meaningful game content such as vehicle previews or location imagery.
- Keep English UI copy consistent with the existing project direction unless the owner requests a language change.
- Prioritize readability and touch usability on low-end Android phones.
- Preserve original identity; do not copy the reference game's UI, branding, map or assets.

## Handoff format

Return:
1. Source-access status (actual editable source vs live-page-only).
2. Main Menu audit.
3. Garage audit.
4. Five-line visual direction.
5. Exact files/screens that would change after approval.
6. Risks and verification plan.

**Current authorization:** perform inspection, audit and direction proposal only. The user approved trying Unslop on the Main Menu and Garage, but has not yet approved a specific visual direction or any live deployment.
