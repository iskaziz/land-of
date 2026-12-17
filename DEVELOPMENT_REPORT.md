# LAND OF Web v0.3 – D–H implementation and validation
17 December 2026. Release candidate; v0.2 public site and Roblox project are untouched. All five assembled kits and 1,864 source placement records retained unchanged.

| Pass | Status | Scope and remaining limitations |
|---|---|---|
| D01 | Implemented | Daylight, fog, colour and storm lighting refinements; device visual QA pending. |
| D02 | Implemented | Six weather states, rain particles, clouds, mist, wind, occasional storm flash; no physical rain collision. |
| D03 | Implemented | Hour cycle, warmer dawn/dusk, night lamps and NPC activity changes. |
| D04 | Partial | Tree sway, water variation, animated weather and articulated birds; individual baked district vegetation/props remain static. |
| D05 | Implemented | Four seasonal terrain palettes, temperature and crop growth rates; no accumulated physical snow. |
| D06 | Partial | Market day discount, limited-time travelling-merchant offers and storm-debris collection; no flooding or simulated destruction. |
| E01 | Implemented | Original animal animation clips where provided; procedural bone poses on extracted farm skeletons. |
| E02 | Implemented | Horses, cows, goats, chickens, sheep and pigs, using supplied models. |
| E03 | Implemented | Deer, rabbits, foxes and frogs; habitat-oriented movement. |
| E04 | Partial | Fish, ducks, butterfly and frog models; low-cost original articulated bird instances rather than skeletal bird art. |
| E05 | Implemented | Walk, flee, rest, graze and owned follow modes; local obstacle avoidance, not a full predator-prey ecosystem. |
| E06 | Implemented | Feed, affinity, ownership, produce, paired breeding, persistent young animals and gradual scale growth. |
| E07 | Implemented | Visibility radius, finite starting population and maximum eight additional bred animals; no population migration/evolution. |
| F01 | Implemented | 17 named residents with supplied occupation-specific rigs and clothing, bone-driven movement. |
| F02 | Partial | Bounded grid A* with collision and diagonal checks; not a complete crowd simulator or interior navigation mesh. |
| F03 | Implemented | Work, rest, meal, recreation, wander and market-event schedules. Schedule locations are local outdoor points, not actual indoor jobs. |
| F04 | Partial | Distinct professions and local work areas, basic trader transactions; no simulated residential ownership or autonomous business accounting. |
| F05 | Partial | Branching dialogue choices, role-specific guidance, persisted talk counts and gifts; no general natural-language NPC AI. |
| F06 | Implemented / partial | Persistent trust and animal affinity; no broad faction or romance system. |
| F07 | Implemented | Merchant, baker, farmer, ranger, blacksmith, guard, doctor, fisher, shopkeeper, courier and others; medical and guard services are not fully simulated. |
| F08 | Partial | Market/merchant and storm-debris events, market schedule and price changes; not a full festival calendar. |
| G01 | Implemented | Nearest contextual resource, animal, NPC, plot, fishing, station and door interactions. |
| G02 | Implemented | 10 hotbar and 30 backpack slots; swap, equip and quantity/durability indicators. |
| G03 | Partial | Item categories, stacks and tool durability; item rarity not developed. |
| G04 | Implemented | Drop/pickup, consumables and placeables, inventory transfers. |
| G05 | Implemented | Wood/ore/stone/fibre/berries, tool requirements and regeneration cooldowns; tree meshes remain standing. |
| G06 | Implemented | 15-slot storage at town and placed chests; persistent contents. |
| H01 | Implemented | 18 recipes, hand/workbench/fire rules and atomic resource consumption. |
| H02 | Implemented | Crop plots, hoe, seeds, watering, growth, rainy weather and harvesting. |
| H03 | Implemented | Bread, cooked fish and harvest stew, food effects. |
| H04 | Implemented | Marked fishing sites, rod, bait, five-second channel, movement cancellation and catch. Fish species not separately modelled in inventory. |
| H05 | Implemented | Optional food, water, rest and warmth system (off by default), temperature and health effects. |
| H06 | Implemented | Deployable tent and campfire, rest/restore, camp and cooking stations. |
| H07 | Implemented | Tool repair, plank/rope/bar/feed processing and copper tool upgrades. |

## Validation
- 102 runtime GLBs parsed using the bundled Three.js version; 128 stored manifest file hashes validated. 102 embedded assets decompress to the exact source bytes.
- All 1,864 source kit transforms and 52 kit entrance markers regression checked.
- Geometry helper tests, atomic item/recipe operations, resource regeneration, durability, crop growth, breeding, produce, storage, consumption, survival and route/schedule unit tests passed.
- Actual Three.js scene-graph integration with loaded GLTF models and a minimal test DOM: all 17 residents and 41 animals constructed, 12 plots and 93 resource nodes in the test scene, update loop, gather operation, craft-panel callbacks and JSON state serialisation passed. This test uses a simplified ground/water sampler, no WebGL.
- Phone HTML: 24,819,824 bytes at build time; under 25,000,000-byte limit. No CDN dependency.
- Chromium wrapper exists but its executable is missing. No visual rendering, device FPS, thermal or actual touch performance certification. Test on your phone before production.
- No live site deployment or Roblox code changes. Public-distribution licence remains user's responsibility.
