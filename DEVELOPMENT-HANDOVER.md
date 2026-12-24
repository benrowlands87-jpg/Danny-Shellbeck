# Danny Shellbeck — Development Handover

Updated: 24 December 2026

## Project
- Repository: https://github.com/benrowlands87-jpg/Danny-Shellbeck
- Live site: https://benrowlands87-jpg.github.io/Danny-Shellbeck/
- Main application: `index.html` (single-page HTML/CSS/JavaScript app).
- The site is a mobile-first garden simulation featuring Danny, a grey tortoise.

## User-approved direction and non-regression requirements
- Preserve Danny's established grey, domed-shell appearance and approved character identity. Do not replace him with a different character or image.
- Keep the Memories, Actions, Thoughts and Desires navigation controls. Do not remove or duplicate them.
- Keep the activity/history panel and its underlying records. The four controls filter the existing record categories; they are not four separate history systems.
- Keep the white picket fence around the original garden. The rear fence has an intentional central opening leading to the extension.
- Keep the connected explorable area called **The Land Beyond**.
- Danny should remain smaller and inside the scene, move independently in different directions, turn to face his direction of travel, articulate his legs, and route around rocks rather than walking through them.
- Danny should increasingly initiate and complete useful building projects himself.
- Continue development without asking for approval for each routine change. Verify changes and report honestly; do not claim visual/browser testing unless performed.

## Current implementation found in the repository
### Records and history
- Four navigation controls exist: Memories, Actions, Thoughts and Desires.
- A single activity-history disclosure panel displays combined records and can filter by category.
- Data is stored locally using the key `danny-shellbeck-state-v3`, with a session-storage fallback.
- The code attempts to migrate earlier v2 memories and activity history.
- The simulation creates activity, memory, thought and needs records as Danny makes decisions.
- The 24 December update seeds a genuine starting activity and memory record if those categories are empty, so their filters are not blank on a fresh visit.
- Record-button taps now open the shared history panel and scroll it into view, including on mobile Safari.
- The initial save was moved until after elapsed-time catch-up. Previously, writing the current timestamp before catch-up could erase the elapsed interval and prevent the simulation from catching up after a return visit.

### Danny and movement
- A Three.js model is rendered in a transparent canvas over the garden scene.
- Danny has a domed shell, head, tail and four articulated legs.
- The model scale is currently set to 0.19.
- Movement includes direction changes, gait animation, random destinations and basic obstacle avoidance.
- Rocks are raycast-interactive: tapping a rock sets a nearby destination.
- The older 2D portrait walker remains in the markup as a fallback element, while its CSS currently hides it.

### Garden and Land Beyond
- White picket fence runs are built in the 3D scene along the sides and rear, with an intentional rear opening.
- A path continues through a gate into a meadow beyond the original garden.
- The extension includes trees, a stream and additional rocks.
- The visible appearance and framing still require real-device visual verification. Source-code presence alone does not prove that the fence and extension are positioned or framed correctly on an iPhone.

### Building projects
- The simulation has project ideas for a small wooden seat, a simple shelter and a storage box.
- Progress is advanced as Danny makes decisions.
- Completed projects are persisted in local state and reconstructed as 3D objects when the scene loads.
- A visible 3D worksite now grows in stages from the saved current-project progress; it is reconstructed after refresh and cleared when no project is active.
- The current project panel shows status and progress.

## Latest committed change
Commit: `1584fda1a65ae8fce372cf3f3ce476c719631570`

Changes:
1. Added a persistent 3D worksite that grows through visible stages as the current saved project progresses.
2. Reconstructs the worksite from `currentProject` after refresh and removes it when no project is active.
3. Preserves completed-project reconstruction and the existing records/history interface.

## Outstanding work — do not treat as completed
1. Open the live site on iPhone Safari and verify all four record controls, record contents, persistence after refresh, and scrolling.
2. Verify the fence is visibly intact in the rendered garden and that the rear opening is obvious.
3. Verify The Land Beyond is visible within the scene, not clipped or hidden behind the original garden image.
4. Test Danny's scale and screen boundaries on narrow and wide mobile viewports.
5. Test leg articulation, turning, continuous wandering, rock avoidance, and user-directed movement. Tune movement only after observing the live render.
6. Test completed project objects and persistence after refresh.
7. Consider improving project-making behavior so Danny selects projects based on changing needs rather than always taking the first unfinished item.
8. Consider a robust fallback if the external Three.js module cannot load on Safari or a restricted network.

## Important technical notes
- The garden image and portrait are embedded as base64 data in `index.html`; avoid broad rewrites or replacing these assets without explicit need.
- Three.js is imported from jsDelivr at version 0.161.0.
- Local records live in the visitor's browser storage. Repository access cannot inspect or recover a particular visitor's private localStorage contents. Do not claim to have extracted the user's device-only history.
- The application is currently a local simulation, not a live autonomous AI agent. The on-page note says its decisions are simulated and live AI conversation is not connected.
- A successful GitHub commit does not by itself prove that GitHub Pages has finished deploying or that the live Safari rendering is correct.
