# THE VEIL — Alpha Realm

A first playable browser prototype for THE VEIL, built around the supplied fantasy GLB assets.

## Included in this milestone
- Third-person 3D scene with the supplied medieval village scene as the central settlement.
- Wide terrain, distant mountain silhouettes, forest rings, river strip, firefly motes and floating wisps.
- Farmer and Scout character selection/swap using supplied animated GLBs.
- Old Wizard and Sorceress story NPCs, plus Horned Demon and Cyclops encounter figures.
- Rune-stone discovery interaction with locally saved quest state.
- A magical projectile spell effect, point lighting and expanding rune ring.
- PWA manifest and service worker that cache the app shell, game models and Three.js modules for offline use after the first successful online load.

## Controls
- Desktop: WASD / arrow keys to move; drag the scene to rotate the view.
- Mobile: on-screen movement pad; drag the scene to look around.
- SPELL: cast a magical light shard.
- SWAP HERO: switch between Farmer and Scout.
- ACT: activate the first rune when close enough.

## Run locally
Serve this directory over HTTP (not `file://`) because the game uses ES modules, GLB fetches and a service worker. Example: `python -m http.server 8080` and open `http://localhost:8080`.

## Important alpha limitations
- This is a playable foundation, not the complete game: there are not yet full combat AI, quest chains, dialogue, inventory, boss encounters, save slots, music, or region streaming.
- The supplied Wizard and Sorceress models do not have animation clips, so they are displayed as story NPCs with magical lighting rather than newly rigged characters.
- Scout has an idle clip; Farmer uses the supplied spell-cast clip. Dedicated walk/run blending and animation retargeting are future work.
- Offline availability is strongest after the first online visit has successfully cached all model and engine files. Browser storage limits and cache eviction can vary by device.
- Before public release, confirm the licences and attribution requirements for every supplied asset pack.

## Validation performed
- Checked that every GLB referenced by the game exists in the packaged assets directory.
- Validated the PWA manifest JSON.
- Ran JavaScript syntax checks on the module, service worker and registration script.
- A live browser/device test and Vercel deployment are still pending.
