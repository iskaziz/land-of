# LAND OF Web v0.3 — Living world and sandbox
Stages A–H release candidate, based on v0.2. All five authored Polyfork layouts preserved; new role-specific NPCs and animal models sourced from the supplied original archive. See DEVELOPMENT_REPORT.md and STAGES_A_C_REPORT.md for pass-level scope.

## Phone deployment
Extract the phone ZIP. Upload **index.html** only to your existing GitHub Pages repo (or 50webs staging folder). Its extracted size is approximately 24.82 MB; it is close to GitHub's single-file browser upload limit. Test in a staging repo or folder first. Save the previous index as rollback. The engine is bundled; no CDN. Modern WebGL2 and gzip DecompressionStream required. The original art licence must permit public distribution; the embedded model bytes are extractable. Never upload the ZIP itself as index.html.

## Play
Desktop WASD/arrows, drag camera, scroll zoom, Shift run, Space jump, C crouch, V view, X slope-climb assist. E (USE) context action, F (ITEM) use equipped item, K (CRAFT) hand crafting, J (JOURNAL) field guide, B backpack. Mobile has equivalent joystick, touch camera, USE, BAG, CRAFT, JOURNAL and ITEM controls. Health/stamina top right; survival needs optional in Settings. 10 equipped slots and 30 bag slots, tap two to swap; quantities/durability are visible. Start with tools and seed/feed/bait supplies. Gold rings mark interactions, blue rings mark water/fishing. Gather wood with axe, mine stone/ore with pickaxe, forage fibre and berries. Use hoe at empty plot, watering can when planted, USE ripe wheat. Craft at town workbench or cooking hearth. Find fish rings by lake, equip rod and bait; stand still for five seconds. Feed farm animals to build affinity, collect produce after ownership, breed two fed owned animals. Talk to residents, gift berries and trade when open. Place crafted tent, chest or fire with ITEM. Rest at a shelter or indoors from journal. Storage can accept selected equipped items; retrieve from storage panel.

## Saves & testing
v0.3 has separate localStorage save; imports legacy position/appearance once and supplies new starter gear. Progress, inventory, crop state, resources, owned animals, breeding, relationships, storage, drops, placements, survival and world time persist locally. No cross-device or multiplayer. No browser rendering was available in the build environment; offline tests and scene integration pass. Live phone QA remains required.

## Modular build
The source archive has dist/game.js, assets, world.json, source and tests. Run `python3 -m http.server 8080` from extracted root. For development: `npm install`; `npm run build`; `python3 build_phone.py`; `npm test`. To rebuild original kit geometry use `python3 build_kits.py /path/to/Polyfork_Originals.zip`, then `python3 expand_life.py /path/to/Polyfork_Originals.zip` (requires NumPy). Preserve original archive privately. Use a separate Git development branch; the phone build is generated and should not become the sole source of truth.

## Limits
The world is an experimental sandbox; not finished production. NPC schedules/relationships are rule-based, buildings use furnished role-based room subscenes, procedural locomotion where no clips are authored, no dynamic building interiors, no multiplayer. Online economy, advanced rarity, quests, combat and professional device QA are later milestones.
