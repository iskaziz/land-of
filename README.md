# LAND OF Web v0.1 — Parallel Browser Edition

A working **Three.js third-person exploration prototype** built from the project's uploaded Polyfork GLB assets. It is independent of LAND OF Roblox and does not modify any `.rbxl` or `.rbxlx` project.

## Features implemented

- One continuous 500 × 500-unit stylised landscape, including terrain, forest, river, lake, central town, modern Japanese/NYC district, farm paddocks, campsite, woodland hamlets and cave entrance.
- 37 authored building placements, 180+ Polyfork tree placements, ground cover, vegetation, footpaths, town and city streets, dozens of props and wildlife.
- Third-person avatar, WASD/arrow-key movement, drag-to-look camera, collision boundaries, sprinting, jump, responsive phone joystick and screen buttons.
- Health and stamina display top-right, 10-slot quickbar (keys 1–9, 0), 30-slot backpack (B), item-swapping, starting lantern/map/journal, settings and save state using localStorage.
- Nine NPC characters with proximity interactions, ambient wildlife movement, simple flying silhouettes, 48-minute day/night cycle, scheduled weather, landscape minimap and cave exploration subscene.
- Quality presets including battery-saver mode. Uses original low-poly models with a compact static asset manifest.

**Scope clarification:** This is a browser game *prototype*, not a pixel-exact conversion of the latest Roblox place. Town and terrain geometry are reconstructed from the available source assets/world specifications; there is no direct conversion of Luau runtime code, Roblox terrain voxels, DataStores or Roblox character rigs. The cave uses a seamless-feeling interaction to enter a separate interior scene, rather than actual CSG terrain excavation. Animal/NPC motion is procedural and not skeletal. Save data is local to the browser.

## 🚀 Deploy from an Android or iPhone using only ONE FILE

Recommended while travelling: **`phone-upload/index.html`**, a single-file version (~few MB) containing the game, world configuration, CSS and its **gzip-compressed** Polyfork models. Three.js still loads from the version-pinned jsDelivr CDN at runtime, so the device needs an internet connection.

1. On your phone, download `LAND_OF_WEB_v0.1_PHONE_UPLOAD.zip` and extract it in Files / My Files. You will find **`index.html`**.
2. Open [github.com/new](https://github.com/new) in your phone browser and create a **public** repo named `land-of-web` (this name is only a suggestion).
3. Open that repo, choose **Add file → Upload files** (use **Desktop site** if the mobile layout hides it). Select **`index.html`** only and commit to `main`.
4. In the repo choose **Settings → Pages → Build and deployment → Source: Deploy from a branch → main / (root)** and save. GitHub Pages needs a public repo on some plans; check your account.
5. After deployment GitHub displays the Pages URL, generally `https://<username>.github.io/land-of-web/`. Open it in Chrome/Safari. No BAT, Node.js, FTP or computer is needed.

**Important:** Do not upload the ZIP itself as `index.html` or GitHub Pages won't run the game. Upload the extracted HTML file. Do not simply open the HTML from your local file manager; browser module security may prevent it from working without HTTP(S). WebGL2 and modern browser `DecompressionStream('gzip')` support are required for the single-file build.

## Alternative: full source repository (future desktop development)

`LAND_OF_WEB_v0.1_SOURCE.zip` contains the complete source tree, `world.json`, GLBs, the source art extraction script and `.github/workflows/pages.yml`. It is best used on a computer or through a Git-enabled mobile application that supports multi-file upload and folders. Enable **GitHub Actions** as your Pages source if using the included workflow. If using the single HTML upload, branch-based Pages is simpler and does not require the workflow.

To test the source locally, serve this folder via an HTTP static server. For example:

```bash
python -m http.server 8080
```

Visit `http://localhost:8080`. Do not use `file://`. The engine and GLTFLoader modules load from the same pinned Three.js CDN version.

## Project structure

| Path | Purpose |
|---|---|
| `index.html` | App shell, UI, pinned import map |
| `src/game.js` | Three.js game engine, world, interactions, input, runtime |
| `src/style.css` | Mobile-first interface, health, stamina, backpack |
| `world.json` | Authoritative placements in web coordinates |
| `assets/models/*.glb` | Original Polyfork models, individually reusable |
| `assets/manifest.json` | GLB provenance, byte counts, SHA-256 |
| `build_phone.py` | One-file, gzip-embedded mobile build |
| `build_assets.py` | Rebuild assets from your original archive |
| `.github/workflows/pages.yml` | Optional GitHub Actions Pages deployment |
| `tests/` | Offline structural and browser smoke tests |

## Gameplay and controls

| Desktop | Mobile |
|---|---|
| WASD / arrows move | Left virtual joystick |
| Mouse drag to rotate camera | Drag on right side of screen |
| Shift sprint | RUN toggle |
| Space jump | JUMP |
| E interact | USE |
| B backpack | BAG |
| 1–9 and 0 select hotbar | Tap a hotbar slot |
| Mouse wheel zoom | Fixed mobile camera zoom |

Use the lantern at night; approach residents for short conversations; walk southwest to the Hollow cave entrance and use E/USE to explore it. When inside the cave, return to its front entrance to exit. Progress is saved locally in your browser.

## Roblox interoperability strategy

The long-term web→Roblox transfer should centre on **data and independently testable gameplay concepts**, not copying JavaScript wholesale into Luau. Preserve standardised entity identifiers and export compatible records for:

- Location/layout records: `asset`, `x`, `z`, `scale`, `heading`, `region`.
- NPC schedules: `occupation`, `waypoints`, `daily events`.
- Inventory schema: item IDs, 10 equipped slots, 30 backpack slots and server-side validation.
- Environment: weather states, day length, habitat metadata, terrain materials.

**Design note:** The web uses metres-like logical units, not guaranteed 1:1 Roblox studs. Before synchronising coordinates, calibrate world origin, orientation, elevation and the stud-to-web scale. Use a separate tested conversion tool; do not overwrite the Roblox project's manually adjusted layout.

## Limitations and safety

- **No multiplayer or cloud account saves**. A browser may clear localStorage; do not rely on its contents for valuable progress.
- Static models have procedural motion; true skeletal animal rigs and humanoid animations require authored animations/skeletons.
- Collisions are simplified footprint boxes and terrain height, not a full physics engine.
- The environmental sound toggle is reserved for future original/authorised audio. No copyrighted commercial sound files are shipped.
- Browser FPS depends on device/browser/GPU. `Battery saver` reduces pixel density, but art-heavy content still requires profiling on your own phone.
- Asset provenance traces back to the Polyfork collection supplied for LAND OF. **Check your asset licence before publishing publicly.** A public GitHub Pages project exposes shipped models to visitors; use a private/staging alternative if redistribution is not permitted.
- External Three.js CDN dependency requires internet. There is no backend or authentication.

## Development status

The full project and phone build were generated locally, model GLBs parsed, JavaScript syntax checked, and archive structure tested. A browser smoke test is included; if browser access is unavailable in the build environment, do not treat the run-time as independently certified until you open the hosted page on your phone.
