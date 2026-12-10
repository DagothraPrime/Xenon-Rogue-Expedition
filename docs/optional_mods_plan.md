# Optional mods plan: Xenon Ships Research and Xenon Overhaul

Decided 2026-12-06 (Robert): both mods are **optional** dependencies. Rogue Xenon Expedition must run without them, run cleanly alongside them, and over time stop needing them.

## Today (v0.6.x)
- `content.xml` has commented-out optional dependency lines. Fill in each mod's real `id` (from its own `content.xml`) and uncomment. Optional dependencies only force load order: this mod loads after them, so our patches win.
- `libraries/wares.xml` adds Xenon-method recipes only where a ware has no `xenon` recipe yet (`[not(production[@method='xenon'])]`). With Research loaded, its recipes win; without it, ours fill the gap.
- Tag fixes are guarded with `[contains(@tags, 'noplayerblueprint')]`, so they do nothing if Research already unlocked the ware.

## What we use from each mod
| Mod | What we lean on | Plan |
| --- | --- | --- |
| Xenon Ships Research | Player-Xenon components, Xenon recipes, exposing the `xenon` build method in the UI | Absorb: re-create the recipes and blueprint unlocks we need in our own `wares.xml`, then drop the dependency |
| Xenon Overhaul | Extra Xenon hulls that fill fleet-composition gaps | Keep optional: reference its ships only behind optional blueprint lists or MD checks (`@macro.x`) so a missing ship never breaks the start |

## Running both without switching mods around
Goal: one mod list for every playthrough. In a Rogue start, our mod switches off the parts of Research we don't want. In any other start, Research behaves normally.
1. **Data patches** (wares, recipes) apply to every start, so only patch what's harmless for normal play too. Anything start-specific goes in MD.
2. **MD-driven overrides**: Research's research and unlock cues can be cancelled from our gamestart cues (`cancel_cue`, as `nez_start_hq.xml` already does for Boso), scoped to our gamestart ids only.
3. **Inventory first**: list Research's MD cues and `wares.xml` patches (from the local copy in the Vortex mods folder) and mark each one keep, override or absorb.

## Build method (decision 3)
- There is one Xenon build method: vanilla `xenon`. The custom `xenonlike` method is gone.
- v1 follows Research (Robert, 2026-12-07): Research keeps most Xenon wares on the `default` method and we do not fight that. Our own xenon recipes are added only where a ware has none.
- Since v0.6.1 our `wares.xml` exposes the `xenon` method itself (same replace Research does), so it stays selectable without Research.
- Auto-select **works** (confirmed in game 2026-12-07 on the unrestricted start): a production method with `<default race="X"/>` is picked for a player whose character macro has `race="X"`. Vanilla already ships `<default race="xenon"/>` on the `xenon` method, so the only thing needed is a xenon-race player character (`character_player_nez_xenon_macro` in `libraries/character_macros.xml`). Since v0.6.2 **both** starts use it. Our own guarded `<default race="xenon"/>` add never matched and is gone.
- The Yaki fallback is off the table for now: Reemergence already defines a `yaki` method with `<default race="yaki"/>`, so a Yaki-race player would get Reemergence's Yaki method, not Xenon.
- `set_object_build_method` from the old notes is unverified and not needed.
- Long term: a real Xenon player character, if the engine allows it (workforce race is an open question).

## Phase-out order
1. Inventory what we use from Research (above).
2. Move the needed recipes and unlocks into our `wares.xml`.
3. Test a Rogue start with Research disabled.
4. Downgrade Research to "compatible, not used".

## Findings from the installed mods (2026-12-06)
- Ids: `xenonshipsresearch` (folder is `xenonshipresearch`), `lc4hunter_xenon_overhaul`, `lc4hunter_xenon_overhaul_vro`, `reemergence` (v188).
- Research's `wares.xml` exposes the `xenon` method in the UI (`/wares/production/method[@id='xenon']/@tags` set to a space) and re-points recipes: 37 Xenon wares move to the `default` method, 49 others move to `xenon`. So with Research loaded, most Xenon ships and modules build with the **default** method, and our guarded `xenon` recipes are added alongside. Without Research, only ours exist.
- This is the main thing to settle for "one Xenon build method": either follow Research (Xenon wares on `default`) or override it back to `xenon` in a Rogue start.
- Research patches these wares, so the ids exist: `ship_xen_s_fighter_02_a`, `ship_xen_s_heavyfighter_01_a`, `ship_xen_m_corvette_01_a`, `ship_xen_m_corvette_02_a`, `ship_xen_m_miner_solid_01_a`, `ship_xen_xl_destroyer_01_a`, `ship_xen_xl_carrier_01_a`, `turret_xen_l_xppc`, `turret_xen_l_obliterator`. `research_equipment_xenon` and `research_warp_hq_02` are real research wares too.

## In-game results
- 2026-12-06, first load of v0.6 (Robert): no crash to menu or desktop. N fighters docked at the PE-TM (S+M clamp works for S). H-EB accepted the builder role and flew toward the station; build completion not yet observed.
- 2026-12-07, second session on v0.6 (Robert), story start:
  - Works: boot notifications fire with no visible errors, miners fill the build storage, H-EB builds (a pier completed), SE-T trades energy cells at the pier.
  - Station drones wanted Smart Chips and Drone Components until the station was switched to the Xenon method by hand. Cause: the station starts on the `default` method. Fix path: build method auto-select (above).
  - SE-T had no cargo drones: the gamestart gave it none. Fixed in v0.6.1 (20 cargo drones at start).
  - Drone transfer into the SE-T never completes, from the H-EB or from the station. Not explained yet. The SE-T's drone wiring (`con_dock_xs`, `con_shipstorage_xs_01`, `storage unit`) matches Reemergence's L ships and our H-EB, which does use drones. The drone wares sitting in the station's cargo are plain cargo, not usable units. Retest after v0.6.1 now that the SE-T owns drones.
  - SE-T docks inside the pier geometry: it is an M hull classed as `ship_l`, so the pier parks it at L distance measured from a tiny hull. Cosmetic.
  - "Neither trade partner has cargo drones" at the build storage is vanilla behaviour for an L ship without drones.
  - No ship had resource probes and none could carry them (no `deployable` capacity). Fixed in v0.6.1.
  - CPU ship: no cargo hold, no auxiliary orders, M ships cannot dock. Cause found on 2026-12-07 (see the v0.6.1 session below): the hull patch sat at the wrong path and never loaded.
  - Starting station has no L/XL dock and 18 power arrays: it uses the placeholder plan `xen_power_array`, which is not ours and not Reemergence's. Plan: Robert builds the wanted layout in game, saves the construction plan, and we ship that. Done in v0.6.6 (`nez_xenon_test_station`).

## v0.6.1 changes (2026-12-07, untested in game)
- Gamestarts: SE-T starts with 20 cargo drones and 5 resource probes; PE-TM with 10 probes and 5 satellites; H-EB with 5 of each; CPU ship with 20 cargo and 10 repair drones. Both starts get blueprints `resourceprobe_01`, `satellite_mk1`, `satellite_mk2`.
- Ship macros: `deployable` capacity on PE-TM (30), SE-T (20), H-EB (40), CPU ship (100). Bogus `<dockingbay allowunits="1"/>` removed from the SE-T.
- CPU ship is now an auxiliary: `purpose primary="auxiliary"`, `ship type="resupplier"`, `buildmodule_gen_resupplier_macro` on `con_buildmodule_s`, XS drone storage. Pattern copied from Reemergence's Genthus.
- Dock test built in: two CPU clamps (`front_left_01`, `front_right_01`) use Reemergence's M-only `dockarea_invisible_m_macro`. If M ships dock only there, the dual `dock_m dock_s` tag does not work for M.
- Hull patch tidied to the form Research uses on its Timelines hull patch.
- `wares.xml`: exposes the `xenon` method, guarded `<default race="xenon"/>`, guarded xenon recipes for the three deployables, fighting drone tags now match Research (`drone equipment`).
- Unrestricted start: xenon-race player character (experiment) and its own MD file for identity, relations and HQ cleanup.
- Removed the dead `dockarea_invisible_m_macro.xml` diff (wrong path, wrong selector, never applied).

## In-game results on v0.6.1 (2026-12-07, Robert, story start, with debug log)
- Unrestricted start begins with the Xenon build method selected. Auto-select is solved.
- Terran reputation started at -15. Our MD never set it. v0.6.2 sets -0.60 both ways (hostile).
- CPU ship: accepts "Supply Fleet", but no re-arm or repair orders for other ships, no M/L/XL docking, no cargo hold. An S ship (a T) docks in the hull's physical bays. Encyclopedia: Storage 0, M Docks 0, S Docks 0, Ship Storage 0, Drone Capacity 90.
  - Cause: `ship_tfm_xl_carrier_02` is a **base game** hull (`assets/units/size_xl/`), not a Timelines file. Our patch lived under `extensions/ego_dlc_timelines/` and the game never loaded it, so the clamps and the build module connections did not exist. The macro also named slots the hull does not have (`con_storage01`, `con_dock_xs_01`, `con_buildmodule_s`) and wired only 4 of the 18 bays with no S ship storage.
  - "Supply Fleet" showed up because the macro already said auxiliary/resupplier. The supply services need the build module and somewhere to dock, and both were missing.
- SE-T: drone transfer to or from any other ship still hangs. The log has no error for it. Still unexplained. The SE-T's wiring matches working ships, and `aiscripts/order.trade.wareexchange.ship.xml` is replaced by other mods in the test stack (kuertee, mycu), so the next test is a drone transfer between two other capital ships (H-EB and CPU ship). If that hangs too, it is not the SE-T.
- SE-T cannot trade with the station without a pier ("cannot dock"). That is vanilla: L and XL ships trade with stations at a pier. Cargo drones only cover build storage and ship-to-ship transfers.
- Log errors that were ours (all fixed in v0.6.2): `resupply` attribute/element rejected (19 lines), `Invalid workforce race/capacity combination`, `nez_start_init.xml(28): Operator expected` (a doubled quote inside an MD string) which also killed boot message 2, 116 NPC "XEN Raiding Party D" ships offered to the CPU ship as subordinates (`find_ship faction=` is ignored; the filter is `owner=`), `Property lookup failed: faction.damarr / daldari / galdente / mindatar`, two stub MD files with cues that have no conditions, a launch tube diff that never matched, and "No matching node" lines from our guarded ware patches.
- Log noise that is **not** ours: 43,876 of the 372,937 lines are "'Docking Bay' is not of class destructible" from the workshop mod "Player Owned Immortal Property".
- The SE-T component logs four "@Artists" warnings about ungrouped connections (two shields, a turret, the engine). Left alone on purpose: grouping them changes what can be shot off the ship.

## v0.6.2 changes (2026-12-07, untested in game)
- CPU hull patch moved to `assets/units/size_xl/ship_tfm_xl_carrier_02.xml` (the base game path). It adds only `con_nez_*` connections: six M clamp points, a build module slot and a ship trader slot. Checked against the real hull file: the selector matches, no name collisions.
- CPU macro rewired to the hull's real slot names: cargo on `con_storage_01`, drones on `con_dock_xs` + `con_shipstorage_xs_01`, all 18 physical S bays (`con_launchtube_s_01_a` to `_r`) + `con_shipstorage_s_01` exactly like the vanilla CPU macro, six `dockarea_invisible_m_macro` clamps for M ships, `buildmodule_gen_resupplier_macro` on `con_nez_buildmodule`.
- Docking design (decided by Robert, 2026-12-07): S ships use the physical bays, M ships hang on invisible exterior clamps. Clamp positions are a first guess (x 1000 either side, z 1400 / 900 / 400) and need eyes in game.
- Removed `<resupply />`, `resupply="1"` and `<workforce capacity>` from the CPU macro.
- MD: boot message 2 text fixed, escort assignment uses `owner="faction.player"`, optional faction lookups use `@faction.x`, Terran relation -0.60 in both starts, stub files `nez_shared.xml` and `nez_helpers.xml` deleted.
- `wares.xml`: `silent="true"` on the 110 guarded patches, redundant default-race add removed.
- Story start now uses the xenon-race player character too.
- Dead `launchtube_xen_s_01_macro.xml` diff deleted.
- Version marker is now `v0.6.2.txt`, `content.xml` version 62.

## In-game results on v0.6.2 (2026-12-07, Robert, story start, with debug log)
- Works: Xenon method preselected in the story start. Probes and satellites deploy from the PE-TM. CPU ship: hull patch loads (log lists it), S ships dock in the physical bays, M ships dock at the invisible clamps, repair and resupply orders work, cargo hold exists. SE-T: collect drops works.
- Player is stuck in external view and cannot leave the pilot seat. New with the xenon-race character (v0.6.1 story start used `character_player_fight_macro`). Working theory, not proven: the vanilla xenon race is a machine race without walking-character data. Reemergence's `races.xml` shows what that data looks like (`<character height>` with `<speed>`, `<spacesuit>`).
- CPU ship does not move. Cause: a gamestart `<loadout>` replaces the macro's default loadout, and since v0.6.1 ours listed only drones. The ship spawned without engine, shields or turrets.
- T scouts have one engine out of two and count as "missing mandatory upgrades" on the resupply screen. The hull has `con_engine_01` and `con_engine_02` (checked against VRO's copy of the macro); our start fitted one.
- H-EB engines look wrong to Robert. The H-EB is on the Terraformer L hull and our start fits `engine_xen_l_allround_01_mk1`. There is a second Xenon L engine, `engine_xen_l_allround_02_mk1`. Which one the hull was drawn for is unknown.
- OTAS traded with the station: OTAS, Split, Free Families, Fallen Families, Court of Curbs, Boron, Pioneers and the pirate factions were never set by our MD.
- Transfers: H-EB to CPU ship completes (about 10 minutes). SE-T to H-EB does not complete in 20 minutes. Cargo drones struggle to get back into the SE-T. So the SE-T is the suspect, specifically its drone dock, which sits inside a rear bay on a hull that never uses drones in vanilla.
- Encyclopedia still lists 0 M docks and 0 S docks for the CPU ship although both work, and shows ship storage 100. Cosmetic, cause unknown.
- Crew cannot be hired or changed on the resupply screen. Expected for now: there are no Xenon crew characters for the player. Part of the long-term "real Xenon characters" goal.
- Docking approach paths on the CPU ship are ugly: ships bump around the hull or try to fly through the core before finding the dock. Works, slow. Robert: fix later, and the M clamps may move to the red spots on the front rim.
- Log, 14 lines, also present in the v0.6.1 log: "Duplicate or reserved gamestart player property id" for all seven ship ids in both starts. Cause unknown. Both starts used the same ids, so v0.6.3 gives the unrestricted start its own.
- Log noise that is not ours: 121,506 of 698,350 lines from "Player Owned Immortal Property".

## v0.6.3 changes (2026-12-07, tested, see results below)
Fixes, both starts:
- CPU ship gamestart loadout is complete: engine, 4 XL shields, 38 M shields, 64 M turrets, thruster, drones.
- T scouts: both engine slots filled with the hull's default engine (`engine_xen_s_combat_01_mk1`).
- Relations set for every remaining faction (table below).
- Blueprint for the second Xenon L engine added.
- SE-T drone dock moved from inside the rear bay to open space under the belly (y -9.3 to -26). A test: if drones still struggle, the dock was not the problem.

Experiments, unrestricted start only (the story start keeps the known behaviour for comparison):
- Player character `character_player_nez_rogue_macro` with our own race `nezxenon` (`libraries/races.xml`, shaped like Reemergence's yaki race). `wares.xml` adds `<default race="nezxenon"/>` to the xenon method. To check: Xenon method still preselected, first-person view works, the player can leave the seat.
- H-EB fitted with `engine_xen_l_allround_02_mk1`.
- Ship and station ids prefixed `nezu_`. To check: the "Duplicate or reserved" lines disappear from the log.

Starting relations (both starts, set by MD 20 seconds after game start):

| Faction | Value | UI (about) | Since |
| --- | --- | --- | --- |
| Xenon, Yaki | 0 | 0 | v0.6 |
| Terran | -0.60 | -28 | v0.6.2 |
| Segaris Pioneers | -0.45 | -27 | v0.6.3 |
| Alliance of the Word | -0.40 | -26 | v0.6 |
| Holy Order | -0.35 | -25 | v0.6 |
| Fallen Families | -0.32 | -25 | v0.6.3 |
| Zyarth Patriarchy (split) | -0.25 | -24 | v0.6.3 |
| Argon, Antigone, Paranid, Trinity | -0.20 | -23 | v0.6 |
| Free Families, Boron, OTAS | -0.20 | -23 | v0.6.3 |
| Hatikvah, Teladi, Ministry | -0.15 | -22 | v0.6 |
| Court of Curbs | -0.15 | -22 | v0.6.3 |
| Buccaneers, Scale Plate, Vigor Syndicate, Riptide Rakers | -0.06 | -18 | v0.6.3 |
| DeadAir EVE factions | -0.18 to -0.22 | -23 | v0.6 |

Reading the scale: at -10 a faction is hostile and will not trade or let you dock, at -20 it attacks your military ships, at -25 it kills on sight. The pirate factions sit just under hostile on purpose: the roadmap wants a fringe faction to be the first one willing to deal. Kha'ak are left on the game default.

## In-game results on v0.6.3 (2026-12-07, Robert, both starts, with debug log)
Works:
- CPU ship flies (both starts). The complete gamestart loadout was the fix.
- Unrestricted start, `nezxenon` player: Xenon method preselected AND the player can leave the seat.
- Unrestricted start: H-EB with `engine_xen_l_allround_02_mk1` "looks MUCH better".

Still broken:
- Story start (race `xenon` player): cannot leave the seat. Expected, it was the control group.
- Transfers at the CPU ship for L and XL ships. The H-EB (XL) pushes against the hull for about a minute, slides through it, then snaps to a parking spot in open space next to the hull. The SE-T (L class, 132 m M-size hull) bounces around the hull and never settles, so SE-T to CPU transfers could not be tested, and neither could the moved SE-T drone dock.
- Log: "Duplicate or reserved gamestart player property id" is still printed for all 7 `<property>` ships of BOTH starts, including the `nezu_` ids. Sharing ids between the two starts was therefore not the cause. Open.

What we know about the parking problem, and what we do not:
- Not our wiring: the vanilla Terran auxiliary keeps its build module and ship trader on the hull spine exactly as our CPU patch does (checked in VRO's copy of `ship_ter_xl_resupplier_01.xml`), so those connections are not parking spots.
- Other mods are not involved: KUDA AI tweaks only adds debug lines to `move.park` and `order.dock`; VRO and Reemergence ship no parking scripts.
- The log has no script error for the transfer orders.
- The CPU hull is a hollow shell around the red core (1,640 m wide, 1,600 m tall, 3,670 m long). Ships already tried to fly through the core when docking on v0.6.2.
- How the game picks the parking spot: see "What the vanilla parking scripts do" below (Robert uploaded the scripts).

## v0.6.4 changes (2026-12-07, untested in game)
Promoted to both starts:
- Player character is `character_player_nez_rogue_macro` (race `nezxenon`). The `race="xenon"` macro is removed.
- H-EB fits `engine_xen_l_allround_02_mk1`. The ware gets a guarded `xenon` recipe like the other engines (vanilla already tags it as equipment; Research moves its recipe to the xenon method), and the story research cue grants its blueprint.

Experiment, unrestricted start only:
- `nezu_transport_m_test`: an M-class twin of the SE-T (`ship_xen_m_transport_se_02_macro`) on the vanilla SE hull component, with the SE-T's container storage and numbers, and no cargo drones. Reason: every SE-T failure so far is L-ship behaviour (needs a pier at stations, parks alongside other ships, depends on cargo drones docking). An M ship docks instead. To check: it docks at a CPU ship clamp and transfers cargo while docked; it trades at a station without a pier; it collects drops.
- If the twin behaves, the decision for Robert is whether the SE-T becomes M class (reverses decision 5 of 2026-12-06).

Zero-change tests worth running on the existing ships:
- Reverse the transfer: select the CPU ship and order IT to transfer with the SE-T or H-EB, so the big ship parks next to the small one.
- SE-T with H-EB transfer: tests the moved SE-T drone dock without the CPU hull in the way.

## What the vanilla parking scripts do (8.00, read 2026-12-07)
Sources: `aiscripts/order.trade.wareexchange.ship.xml`, `move.park.xml`, `order.dock.xml`, uploaded by Robert from his unpacked game.

Ware transfer between two ships (`order.trade.wareexchange.ship`):
- If either ship is NOT a capital ship and one can dock at the other, the small one gets a `DockAt` order and the trade runs while docked. If neither can dock, they use `move.wareexchange` (drop the cargo, the other collects it).
- If BOTH are capital ships (class ship_l or ship_xl), the active one always runs `move.park`, even when a fitting dock exists. So an L-size clamp on the CPU ship would not help the L-class SE-T. Both ships need at least one cargo drone between them or the order fails ("No available cargo drones").
- The passive ship first moves to a safe position, then signals ready. The active ship waits for that signal before it moves.

Resupply and repair (`order.dock`): a capital ship sent to a resupplier or carrier that has no fitting dock also runs `move.park`. Same routine, same problem.

Parking (`move.park`):
1. `find_tradeoffer_parking_slot` on the target, then `connect_to_trade_location` (the ship counts as parked from here on).
2. `get_trade_parking_pos approach="true"`: fly to the approach position, collisions ON.
3. `get_trade_parking_pos approach="false"`: returns parking position, rotation and quadrant.
4. `disable_collisions_between` the two ships, avoidance off, then `move_strafe` (quadrant left or right), a reverse `move_to` (back) or a plain `move_to` (anything else).
5. `enable_collisions_between`.
Both positions come from the game engine. The script holds no numbers and prints none.

How that matches what Robert saw at the CPU ship: pushing at the hull is step 2, sliding through the hull is step 4, and being thrown to open space is what step 5 would do if the parking position lies inside the hull. That last link is inferred, not measured. v0.6.5 measures it.

## v0.6.5 changes (2026-12-07, tested, see results below)
- New `aiscripts/move.park.xml`, a diff patch that only acts when the parking target is our CPU ship.
  - Both starts: logs the game's approach position, parking position, rotation, quadrant, the slot's component and both ship sizes. Search the log for `[NEZ parking]`.
  - Unrestricted start only (`global.$nez_cpu_park_override`, set in `md/nez_start_unrestricted.xml`): replaces both positions with a lane beside the hull at z -900, y 0, on the side the ship is already on. Park x = 826 + 250 + size/4, approach x = park x + size/2 + 300. Quadrant forced to left or right so the last leg is a strafe.
- Not known yet: whether the trade still runs when the ship is not at the game's own parking position, and how the ship leaves (vanilla `move.unpark` not read).

## In-game results on v0.6.5 (2026-12-07, Robert, unrestricted start, with debug log)
- Parking lane: works. H-EB and L-class SE-T both park beside the CPU ship and the transfer finishes, for cargo and for drones.
- What the game itself wanted (the `[NEZ parking]` lines):
  - H-EB (size 1235): approach and parking position both (241, 0, -1) relative to the CPU ship, quadrant left. That is inside the hull (half-width 826 m). The v0.6.3 guess was right.
  - SE-T L (size 150): approach and parking position both (0, 0, 0), quadrant none. The game found no position at all, which explains why that ship never settled.
  - Our lane put the H-EB at x -1385 and the SE-T at x -1113, both at y 0, z -900.
- Capital to capital transfers are still very slow (H-EB slow, SE-T slower). Robert: "ship <> ship works, but I really shouldn't ever do it". The cargo is moved by the game's drone traffic inside `execute_trade`; no script step sets the speed. Not known: whether drone count, the 1.3 to 1.6 km flight from the lane to the CPU ship's one drone dock on top of the hull, or the single drone dock on each ship is the limit.
- Leaving: both ships move apart in open space after the transfer. Looks odd, harmless. `move.unpark` still not read.
- M-class SE-T twin: docks at a CPU clamp and moves cargo both ways without trouble. It could not hold or hand over drones (v0.6.4 gave it no unit storage).
- Robert saved a station layout in game, `XenonTestStation`: Xenon S, M and XL yards, an Argon pier, two dock areas, three storage modules, two solar panels. It is in the root `constructionplans.xml` of his X4 user folder (twice, once as "Xenon Test Station").
- Log: 15 "Duplicate or reserved gamestart player property id" lines, as before. 13,581 "no path possible" lines come from one VRO Scale Plate patrol ship, not from us.

## v0.6.6 changes (2026-12-07, tested, see results below)
- New `libraries/constructionplans.xml`: plan `nez_xenon_test_station`, copied entry for entry from Robert's `XenonTestStation`. Both starting stations use it instead of `xen_power_array`.
  - Every module is a base game macro: `dockarea_xen_m_station_01`, `xenon_small_station_01_base` / `_storage_01` / `_solarpanel_01`, `buildmodule_xen_ships_s` / `_m` / `_xl`, `pier_arg_harbor_01`. Research only patches them (build sets so the player can build them, and the XL yard's builder classes), so the station does not need Research.
  - Research sets the XL yard to build `ship_xl ship_l`. Without Research the yard keeps the base game value, which I have not read (ship_xl only is my inference). If so, the L-class SE-T can only be built with Research loaded; an M-class SE-T would use the M yard.
  - Not known: whether a station spawned by a gamestart gets its ship traders the way a player-built yard does.
- Parking lane is now always on, in both starts. The switch `global.$nez_cpu_park_override` is gone from `aiscripts/move.park.xml` and `md/nez_start_unrestricted.xml`. The log lines stay.
- Unrestricted start only, two tests:
  - M-class SE-T twin: `storage unit="20"` on its macro and 10 cargo drones at start. Question: can an M-class ship hold drones and hand them over while docked? No M ship in the files I could read has unit storage, so this may be refused.
  - More cargo drones for capital transfers: CPU ship 60 (was 20), H-EB 40 (was 10), L-class SE-T 36 (was 20, 36 is its full unit storage). The story start keeps the old numbers. If transfers in the unrestricted start are much faster, drone count is the limit.
- Open decision for Robert: SE-T as M class (docks, quick transfers, M yard) or L class (parks, slow drone transfers, pier at stations). Reverses decision 5 if M.

## In-game results on v0.6.6 (2026-12-07, Robert, with debug log)
- Station: spawned from our plan `nez_xenon_test_station`, and it has a Ship Trader. A gamestart station does get its ship traders.
- M-class SE-T twin: docks and hands drones over without trouble. As an M-class ship it never uses them (it flies to drops itself). Robert's call: the SE-T becomes an M-class ship, the drone launch parts go, a little drone storage stays so it can ferry spares.
- L-class SE-T in the build menu: no engine and no turret blueprint offered. Not chased, the L version is gone in v0.6.7.
- Build menu, missing blueprints. Cause found by comparing each ship's default fit with both blueprint lists: the menu flags every part of a ship's default fit that has no blueprint.
  - VRO puts an internal shield (`ishield_xen_*` on `con_ishield_01`) and flares on every Xenon ship. Neither start granted any.
  - Thrusters: the M (`ship_xen_s_fighter_02_a`) wants `thruster_gen_s_combat_01_mk3`, the B wants `thruster_gen_m_allround_01_mk3`, the K `thruster_gen_l_allround_01_mk3`. We granted 5 of the 18 generic thrusters (6 in the unrestricted start). There are no Xenon thrusters, so the "plain" ones Robert saw on the S and the SE are correct.
  - The P's launcher (`weapon_xen_light_launcher`, VRO) fires `missile_xen_xn101`. No missile blueprint was granted.
  - Consumables granted so far: probe and both satellites. Not granted: flares, mines, nav beacon, laser towers.
- Ships listed at the wharf without a blueprint, and where they come from:
  - Base game: H (`ship_xen_l_terraformer_01_a`), M0 (Timelines mothership, ware `ship_xen_xl_mothership_01`).
  - VRO: LX (`ship_xen_s_fighter_lx`), missile destroyer (`ship_xen_xl_mdestroyer_01_a`, probably the "V").
  - Reemergence: Y (`ship_xen_m_fighter_y`), IX (`ship_xen_xl_reclaimer`).
  - Xenon Fleet Overhaul (optional): NX (`ship_xen_s_fighter_lc4_01`), SX (`ship_xen_m_miner_lc4_01`), PX (`ship_xen_m_fighter_lc4_01`), Q (`ship_xen_l_destroyer_lc4_01`), G (`ship_xen_xl_destroyer_gx_01_a` and `_b`), second K (`ship_xen_xl_destroyer_01_b`), second I (`ship_xen_xl_carrier_01_b`).
  - Research's own tree unlocks N, M, T, F, SE, PE, B, H, K, I and M0. Nothing in any mod unlocks the VRO, Reemergence or Overhaul extras for a player.
- Log:
  - New: `The key name "unlockpaintthemes" is not recognized in lookup 'GameStartXML'`, once per start. Our attribute, removed in v0.6.7.
  - No error for any ware in our blueprint lists. Wares tagged `noplayerblueprint` are granted and usable all the same (the P shows VRO's launcher).
  - Research's M0 unlock is broken in 8.00: its `wares.xml` patches `ship_xen_xl_mothership_01_a` (no such ware, two "No matching node" errors) and its MD looks up `ware.engine_xen_xl_mothership_01_allround_01_mk1` ("Property lookup failed"; the ware is `engine_xen_xl_mothership_01_allround_mk1`).
  - Research's patches on all 18 thrusters, flares, the three mines, the nav beacon and both laser towers applied cleanly, so those ware ids exist and each already has a production named `{20206,601}`.
  - 15 "Duplicate or reserved gamestart player property id" lines, as before.
- Not reported: whether the extra cargo drones (CPU 60, H-EB 40) made capital transfers faster.
- Side note from Robert: a droid mod (`z_kosh_droid_habitat`, for Star Wars Interworlds) might help with Xenon crew. First look, see "Xenon crew: what the droid mod shows" below.

## v0.6.7 changes (2026-12-07, untested in game)
- SE-T is an M-class ship in both starts. Reverses decision 5 (2026-12-06), on Robert's word after the v0.6.6 test.
  - `ship_xen_m_transport_se_01_macro` is now `class="ship_m"` on the vanilla SE hull `ship_xen_m_miner_solid_01`. The twin macro `_02`, its test ship and our L-class hull copy `ship_xen_m_transport_se_01.xml` are deleted (that copy caused the "@Artists" warnings).
  - No XS dock and no XS storage wired, so it cannot launch or recover drones. `storage unit="20"` stays; it starts with 10 cargo drones as freight.
  - Not tested without the XS dock: whether it can still take drones on and hand them over. If not, the two connections go back in (they are listed in the macro's header comment).
- Blueprints, story start (gamestart list and the research token list in `md/nez_start_research.xml`): the default-fit parts of the ships it already grants. 5 internal shields, `missile_xen_xn101`, `countermeasure_flares_01`. No new ships.
- Blueprints, unrestricted start:
  - In `gamestarts.xml`: the other 12 generic thrusters; ships H, LX, Y, missile destroyer, IX; all 11 VRO and Reemergence internal shields; `missile_xen_xn101`, `missile_xen_cruise`, `missile_tomahawk`; `weapon_gen_s_xentorp`, `weapon_xen_m_plasmabomb`; `shield_xen_m_standard_04_mk1`; flares, 3 mines, nav beacon, 2 laser towers.
  - In `md/nez_start_unrestricted.xml`, cue `NEZ_Unrestricted_Init`: the 8 Overhaul ships, 2 engines, 1 weapon, 1 turret and 4 internal shields, each inside `<do_if value="@ware.x">`, because those wares only exist when the optional mod is loaded. Same form as the `@faction.x` blocks in that file, which work.
  - Left out: M0. Research's unlock for it is broken (above) and no file I could read has its recipe. Also left out: the CPU ship's `engine_tfm_xl_carrier_02_allround_01_mk1` and `shield_xen_xl_standard_02_mk1`, whose ware ids I could not confirm.
- `libraries/wares.xml`: for every newly granted ware, a guarded, silent `xenon` recipe; for ships also a guarded drop of `noplayerblueprint`, the player as owner, and removal of a `noplayerbuild` tag on the `xenon` recipe. Mod wares copy their own default amounts, base game wares use the Xenon Start mod's amounts. The Overhaul ships need this: their only recipe is tagged `noplayerbuild`.
- Both `<gamestart>` elements lose `unlockpaintthemes="0"`.
- Still open: the capital transfer speed test (60 and 40 cargo drones stay in the unrestricted start), the "Duplicate or reserved" lines, crew.

## Xenon crew: what the droid mod shows (first look, 2026-12-07)
`z_kosh_droid_habitat` v002 by K.O.S.H., made for Star Wars Interworlds. Data only, no scripts. It is a complete, small example of a custom crew race:
- `libraries/races.xml`: a race with `tags="workforce"`.
- `libraries/characters.xml`: three characters (service, marine, pilot) with `<category tags="[crew, service, ..., recruitable]" faction="[..., faction.player]" race="droid"/>`, skills and an owner list.
- `libraries/charactergroups.xml`: groups `droid.service`, `droid.marine`, `droid.pilot`, each selecting one character macro.
- `libraries/character_macros.xml`: `class="npc"` macros on the base game skeleton `character_argon_male_01`, with head and torso models from the mod's own files (3 robot bodies, 1 head, own textures).
- A habitat module with `<workforce race="droid" capacity="1000"/>`.
- A names page for the race, and a patch of text page 10203 id 0 that lists the race for voices.
What ties it to Star Wars Interworlds: the factions `hoersh` and `commerceguild`, the icon `race_imperial`, `makerrace="imperial"`. The models themselves do not depend on that mod.
For us: the structure is exactly what our `nezxenon` race lacks (we have the race and a player macro, no crew characters, which is why crew cannot be hired). The models are K.O.S.H.'s work: use them through an optional dependency on the droid mod or with the author's permission, not by copying them into this repo.

## In-game results on v0.6.7 (2026-12-07, Robert, partial)
- SE-T (M class, no XS dock, no XS storage): "seems to be working fine". Repair drones and cargo drones move both ways between it and the CPU ship and between it and the H-EB. The two stripped connections stay out.
- It cannot take builder drones or defence drones. Cause not verified. My guess: builder drones are tied to builder-type ships, defence drones to the XS launch dock.
- The H-EB has no M dock, so the SE-T cannot dock there. Transfers ran by the H-EB's cargo drones one way and by dropping the cargo in space for pickup the other way (the vanilla fallbacks in `order.trade.wareexchange.ship`).
- Blueprints: M, B, P and a few others picked at random show every part. One gap: the Y bomber (Robert: "the Y (I think)") has three weapon slots and only the first offers a weapon.
  - Cause, read from the files: slots 2 and 3 take only `weapon_gen_s_xentorp` (slot and launcher share the tag `xentorp`; the LX's slot 5 is the same). We grant its blueprint, but v0.6.7 kept VRO's ware tags `equipment turret`. VRO tags every other weapon-slot item `weapon` and every turret-slot item `turret`, for example `weapon_spl_multilauncher` and `turret_spl_multilauncher`; the P's launcher `weapon_xen_light_launcher` is tagged `weapon` and does show up in its weapon slot. So the build menu most likely files this launcher under turrets. Fixed in v0.6.8 (tags `equipment weapon`), not yet confirmed in game.
  - Second gap found on the way: the launcher fires missiles tagged `hguided` (`missile_hornet` and four more in VRO), while the ships' default ammunition `missile_tomahawk` is tagged `htorpedo`. v0.6.8 grants `missile_hornet` in the unrestricted start.
- Robert's decisions after this test: the SE-T not carrying builder and defence drones is fine, leave it. The H-EB gets no more docking; cargo drones to and from the SE-T are already faster than two capitals trading.
- Not reported yet: Overhaul ships, SE-T at the M yard.

## Droid mod next to Reemergence, without Star Wars Interworlds (read 2026-12-07)
Robert's question: does enabling `z_kosh_droid_habitat` break anything in a Reemergence game? Static read of its 13 data files against Reemergence 1.88-hf8, the VRO files we have, Research, the Overhaul VRO patch, Xenon Start and this mod. Not yet run in game.
- Dependencies: its `content.xml` lists none, so it loads without Star Wars Interworlds. `save="0"`.
- Factions: it defines none and patches none.
- Its own ids (race `droid`; characters `service_droid`, `marine_droid`, `fighter_droid`; groups `droid.*`; macros `character_kosh_droid_*`, `hab_kosh_droid_macro`; component `hab_kosh_droids`; ware `module_kosh_droid_habitat`; text pages 756800 and 756801; material collection `kombrechar`): no hit in any of the mods above.
- Icons: one wildcard entry `module_*` on its own folder. Reemergence registers the same wildcard on its own folder, so the pattern is meant to stack.
- Habitat geometry: `assets\structures\production\prod_gen_hullparts_data`, a base game path. Character skeleton: base game `character_argon_male_01`. All textures and meshes it references are inside its own folder.
- Expected log errors, all from references that only exist in Star Wars Interworlds: factions `hoersh` and `commerceguild` (crew faction lists, crew owner lists, ware owners), faction `droid` on its npc macros, race `imperial` (`makerrace`) and icon `race_imperial`, text ids `{756800,700930}` and `{756700,705030}`, and a `<research>` block on its ware that names a macro as a ware. With no existing owner faction nobody sells its habitat blueprint.
- Shared ground it does touch: it replaces text page 10203, entry 0 (a metadata line; its npc macros use that page as voice page) with `[boron] [droid] male female basic`. Reemergence does not touch that page. The Boron DLC is loaded in Robert's game. Not known: what the 8.00 line says. If it differs from the Star Wars Interworlds version, that voice's metadata changes for the Boron.
- Side effect in every start: its three crew characters are tagged `recruitable` and list `faction.player`, so droid crew (race "Droid", names like D-1234-5678) may be offered to the player everywhere. Left in place for the first test as a control group (see v0.6.8).
- Assets: its `material_library.xml` carries the author's note that the robot textures come from a purchased model and are not for publishing, and Robert says the models come from yet another mod. Never copy them into this repo (it is public). Robert chose "in place" on 2026-12-07.

## v0.6.8 changes (2026-12-07, untested in game)
First cut of Xenon people: crew, workforce, housing. Everything follows a form read from a working mod (the droid mod or Reemergence); the values marked "my picks" are not from anywhere.
- `content.xml`: optional dependency `z_kosh_droid_habitat`. Our crew use its robot meshes, textures and materials in place. Without it our crew have no body.
- `libraries/races.xml`: race `nezxenon` gets `tags="workforce"` and its own names page 9905003 (designations like NEZ-4821, structure copied from the droid mod's names page).
- `libraries/character_macros.xml`: three `class="npc"` macros (service, pilot, marine), copied from the droid mod's shape, race `nezxenon`, no voice page (silent).
- `libraries/charactergroups.xml` (new): groups `nezxenon.service`, `.marine`, `.pilot`, `.manager`.
- `libraries/characters.xml` (new): 15 crew characters with `faction="[faction.player]" race="nezxenon"`, copied from the vanilla Argon crew entries (trader pilot, fighter pilots, managers, service crew and marines in the tiers rookie, regular, veteran, elite). Only `<owner exact="player"/>` is my pick.
- Housing: `hab_nez_xen_s/m/l_01_macro` (Protectyon Habitat Node S, M, L), habitation macros on the base game components `hab_arg_s/m/l_01`, the same way Reemergence builds its scaleplate habitats; hull and capacity are Reemergence's numbers (250, 500, 1000). Wares `module_nez_xen_hab_s/m/l_01`, with the recipes this mod already gives the Argon habitats on the Xenon method. No module icons yet (cosmetic).
- Upkeep: guarded `xenon` recipes on `workunit_busy` (60 energy cells, 8 ore, 8 silicon per 200 workers per 600 s) and `workunit_idle` (40, 5, 5), the way Reemergence feeds its yaki and scaleplate workforce. Amounts are my picks.
- Unrestricted start only: blueprints for the three Habitat Nodes. The story start gets nothing new.
- From the v0.6.7 test: `weapon_gen_s_xentorp` is tagged `equipment weapon` instead of `equipment turret`, and the unrestricted start grants `missile_hornet` (see the v0.6.7 results).
- Amended the same day after Robert uploaded the vanilla 8.00 `characters.xml`, `character_macros.xml`, `charactergroups.xml` and `character_components.xml` (see the next section): the crew characters are now a copy of the 15 vanilla Argon crew entries (tiers and skill ranges included), and the npc macros lost their `faction` attribute.
- Not known, to be answered by the first test:
  - How the game picks inside the pool of crew entries that list the player, and whether a player shipyard draws its crew from its own workforce. If it does, the Habitat Node decides who crews the ships and the start station (no habitat in its plan) offers nobody.
  - Whether `<owner exact="player"/>` is accepted. No vanilla entry names the player there.
  - Whether a race with no voice page and no faces causes UI errors.
- Not done: the player's own body (still the Argon marine), a voice, module icons, removing the droid mod's own crew, Xenon managers and ship traders as real station NPCs, anything in the story start.
- Test: unrestricted start with the droid mod enabled. (1) The log, for errors naming `nezxenon`, `nez_xen` or `kombre`. (2) Order a ship at the start station and open the crew step: are NEZ units or droids listed? (3) Build a Habitat Node S on the station: does it place, and does the workforce line show the race and ask for energy cells, ore and silicon? (4) Look at a crew member on a ship or the station: robot body or invisible?

## What the vanilla character files say (8.00, read 2026-12-07)
Files uploaded by Robert: `libraries/characters.xml` (139 entries), `character_macros.xml` (285 macros), `charactergroups.xml` (135 groups), `character_components.xml`.
- A crew entry: `<character id=".." group="argon.service"><category tags="[crew, service, regular, recruitable]" faction="[argon, antigone, scaleplate, hatikvah, alliance, buccaneers, faction.player]" race="argon"/><skills>..</skills><owner list="[argon, antigone]"/></character>`. Optional children: `<page exact="10101"/>` (voice page) and `<stock ref="'default_trader'"/>` (traders).
- The category faction list is where a character may be asked for. Every vanilla crew race ends that list with `faction.player`. Single values are written bare (`faction="argon"`).
- Owner lists name NPC factions only. No vanilla entry names the player there.
- Nothing in the file is per gamestart. So crew for the player comes from every race that lists `faction.player`, in every start; a library file cannot make Rogue crews Xenon only or keep Xenon crew out of other starts. That needs either engine behaviour we have not seen (for example crew drawn from the building station's workforce) or a script scoped to our starts.
- Tiers are separate entries: rookie (main skill 1 to 2), regular (2 to 4), veteran (6 to 9), elite (10 to 12, not `recruitable`), elite pilot tagged `[elitepilot]` only. The droid mod instead puts all four tier tags on one entry with skill 12.
- Vanilla npc macros: `<identification name="@random" race="argon" female="false"/>`, no faction. Only the 16 `class="player"` macros carry `faction="player"`. 5 macros carry a voice `page`.
- Vanilla Xenon "people": one entry `xenon_generic` on `character_xenon_generic_01_macro`, which is `class="computer"` on the component `character_computer_01`, `owner="xenon"`, `commable="false"`. No body. The group `xenon.generic` is commented out.
- Components available as skeletons: `character_argon_male_01`, `character_argon_female_01`, `character_teladi_01`, `character_split_male_01`, `character_split_female_01`, `character_paranid_01`, `character_boron_01`, the `character_player_*` set, `character_computer_01`, `character_khaak`.

## In-game results on v0.6.8 (2026-12-07, Robert, unrestricted start, log `nez_test 3.log` and save `save_001`)
- Loads without a crash with the droid mod enabled. The log has no error naming `nezxenon`, `nez_xen` or `kombre`. Droid mod noise as predicted: invalid factions `hoersh` and `commerceguild`, three loadouts that want SW Interworlds, one invalid research precursor.
- MD blueprint grants work: all 16 Overhaul wares are in the save's blueprint list. SX, PX, NX, both G and both I look complete in the build menu.
- Y: the torpedo launcher fix works ("Y seems good").
- Q: no engines offered, two empty weapon slots. The weapon slots are explained (the Overhaul's L laser is built as a medium weapon, see v0.6.9). The engines are NOT explained: the L engine's tags fit the slot and its blueprint is owned. The log reports `'ship_xen_l_destroyer_lc4_01' has ungrouped engine connection 'con_engine_l_engine_05'`: none of the Q hull's six engine connections is in a group, unlike vanilla capital hulls (the CPU hull has `group="group_engines"`). Suspect, not proven.
- One K "missing thrusters": the Overhaul's `ship_xen_xl_destroyer_01_b_macro` takes `large` thrusters but names an XL thruster in its preset.
- LX "no internal shield": VRO's LX hull has the slot (`con_ishield_01`, takes `ishield_xen_s_fighter_02_a`, which the start grants), but VRO's LX preset fits nothing there.
- SE-T: works as a freighter, but the build menu offers the mining drill in a weapon slot that our macro header claimed did not exist.
- Crew and pilots on the start ships are random races. Expected from the vanilla character file (nothing is per gamestart).
- CPU ship asks for Smart Chips and Missile Components although its build method is "global" (Xenon).
- Ordered ships never start building. Save, 26 minutes after the order: queue holds an SX and a Y; the station has 91236 energy cells, 3996 ore, 4045 silicon and 100 building drones it built itself; the station's build shortage list names engineparts, antimatterconverters, fieldcoils, shieldcomponents, advancedelectronics, turretcomponents, weaponcomponents, missilecomponents and smartchips. Robert had capped those wares, reasonably, because every recipe he could see was a Xenon one.
- Not ours: `GetNumBlueprints(): Failed to retrieve macro with name '934589ULL'` (a UI mod passing an object id as a macro name), 100k lines of "Player Owned Immortal".
- The Xenon job helper script lists the player's station (QXI-409) as shipyard 26 of 26 for the Xenon faction, with 0 ships ordered there. Watch it: NPC Xenon orders landing in the player's queue would be a problem.

## What 8.00 does with `noplayerbuild` on a recipe (worked out from the v0.6.8 save)
- Vanilla 8.00 `wares.xml` tags single recipes: `<production ... method="xenon" tags="noplayerbuild">`. 71 Xenon-method recipes carry it (18 thrusters, 17 base game missiles, flares, mines, satellites, probe, nav beacon, laser towers, drones, some Xenon shields, engines, turrets, weapons), and so do 38 `default` recipes: the only recipe of every base game Xenon ship and of most Xenon engines, shields, turrets and weapons. In 8.00 those Xenon wares sit on method `default` plus the tag; Research still "moves" them to `default`, which now changes nothing.
- A player-owned builder cannot use a tagged recipe. On the Xenon method it takes the untagged `xenon` recipe, else the untagged `default` one, else it has nothing. Evidence: the station built 100 building drones from energy cells, ore and silicon (we had cleared the tag on that recipe), while the two queued ships need thrusters, whose Xenon recipe was still tagged, and the station asked for Engine Parts and Antimatter Converters, which only the thrusters' standard recipe contains.
- The build menu does not warn. The ship is accepted, sits in the queue and never starts. Nothing is logged.
- Before v0.6.9, for a Rogue player: all 18 thrusters, flares, mines, satellites, probe, nav beacon and laser towers fell back to standard recipes; the N hull and the S laser, M laser and M mining laser had no usable recipe at all. So no ship could be built at a player yard without standard wares, and several not even with them.
- Correction, 2026-12-07 after the v0.7.0 test: the two ships stuck in the v0.6.8 queue were M ships, and M ships could only go to the Xenon M fabrication module, which cannot build anything (see "Why the Xenon S and M fabrication modules never build"). So that queue proves nothing about recipes. The station's `<build><resources><shortage>` list is also no proof: after v0.6.9 it still names the same eleven wares at 325 each, ore and silicon among them with thousands in stock, so it is not a per-order shortage. What still stands: the tag exists on those recipes in the vanilla file, and the building drones were built from Xenon wares once their recipe was untagged. That a tagged recipe is skipped for a player is my reading of the tag's name, not something measured. The first ship that did build (an XL missile destroyer) was started after v0.6.9 was installed, which fits the reading but does not prove it.
- How to check, without the game: merge the vanilla file with each mod's diff in load order (VRO, Reemergence, Research, Overhaul, its VRO patch, droid mod, ours), then resolve every blueprint ware of a start as "untagged xenon, else untagged default". Anything that does not end on energy cells, ore and silicon is a bug. Run it with and without the optional mods. The scripts live outside the repo (they read Robert's uploaded game files).

## v0.6.9 changes (2026-12-07, untested in game)
From the v0.6.8 test.
- `libraries/wares.xml`: every blueprint ware of both starts now resolves to a Xenon recipe a player may use, in all four combinations checked (story and unrestricted start, with all optional mods and with VRO and Reemergence only).
  - Tag cleared on the existing Xenon recipe of 48 wares, one guarded silent line each: 18 thrusters, flares, 17 base game missiles, 3 mines, 2 satellites, the resource probe, the nav beacon, 2 laser towers, 2 mining drones and VRO's Xenon defence drone.
  - New Xenon recipes, copies of the vanilla amounts: N hull (also the guarded `noplayerblueprint` drop and the player as owner, which until now only Research did), `weapon_xen_s_laser_01_mk1`, `weapon_xen_m_laser_01_mk1`, `weapon_xen_m_mining_01_mk1`.
  - Left alone: the tagged Xenon recipes of `module_arg_def_disc_01`, `module_arg_def_tube_01` and `module_gen_build_dockarea_m_01`. No start of ours grants those modules.
  - Expected to fix the stuck ship builds and, probably, the CPU ship's Smart Chips and Missile Components (its missile supply most likely prices base game missiles, whose Xenon recipe was tagged). The second is a guess until Robert looks.
- `md/nez_start_unrestricted.xml`: the `_b` twins of the G, K and I are no longer granted. Each twin is the same hull as its `_a` ship (same component, hull points, mass and drag); only the preset turret and shield fit differs, and all of those turrets stay available. This also removes the K with the thruster mismatch. Existing saves keep the blueprints they already have.
- New, a patch of an Overhaul file: `extensions/lc4hunter_xenon_overhaul/assets/props/WeaponSystems/standard/weapon_xen_l_laser_lc4_01_mk1.xml` changes the laser's connection tags from `component weapon medium standard` to `component weapon large standard`, so it fits the Q's two large weapon slots. The Q is the only ship that mounts it.
- SE-T macro: header comment corrected (the hull does have a weapon slot). Removing the slot needs our own copy of the vanilla hull `assets/units/size_m/ship_xen_m_miner_solid_01.xml`; asked Robert for the file.
- Not changed: the Q's engines (cause not known), the LX preset (a VRO choice; changing it would also change NPC LX ships).

## What the build menu offers on a ship (read from the 8.00 UI script, 2026-12-07)
Source: `menu_ship_configuration` and `helper` as shipped in Kuertee's UI Extensions on Robert's PC (plain Lua, the 8.00 menu with Kuertee's hooks).
- A ship whose macro carries a default loadout (`<loadouts><loadout id="default">`, engine call `HasDefaultLoadout2`) is offered ONLY the parts that loadout names (`menu.checkCompatibility` returns `menu.defaultLoadoutMacros[macro]`). The part must also fit the slot by tags. Owning a blueprint for anything else does nothing on that ship. Checked macros: the K, M, N, LX, Q and G have one, and so do our PE-TM and CPU ship; the H, the SE miner, our SE-T and our H-EB have none.
- A ship without a default loadout is offered every owned part that fits by tags, except Xenon and Kha'ak made parts on a hull of another maker race.
- That one rule explains three v0.6.8 findings: the LX internal shield slot with nothing to pick (preset does not name the part), the second K without thrusters (preset names a thruster the hull cannot take) and the Q's empty weapon slots (preset laser tagged for the wrong slot size).
- Capital ships (macro class `ship_l` or `ship_xl`) have no "Engines" entry, only "Engine Groups", filled from the hull's named groups (`C.GetUpgradeGroups`). Engines outside a group cannot be chosen at all. Engines merge per group (one engine type for the whole group); shields and turrets do not.
- Not read: what `HasDefaultLoadout2`'s second argument (`allowloadoutoverride`, passed as true) switches on.

## v0.7.0 changes (2026-12-07, untested in game)
From Robert's answers on the v0.6.8 test (Q: no engine entry at all; LX: internal slot shown, nothing offered) and the vanilla SE hull he uploaded. Numbered 0.7.0 because `content.xml` holds one integer shown as x.yy: there is no 0.6.10.
- SE-T: own hull component again, `assets/units/size_m/ship_xen_m_transport_se_01.xml` = the vanilla 8.00 `ship_xen_m_miner_solid_01.xml` with the component renamed, `con_weapon_01` (tags `medium mining weapon xenon`) removed and VRO's `con_ishield_01` written in (VRO adds it to the vanilla file by diff, which cannot reach a copy). 149 connections before and after. Registered in `index/components.xml`. The macro points at it and takes the base game's M freighter icon `ship_m_trade_01` instead of `ship_m_miner_01`. Cargo, drones as freight, pickup arm and the unwired drone bay are unchanged. Funny detail: the hull copy we deleted in v0.6.7 already lacked that slot, which is where the wrong "no weapon slot" comment came from.
- Q engines: new patch of an Overhaul file, `extensions/lc4hunter_xenon_overhaul/assets/units/size_l/ship_xen_l_destroyer_lc4_01.xml`. Each of the six engine connections is replaced by itself plus `group="group_engines"` (the group name the vanilla H hull uses for its six engines). The game logged `has ungrouped engine connection ... @Artists` for this hull on every load.
- LX internal shield: new patch of a VRO file, `extensions/vro/assets/units/size_s/macros/ship_xen_s_fighter_lx_macro.xml`, adds `ishield_xen_s_fighter_02_a_macro` on `../con_ishield_01` to the default loadout, as VRO's M fighter has it.
- Not changed: the Q has no internal shield slot although the Overhaul's VRO patch names one in its preset (`ishield_xen_l_destroyer_lc4_macro` on a connection the hull does not have). Nobody asked for it, and it would buff every NPC Q.
- To check in game: SE-T has no weapon entry and still docks, hauls and picks up drops; Q shows Engine Groups with six engines and builds with them; LX offers the internal shield; the log no longer names the Q's ungrouped engine; an older save with SE-T ships loads (a fitted drill is dropped).

## In-game results on v0.7.0 (2026-12-07, Robert, unrestricted start, log `nez_test.log` of 8:54 PM and save `save_001` of 9:02 PM)
- Confirmed: the Q has Engine Groups with its six engines, and the `ungrouped engine connection` line is gone from the log. LX and SE-T are fine.
- Q: the engine group carries no shield, which Robert finds odd. It is how the Overhaul's hull is made: its two L shield generators are ungrouped (ship-wide) and its M shields sit in the turret groups; there is no shield connection near the engines to put in the group. The vanilla H and the Overhaul's G do have shields in their engine groups. Not changed in v0.7.1.
- First ship ever built at the player yard: an XL missile destroyer (VRO, `ship_xen_xl_mdestroyer_01_a_macro`), started at game time 2969.8.
- Its captain shows as "Unknown" with no comm and no body. In the save it is `character_drone_generic_01_macro`, class `computer` (`drone_entity_generic` in the vanilla characters.xml). That is the pilot of every laser tower and distress beacon in the save (380 of them) and of nothing else. The destroyer's macro has `<people capacity="0" />`. Nothing failed to load: no log line names our characters, `kombre` or the droid meshes.
- Our NEZ characters do exist as people, with names: the three T scout pilots of the start fleet (NEZ-3138, NEZ-6812, NEZ-2331) and service crew on the PE-TM and the H-EB. Nobody has looked at one yet, so whether the droid bodies render is still open.
- S and M ships do not build: a T scout ordered at 3213.9 is still in the queue at 3979.7, while the XL bay built the destroyer. Cause in the next section.
- Still in the log, not ours or already known: `LookupKeyName ... "sel" is not recognized in lookup 'ComponentXML'`, 57 `order.deployobjectatposition` errors, voice errors for the player character (no voice page yet), Research's `builder/@supply` and `@equip` misses on the XL build module, the "Duplicate or reserved gamestart player property id" lines.

## Why the Xenon S and M fabrication modules never build (from the 9:02 PM save)
- A ship under construction is a real component in the save, `state="construction"`, docked on a docking bay inside a build module. Of the 114 ships in that state, 109 sit like that; the other five are Xenon M ships parked in a dock area's ship storage until a bay is free.
- Xenon S and M ships: 51 under construction, every one on a `dockingbay_arg_s_01` / `dockingbay_arg_m_01` of a `buildmodule_gen_ships_m_dockarea_01_macro` (the standard "S/M Ship Fabrication") on a Xenon shipyard. Xenon L and XL ships: on the `dockingbay_xen_lxl_inv_macro` of a `buildmodule_xen_ships_xl_macro`.
- `buildmodule_xen_ships_s_macro` and `buildmodule_xen_ships_m_macro`: the whole game holds exactly one of each, both on the player's station. They have build processors (6 and 3) and no docking bay, so a hull has nowhere to sit. The order is accepted, queued on the station and never started; nothing is logged.
- The vanilla ware file agrees: `module_xen_build_s_01` and `_m_01` are tagged `noplayerblueprint` with a `noplayerbuild` recipe, like the equally bay-less `module_gen_build_s_01` / `_m_01`, while `module_gen_build_dockarea_m_01` lists `xenon` as an owner and has a Xenon recipe.
- The other Xenon player mods agree too: Research's "Xenon Wharf" unlock grants `module_gen_build_dockarea_m_01` (its "Xenon Shipyard" unlock grants `module_xen_build_xl_01`), and the Xenon Start mod puts the same module in its start. Our blueprint lists, and Robert's station plan built from them, named the two dead modules instead.
- Not proven until a ship comes out of it: that a player order for a Xenon S or M ship builds in the standard bay. NPC Xenon yards do it all day.

## v0.7.1 changes (2026-12-07, untested in game)
From the v0.7.0 test.
- Both starts get the blueprint of the S/M Ship Fabrication, `module_gen_build_dockarea_m_01`: in the `<blueprints>` lists of `libraries/gamestarts.xml` and in the story start's research list (`md/nez_start_research.xml`).
- New `md/nez_blueprint_topup.xml`: two cues, one per start, that run on every load and on a new game and grant that blueprint. Without them a save made before v0.7.1 would never get it, because start lists only apply to a new game. Form copied from Research's `XenShipsResearch.xml` (root cue, `instantiate="true"`, `check_any` of `event_cue_signalled cue="md.Setup.Start"` and `event_game_loaded`, 1 ms delay, `add_blueprints`). Blueprints added to the starts in later versions go into these cues as well.
- `libraries/wares.xml`: the `noplayerbuild` tag is cleared on the module's existing Xenon recipe (6620 energy cells, 6952 ore, 4062 silicon), one guarded silent line as in v0.6.9.
- Not changed: the start station plan still carries the two dead Xenon modules and no working S/M bay. Placing a module in a plan needs its snap points, which I have not read; the plan gets replaced by one Robert saves in game once the bay is confirmed to work. The blueprints of the two dead modules stay for the same reason.
- Not changed: the "Unknown" captain. Nothing verified to change yet; what decides the captain of a ship built at a player yard is engine behaviour I have not seen. Open questions: is it the zero crew seats, or the yard having no workforce? Test: build a ship that has seats (an H has 16) and look at its captain.
- To check in game: after loading the old save the build menu of the station offers "S/M Ship Fabrication"; it costs energy cells, ore and silicon; once it stands, the queued T scout (or a new S or M order) builds. Then: what captain an H gets, and whether a NEZ pilot shows a robot in the comm window (call one of the three T scouts).

## In-game results on v0.7.1 (2026-12-07, Robert, save `save_001` of 10:40 PM and log of 9:28 PM)
- The Xenon people are real: a NEZ service crew member on the PE-TM, promoted to pilot, walks around as a droid, and the three T scout pilots show a droid in the comm window. So the droid mod's meshes load through our macros, on foot and in comm.
- The blueprint top-up cue worked: the old save got the S/M Ship Fabrication, Robert built it on the station and took the two dead Xenon modules off. His plan file and the save both show the same 13 modules. He reports a T built there; the 10:40 PM save does not hold it yet (it does hold an H, built at 6536.8).
- Recycling works on his station without the Recycle Module, as the mod's script says (the station counts as a shipyard). He will not add the module for now.
- An NPC Xenon Y is queued at the player's station for an ammo restock (`<build type="restock" faction="xenon" price="1071817">`). So NPC Xenon ships do use the player's yard as a supply stop. Watch: who pays, and whether it holds up the player's own orders.
- New in the log, once: `GetFactionData(): faction 'nezxenon' not found`, from a UI script that takes the race id for a faction id. Most likely the UPB mod's menu (it lists factions per race); not seen before that menu was used.
- Pilots, and why the earlier "Unknown" captain proves nothing: the mod "upb Player NPCs" (`ws_3203357616`) was active. It replaces the part of `aiscripts/build.shiptrader.xml` that creates the pilot of a built ship with its own pick (a random character macro of a faction set in its menu, searched first with the pilot tags, then without any tags). The destroyer's drone computer pilot and the H's OTAS pilot were both made under that mod. Robert switched it off.
- What the base game does there, read from the unchanged branch the UPB patch keeps (Egosoft's own lines): the pilot of a player ship built at a player yard is `create_control_entity ... <select faction="player" race="<the yard's workforce races>" tags="[aipilot, rookie]"/>`; if the yard has no workforce the race list is empty and any rookie pilot of the player's pool is taken; if no pilot of a workforce race exists, the race filter is dropped. Crew comes from `transfer_people`. So: no habitat on the yard = captains of any race; a NEZ Habitat with workforce = NEZ captains (our `fighter_nez_xenon_random_rookie` carries `aipilot` and `rookie`). Not seen in game yet.
- The three N fighters show "Unknown" pilots. In every save of this playthrough they carry `character_xenon_generic_01_macro`, the base game's Xenon computer pilot, because our gamestart asks for `<pilot race="xenon">`. Nothing switched in the saves; a computer pilot has no name.

## v0.7.2 changes (2026-12-07, untested in game)
Robert asked for a Xenon recipe on the Recycle Module so a Xenon station can carry it.
- The module comes from the mod "Recycle Ships and Stations" by iforgotmysocks (extension id `RecycleShipsAndStations`, folder `recycleshipsandstations`, packed). Ware `module_recyclemodule_01`, macro `recyclemodule_macro`, class `connectionmodule`. The mod defines a standard recipe (98 Claytronics, 196 Energy Cells, 359 Hull Parts) and a Terran one.
- `libraries/wares.xml`: one guarded silent line adds a Xenon recipe: 196 Energy Cells, 496 Ore, 290 Silicon, time 300. The numbers are the base game's own Xenon recipe for `module_arg_def_disc_01`, whose standard recipe is identical to the Recycle Module's.
- `content.xml`: optional dependency on `RecycleShipsAndStations`, load order only.
- Start station plan replaced by Robert's updated in-game plan (his `constructionplans.xml` of 9:33 PM, copied entry for entry): 13 modules, the Xenon S and M build modules gone, the S/M Ship Fabrication added as entry 13 (`connectionsnap004` on the second solar panel's `connectionsnap002`). The save of 10:40 PM shows the same station built.
- The blueprints of the two dead modules (`module_xen_build_s_01`, `module_xen_build_m_01`) are no longer granted by either start. Saves that have them keep them.
- Experiment, unrestricted start only: the three N fighters get `<pilot race="nezxenon">` instead of `race="xenon"`, to see whether a start ship can be given a NEZ pilot by race. Same attribute, other race id; skills unchanged.
- No blueprint grant: the mod unlocks the blueprint itself on game start and on load (its config `$unlockRecycleModuleBlueprint`, on by default), and it is in Robert's save.
- What recycling pays out, read from the mod's `md/recycleship.xml`, not seen in game: it adds up `ware.resources` of the hull and every fitted part, which I take to be each ware's standard recipe. Xenon hulls and Xenon engines, shields and weapons have Xenon wares there (energy cells, ore, silicon). The generic thrusters do not: their standard recipe is Antimatter Converters and Engine Parts, so a little of those will land in the station's storage.
- The same script lets any station recycle that is a wharf, a shipyard or carries the Recycle Module (`$station.iswharf or $station.isshipyard or $moduleExists`). Robert's station has ship build modules, so it may recycle already; the module is what a station without them needs.
- The same script can unlock blueprints of recycled ships and parts unless the ware is tagged `noplayerblueprint`. Worth a look for the story start, which has no unlock path for the mod ships yet.
- To check in game, new unrestricted run, UPB Player NPCs off: the list in "Test list for the clean run on v0.7.2" below.

## Test list for the clean run on v0.7.2 (new unrestricted start, "upb Player NPCs" disabled)
1. Start: the station has 13 modules with an S/M Ship Fabrication and no Xenon S or M build module. The three N fighters have named NEZ pilots (droid in comm) instead of "Unknown". The log has no new error naming `nez_` or `zzz_dag_xenon_rogue`.
2. Yard without a habitat: build one S ship (T), one M ship with seats (PE or B) and one XL or L ship (H). All three build. Note each captain: a person of any race is what the base game script predicts; "Unknown" would mean something else is still at work.
3. Yard with a NEZ Habitat Node: build the habitat, wait until it has workforce, build the same three ships. Prediction: NEZ captains, and the crew slider offers crew.
4. Build menu checks carried over from v0.7.0 on fresh hulls: Q has Engine Groups and takes the L laser; LX offers the internal shield; SE-T has no weapon entry and still docks, hauls and picks up; Y takes the torpedo launcher.
5. CPU ship: does it still ask for Smart Chips and Missile Components.
6. Recycling: recycle one ship at the station (no module needed), note what lands in storage; with the Recycle mod's blueprint, the Recycle Module is priced in energy cells, ore and silicon.
7. Watch items: NPC Xenon ships restocking at the player's yard (who pays, does it block the queue); the Xenon job helper listing the player station as a shipyard.

## In-game results on v0.7.2 (2026-12-08, Robert, new unrestricted start, "upb Player NPCs" off, save of 9:30 AM and its log)
Robert's notes, checked against the save and log.
- Start pilots: the three N fighters have NEZ pilots (the `<pilot race="nezxenon">` experiment works). Every start ship without a `<pilot>` element got a person of a random race; one T happened to draw a NEZ.
- Built at the yard, no habitat: the T got a NEZ captain, the PE a captain of another race. That is the base game's rule for a yard without workforce (any rookie pilot from the player's pool). "Unknown" did not come back, so the old "Unknown" captains were the UPB mod.
- Build menu: Q, LX, SE-T and Y look right to him.
- Recycling works without the module. The Recycle mod wrote both reports to the logbook, and they are in the save:
  - T: 104 Energy Cells, 43 Ore, 39 Silicon, 2 Antimatter Converters.
  - PE: 247 Energy Cells, 79 Ore, 79 Silicon, 288 Antimatter Converters, 174 Engine Parts, 74 Advanced Electronics, 78 Weapon Components, 61 Turret Components, 23 Field Coils, 23 Shield Components.
  - Why the standard wares: the mod pays out each part's STANDARD recipe (`$_ware.resources`), not the recipe it was built with. Xenon hulls, engines and shields have Xenon wares there. The generic thrusters, `weapon_xen_m_laser_02_mk1`, `weapon_xen_m_beam_01_mk1`, `turret_xen_m_gatling_01_mk1` / `_02_mk1` and flares have the standard wares there. Side effect worth keeping in mind: this is the only source of research wares a Xenon player has today (see the research costs below).
- CPU ship still asks for Smart Chips and Missile Components. Cause found, and it is not the CPU ship: see the next point.
- The Timelines blueprints (racers, Xperimental Shuttle, three Terran ships, the Sapporo with parts and missiles, Antigone station modules) are handed out by VRO, not by Timelines: `md/vroinstall.xml`, sub-cue `VRO_ishields_encyclopedia`, 10 seconds after game start, in every start. The CPU ship is a resupplier and stocks parts for every missile blueprint the player owns. All other missile blueprints have a Xenon recipe; the two Sapporo missiles (`missile_flagship_heavy_mk1`, `missile_flagship_light_mk1`) do not. The station's buy list shows the same thing for ship parts (Hull Parts, Engine Parts, Advanced Electronics and so on).
- Logbook broke at about 9:12 AM (game time 1984 s, eleven errors up to 2970 s). Not our mod. Clicking the Ventures tab of the logbook makes the menu call `OnlineGetVentureLogbook()`. Kuertee's UI Extensions replace that menu file (`menu_playerinfo.xpl`), the game refuses the call from a replaced file ("called from non-verified source"), the result is nil and the menu dies on a `sort` of nil. The logbook keeps the Ventures tab selected, so it fails on every later open until the UI is reloaded. Way out: `/reloadui` in chat or reload the save, and stay off that tab.
- HQ and research: the yard is not an HQ. `headquarters="true"` in the gamestart did nothing (no HQ flag on the station in the save, no log line). The research menu needs a real player HQ with its research module.
- The `_b` twins of the K, I and G are in the blueprint list again although no list grants them: adding an `_a` blueprint brings its twin along. Open question for Robert: do they show twice in the build menu.
- Seen again: an NPC Xenon ship in the yard's queue for an ammo restock (`type="restock"`, 1.48 M Cr). The player's H order sat in the same queue.
- Still logged for every `<property>` ship: "Duplicate or reserved gamestart player property id".
- Our five `cancel_cue` lines on `md.Terraforming` never took effect: in the save `Boso_Intro` is complete and `Wait_For_HQ_Warp` and `Boso_Call` are waiting. They were issued in the same instant as the game start. No harm so far (no HQ, so Boso stays quiet).

## v0.7.3 changes (2026-12-08, tested, see "In-game results on v0.7.3")
From Robert's notes on the clean run.
- Skill floors, both starts: every start ship has `<pilot race="nezxenon">` with skills. Skills run 0 to 15, three points to a star. Standard: piloting 6, morale 6 (two stars on the main skill). T scouts: 8 and 8, because the explore order he uses wants two stars. N fighters: 7 and 6 as before. CPU ship: all 15 as before, now of our race. The story start's N fighters move from `race="xenon"` (the nameless computer pilot) to our race too.
- Miners, both starts: the three SE miners start with empty holds. Their 500 Energy Cells each ride on the SE-T, which now carries 2000.
- Miners, unrestricted start: `commander="nezu_expedition_station"` on the miner group, so they start as the yard's subordinates. This is the form the game's own gamestart editor writes for a miner under a station (seen in an editor export inside the Xenon Start mod); the game picks the assignment. The stations moved to the top of `<property>` so the commander exists first, the order the editor writes.
- Timelines blueprints, unrestricted start: new sub-cue `NEZ_Unrestricted_No_Timelines_Blueprints` in `md/nez_start_unrestricted.xml`. Three seconds after game start it cancels VRO's `VRO_ishields_encyclopedia` (which is still waiting out its 10 second delay) and then adds VRO's internal shields to the encyclopedia itself, from a copy of VRO's list, so only the blueprint hand-out is lost. Not proven yet: that a cancel during the delay stops the cue. If it does not, the blueprints simply arrive as before.
- Sapporo missiles, every start: guarded silent Xenon recipes for `missile_flagship_heavy_mk1` and `missile_flagship_light_mk1` (2 Energy Cells, 2 Ore, 2 Silicon, time 3, VRO's own Xenon missile numbers). This is what stops the CPU ship asking for Smart Chips and Missile Components in a save that already holds the blueprints.
- Ventures station modules, every start: the eight modules in his blueprint list (`module_gen_conn_venturerbase_01` to `_03`, `module_gen_conn_venturercross_01`, `module_gen_conn_venturervertical_01` and `_02`, `module_gen_dock_m_venturer_01`, `module_gen_ventureplatform_cross_01`) get a Xenon recipe by the base game's module ratio (E Energy Cells, 2.53 E Ore, 1.48 E Silicon).
- HQ and research, unrestricted start: a real player HQ 60 km from the yard (`x=47000 z=60000`), in the exact form the game's own Custom Gamestart editor writes: station id `player_HQ_<number>`, macro `station_pla_headquarters_base_01_macro`, plan `x4ep1_playerheadquarters_with_dock`, and `<stories><story ref="story_hq_boso" state="1"/></stories>` in `<universe>`. Read from the editor's UI code (`customgame.xpl`: picking that story adds the HQ, and research can only be chosen with it) and from the Xenon Start export. Boso Ta comes with the HQ. Robert's "Completed Headquarters" mod replaces that plan, so the HQ will look the way that mod builds it.
- Yard, unrestricted start: base macro `station_gen_factory_base_01_macro` (what every ordinary player station uses, and what the editor gives every station that is not the HQ) in place of the HQ base macro; `headquarters="true"` removed.
- NEZ Teleportation, a research item of our own (`research_nez_teleportation`): 2000 Energy Cells, 1000 Ore, 500 Silicon (vanilla Teleportation is 100 Advanced Electronics and 2000 Energy Cells; about the same price tag, 147k Cr against 133k Cr at average prices). New script `md/nez_research.xml` makes it known in our two starts only and, when it finishes, completes the vanilla Teleportation with `add_research`. Vanilla research and its costs are untouched. Tier 1 of Robert's plan, see "Research tiers" below.
- Salvage, unrestricted start: a Xenon tug (SE-TG, `ship_xen_m_tug_se_01`), Xenon recipes for the base game's tow beam and Scrap Processor, and the NEZ Scrap Reclaimer (`module_nez_xen_prod_scrap_recycler_01`), our copy of the Scrap Recycler that makes Ore and Silicon. Four blueprints and one start tug in the unrestricted start. See "Salvage for the NEZ" below.
- Not changed: the story start keeps its station, has no HQ, has no salvage blueprints and still gets the Timelines blueprints. Those changes go there once the unrestricted start has proven them.

## Research tiers (Robert's call, 2026-12-08)
Asked how a Xenon should pay for research, Robert chose a hybrid: simple research is brute-forced with Xenon wares; the rest needs wares taken from feral Xenon or taken (or, on a friendlier path, traded) from the other races. The tiers are meant to carry the later story paths (military, economy, redemption in `NEZ_Story_Roadmap.md`). He is not set on the details beyond "some way to get at least teleportation", and he wants it done with research items of our own that only our starts see, so vanilla research stays as it is. One idea of his for later: research that needs Kha'ak kills (reverse-engineering their jump technology), which could double as kill credit with the other races.
What the game allows:
- Research items are wares in `libraries/wares.xml` (there is no `research.xml`). Each has exactly one recipe: the research menu reads one `resources` list per ware and there is no build method on research. Changing a vanilla item's cost therefore changes it in every start. Xenon Ships Research does that to `research_warp_hq_02`. We do not.
- Visibility is per save. The research menu lists an item only when its encyclopedia entry of type `researchables` is known (`menu_research.xpl`). In Robert's save of 2026-12-08 (no HQ) that list does not exist at all, so nothing is known by default, vanilla items included. Xenon Ships Research hides its own tree this way until the Xenon equipment research is done.
- Script actions, from the base game's `libraries/common.xsd` (8.00): `add_research ware=".."` ("Add research for the player"), `remove_research`, `add_encyclopedia_entry`, `remove_encyclopedia_entry`; event `event_player_research_unlocked`. There is no action that removes a blueprint.
- Research inputs must be wares a station can store. Solids are fine (the base game asks for Nividium). Inventory items cannot be research inputs.
- A research item tagged `missiononly` cannot be started; only a script completes it. That is the hook for "do something first" research: a kill count, a delivery, a story step.

| Tier | Research | Paid with | State |
|---|---|---|---|
| 1. Brute force | NEZ Teleportation, which completes vanilla Teleportation | Energy Cells, Ore, Silicon | v0.7.3 |
| 2. Feral Xenon | Teleportation range 1 (200 Advanced Electronics, 300 Antimatter Converters, 5000 Energy Cells) | What a recycled Xenon ship pays out: one PE gave 74 Advanced Electronics and 288 Antimatter Converters. Capture feral ships and recycle them, or recycle your own. | Works today through the Recycle mod, unchanged. A NEZ copy with its own cost or a kill gate is later work. |
| 3. Other races | Range 2 (300 Advanced Electronics, 7000 Energy Cells, 50 Nividium, 750 Plasma Conductors), range 3 (1500 Advanced Electronics, 25000 Energy Cells, 2500 Field Coils, 2000 Nividium, 7500 Superfluid Coolant), HQ warp 1 | Standard wares: stolen (boarding, piracy, recycling captured ships) or traded once someone tolerates you | Vanilla, unchanged |

Known rough edge: the vanilla Teleportation item stays in the tree of our starts next to ours. Finishing ours ticks both.

## Salvage for the NEZ (v0.7.3, untested in game)
Robert, 2026-12-08: the NEZ needs the vanilla salvage loop, dragging wrecks home and processing them into something this mod can use. He expected a kitbashed Xenon tug and copies of the scrap modules with Xenon recipes. He uploaded the vanilla files this is built from: the tug hull, the tow beam's macro and component, both module macros and the six `order.salvage.*` scripts.

How the vanilla loop works (all four wares are base game):
- A tug (`ship_gen_m_tugboat_01_a`, ship type `tug`, purpose `salvage`) with the tow beam (`turret_gen_m_scrapbeam_01_mk1`) tows a wreck or a scrap cube to a station with a Scrap Processor (`module_gen_proc_scrapworks`, class `processingmodule`). The wreck is sold there as raw scrap.
- The processor turns raw scrap into scrap metal (10 Energy Cells a piece). The Scrap Recycler (`module_gen_prod_scrap_recycler`, an ordinary production module) turns scrap metal and Energy Cells into Hull Parts or Claytronics by the method `recycling`.
- Every salvage order requires ship type `tug` or `compactor`; collecting also checks `cantowobjects`. The automatic order (`SalvageRoutine`) wants skill 40 and works over a range of the pilot's piloting skill, or the commander's manager skill, divided by 3. A tug under a station delivers to that station, which must have a Scrap Processor.
- The compactor (L ship of the pirate DLC, type `compactor`) breaks big wrecks into cubes with builder drones. Not part of this version.

Why the vanilla tug is no use to a NEZ yard: its engine and shield slots are tagged `standard`, the NEZ owns only Xenon engines and shields, and the build menu puts Xenon-made parts only on Xenon-made hulls.

What v0.7.3 adds:
- SE-TG salvage tug: a third ship on the SE hull, Xenon-made, type `tug`, purpose `salvage`, the vanilla tug's hold. Its hull is our SE-T hull under a third name with the turret slot retagged `turret medium mandatory ship_gen_m_tugboat_01 unhittable`, the exact tag set of the tow beam's connection and of the vanilla tug's three turret slots. So the slot takes the tow beam and nothing else, and the ship cannot be built without it. The beam is Argon-made; the build menu only keeps Xenon-made and Kha'ak-made parts off foreign hulls, so it may sit on a Xenon hull. Recipe and price are the SE-T's.
- Tow beam: Xenon recipe 75 Energy Cells, 10 Ore, 10 Silicon.
- Scrap Processor: Xenon recipe 366 Energy Cells, 926 Ore, 542 Silicon. The vanilla module is used as it is; it already runs on Energy Cells alone.
- NEZ Scrap Reclaimer: own macro on the vanilla recycler's component with `<production wares="ore silicon">`. Recipes by the method `recycling`, same inputs and time as vanilla Hull Parts: 3500 Energy Cells + 75 scrap metal give 800 Ore, or 300 Silicon, in 300 s (about 40k Cr a cycle; vanilla Hull Parts are 41.8k Cr). Module recipe 600 Energy Cells, 1518 Ore, 888 Silicon.
- Unrestricted start: the four blueprints (also handed to an existing save of that start on load) and one SE-TG next to the SE-T, pilot at 8 / 8.

Not known until it is seen in game:
- Whether the SE can tow at all from this slot. The beam sits on the roof facing aft under the SE's turret hatch; the vanilla tug has three beams at the stern and flanks and five engines against the SE's one. If it tows badly, the fallback is the vanilla tug hull under our name with Xenon engine and shield tags (the hull file is on hand).
- What sets `cantowobjects`: the beam, the ship type or both. This ship has both.
- Whether a station of a Xenon player buys raw scrap and stores scrap metal without further help (it needs solid storage).

Later: research wares out of scrap (the "taken from other races" research tier), a Xenon compactor, the same blueprints in the story start.

## Test list for v0.7.3 (NEW unrestricted game; items 6, 7, 11 and 12 also work on the 9:30 AM save)
1. Start pilots: every start ship has a NEZ pilot. The T scouts take the explore order that wants two stars; the others take the usual one star orders.
2. Miners: holds empty, listed under the yard as its subordinates, and mining without being told. If they show up as defenders or traders instead, say so: then the assignment needs a script.
3. Timelines blueprints: after the first 15 seconds, the build menu has no Sapporo, no racers, no Xperimental Shuttle. The encyclopedia still lists internal shields.
4. HQ: a second station 60 km "north" of the yard on the map, shown as the player HQ. The Research menu opens and offers Teleportation.
5. Yard: still 13 modules, still builds S, M and XL, still recycles.
6. CPU ship: no Smart Chips or Missile Components on its shopping list (on the old save too, after the next resupply check).
7. The eight Ventures modules are priced in Energy Cells, Ore and Silicon.
8. The Research menu lists "NEZ Teleportation" at 2000 Energy Cells, 1000 Ore and 500 Silicon, next to the vanilla Teleportation at its vanilla cost. The HQ takes delivery of the Ore and Silicon. When NEZ Teleportation finishes, the vanilla Teleportation shows as done within a second and you can teleport.
9. Log: no new error naming `nez_`, `zzz_dag_xenon_rogue`, `Vroinstall` or `player_HQ`.
10. Tug, towing: an "SE-TG Salvage Tug" sits next to the SE-T, with the tow beam fitted. Select it and right-click a wreck: a tow or collect order should be offered, and on that order it attaches a cable and drags the wreck. Note how fast it is with a wreck in tow and whether the cable looks sane.
11. Tug, building: the yard offers the SE-TG. Its turret slot offers the tow beam and nothing else, and the ship cannot be ordered without it. Cost in Energy Cells, Ore and Silicon only.
12. Modules: the build menu offers "Scrap Processor" and "NEZ Scrap Reclaimer", both priced in Energy Cells, Ore and Silicon. Build both on the yard (it needs solid storage).
13. Loop: with a Scrap Processor on the yard, tell the tug to deliver its wreck there, or assign it to the yard. Raw scrap arrives, turns into scrap metal, and the Reclaimer turns that into Ore and Silicon.

## In-game results on v0.7.3 (2026-12-09, Robert, new unrestricted start, log `nez_test 4.log` and save `MidSalvageTest`)
By the numbers of the test list above. "Save" means read from his save, not just reported.
1. Pilots: every start ship has a NEZ pilot. Confirmed. Not fixed by it: the crew of the PE-TM, SE-T, SE-TG and H-EB are random races, and both station managers are random (a Boron each in the save). The yard's ship trader shows as "Unknown": in the save it is `character_xenon_generic_01_macro`, class `computer`, the base game's nameless Xenon character (the same thing `<pilot race="xenon">` used to give). It works, the yard builds. Who picks a player station's ship trader is not known; an earlier save of the same yard had a human there.
2. Miners: empty holds and subordinates of the yard, confirmed. But they start on Defend. Save: the yard's `<subordinates>` lists group 1 = defence, group 2 = mining, group 3 = salvage; one miner sits in group 1 with the default order `ProtectStation`, the other two sit in group 2 with `MiningRoutine` (he moved them by hand; he mentioned one). So `commander=` in gamestarts.xml files a ship under the station's first group, which is Defend.
3. Timelines blueprints: gone. Save: 157 blueprints, none of the Sapporo, the racers, the Terran ships or the Antigone modules. The delayed cancel of VRO's cue is proven. Still there: the G, I and K each show twice. Save: `ship_xen_xl_destroyer_01_b`, `ship_xen_xl_carrier_01_b` and `ship_xen_xl_destroyer_gx_01_b` each sit directly behind their `_a` ware in the blueprint list, although nothing grants them.
4. HQ: there, dockable, with the commonwealth dock that belongs to the plan `x4ep1_playerheadquarters_with_dock`. The Research menu works and lists NEZ Teleportation; vanilla Teleportation is not listed. "Time Compression" shows as done: that is `research_seta`, which the base game completes because our start hands the player the SETA item (`inv_timewarp`). Save, completed research: the three from our `<research>` block plus `research_module_venture` and `research_seta`, both from the base game. The Diplomacy Network (`research_diplomacy_network`: 88 Advanced Composites, 35 Advanced Electronics, 450 Energy Cells) is made known by the base game shortly after the start; we do not touch it.
5. Yard: still builds. Ships built there still get pilots of random races (no habitat on the yard yet; he is adding an S Habitat Node to test the workforce theory). Recycling: in test.
6. CPU ship: no Smart Chips, no Missile Components. Confirmed.
7. Ventures modules: the build menu shows them as "temporarily unavailable". They are an online feature and his modded game has online features off, so our Xenon recipes for them do nothing for him. Left in, harmless.
8. Research cost: not tested yet. The HQ has no storage until he builds it. Save: NEZ Teleportation is queued at the HQ, state `waitingforresources`.
9. Log: after game start no error names `nez_`, `zzz_dag_xenon_rogue`, `Vroinstall`, `player_HQ`, research, scrap or the tug. At load the known "Duplicate or reserved gamestart player property id" lines appear, now also for `nezu_tug_alpha`.
10. Tug, towing: fitted right, takes the salvage assignment under the yard, tows a wreck at a usable speed. With no Scrap Processor on the yard its `SalvageRoutine` fails ("nowhere to drop"), as the base game script says it must. The beam looks intermittent; that is the base game's beam.
11. Tug, building: the builder outfits the SE-TG correctly.
12. and 13. Scrap modules and the full loop: confirmed later the same night (save `SecondTestSlot`, game time 5052 s, log `nez_test 5.log`). Both modules built on the yard; the tugs delivered their wrecks at once; the yard holds raw scrap and scrap metal and the NEZ Scrap Reclaimer is in a production cycle (`method="recycling"`, making Ore). The S Habitat Node is built and holds workforce of our race (`<workforce race="nezxenon" amount="14"/>`).

Later the same night, not ours: Field Coils and Shield Components appeared on the yard's build modules. Cause, read from the save: the player gained three blueprints between game time 3474 and 4675 s (two autosaves bracket it): `shield_par_m_standard_02_mk1` with its alias twin `shield_par_m_standard_01_mk1`, and `module_par_stor_container_s_01`. They come from the "BP" feature of DeadAir Scripts, which hands out a blueprint once the player's ships have scanned or discovered enough of a thing: its table `$DABPTracking` in the save shows the shield at 100 of 100, the storage module at 60 of 60, and `module_par_stor_container_m_01` at 20 of 60 on its way. His T scouts were touring Paranid space at the time. The Paranid M shield has only the standard recipe (20 Energy Cells, 3 Field Coils, 5 Shield Components), and a yard lists the resources of every part it has a blueprint for. Same mechanism as the Sapporo missiles in v0.7.2. Open question for Robert: switch that feature off in NEZ games, or give learned gear Xenon recipes.

Also seen in that log: the research mission for NEZ Teleportation asks for storage of 2000 container and 15000 solid volume at the HQ (`md.X4Ep1_Mentor_Subscriptions.RM_DeliverResources`). The HQ's Xenon storage module was still under construction in the save, so the cost test (item 8) is still open.

## v0.7.4 changes (2026-12-09, untested in game)
From the v0.7.3 run.
- Miners, unrestricted start: new cue `NEZ_Unrestricted_Miners_To_Mining` in `md/nez_start_unrestricted.xml`. Five seconds after game start every player-owned SE miner that has a commander gets the order `AssignCommander` for that same commander with `assignment.mining`. This is what the map menu itself does when you change a subordinate's assignment (8.00 UI script `menu_interactmenu`, `menu.orderAssignCommander`). The order form is the one the Xenon Warrior gamestart mod uses; `assignment.mining` is in the 8.00 schema. Not proven: which group the game picks when the order names an assignment and no group.
- G, I and K twins, every start where the Overhaul is loaded: three patches under `extensions/lc4hunter_xenon_overhaul/assets/units/size_xl/macros/` remove `alias="<the _a macro>"` from the Overhaul's three `_b` macros. The base game uses `alias` so that one blueprint covers a second macro (the two models of every M turret and M shield, story copies of ships); here it made every `_a` blueprint bring its twin. Our lines in `libraries/wares.xml` that made the twin wares player-buildable (tag, player owner, Xenon recipe) are removed, so those wares are the Overhaul's own again.
- Station managers, unrestricted start: `<manager race="nezxenon">` on the yard and the HQ. `race=` is the attribute that works on `<pilot>`, and the game's gamestart editor stores a manager race in the same person record as the skills (`customgame`, `menu.setStationManager`). The spelling is confirmed by the base game's `gamestarts.xsd` (uploaded 2026-12-09): `<pilot>` and `<manager>` are the same type, `gamestartperson`, with the attributes `name`, `faction`, `race` and `tags`. Not seen in game yet.
- Timelines blueprints, story start: `md/nez_start_init.xml` gets `NEZ_Story_No_Timelines_Blueprints`, a script copy of the cue the unrestricted start has had since v0.7.3 and that the run above proved.
- Added later on 2026-12-09, after Robert uploaded `libraries/people.xml`, `people.xsd`, `gamestarts.xml`, `gamestarts.xsd` and `aiscripts/order.assign.commander.xml` from the base game:
  - Crew of the start ships, unrestricted start: new `libraries/people.xml` with two crew sets of our race, `player_nez_xenon_veteran_freighter_crew` and `player_nez_xenon_veteran_military_crew`. They are copies of the base game's `player_argon_veteran_*_crew` sets with `<select race="nezxenon" tags="[service, veteran]"/>` (and marine) in place of `faction="argon"`. Every `<people fillpercent="100"/>` of that start now names one: the combat set on the PE-TM, D and N, the work set on miners, transport, tug, scouts and builder. `<people people=".." fillpercent=".."/>` is the schema's own form (`gamestartpeople`). Both sets validate against `people.xsd`. The sets are `playeronly`, like the vanilla player sets, so the Custom Gamestart editor lists them in its crew drop-down in every start; nothing else reads them. The CPU ship has no `<people>` line and keeps none. The story start keeps its random crews until this is seen to work.
  - Miners cue: the order now also passes `subordinategroup` 2 and `setgroupassignment` true. The order script shows why: with an assignment and no group it calls `set_object_commander` with the assignment alone, and its own comment says the engine then looks for an existing group with that assignment, which a new game does not have. With group and flag it first sets the group's assignment and then files the ship under that group id. That is the map menu's path, and the one Robert took by hand. The schema also settles the other question: a gamestart ship has `id`, `create`, `count`, `commander`, `macro` and `name`, and no assignment field, so a script is the only way.
  - Recycle Ships and Stations, unrestricted start: new cue `NEZ_Unrestricted_Recycle_No_Blueprints` switches off that mod's blueprint research (Robert, 2026-12-09: a claimed commonwealth ship fed to the yard would bring commonwealth blueprints, and with them commonwealth wares on the yard's list). The mod has no switch for it. Its progress per recycled part is `amount * ($chanceIncrease of the part's class + $blueprintResearchBonusPercentage)`, and that progress is also the chance of the unlock roll; the cue sets every `$chanceIncrease` in the mod's `$options` table and the bonus to 0, on a new game and on every load. Where the table lives is read from his save (cue `Main` of script `RecycleShip`); changing it through a local name is the mod's own pattern. The material payout is untouched. Limit: progress collected before the cue first ran keeps its chance (his save has none).
  - DeadAir Scripts blueprints: not ours to switch. Robert's preset mod (DAG Mod Defaults) turned the feature on; its v1.12 no longer does, in any start. In a running save he switches it off in DeadAir's menu. Blueprints already handed out stay.
  - Schema check of `gamestarts.xml`, new and worth knowing: with the children put in the schema's order, what is left are the race names (the schema lists vanilla races only; `nezxenon` on `<pilot>` works in game), `id=` on the PLAYER's ship (the schema allows `id` on property ships and stations only; our N fighters name that id as their commander), and `headquarters="true"` on the story start's station (no such attribute). Not touched in this version. Candidates for the "Duplicate or reserved gamestart player property id" lines, which name every property SHIP id of both starts and no station id.
- Added on 2026-12-09, second round (Robert: park the blueprint plan; "a script that runs every so often looking for commonwealth stuff gumming up my storage and converts it for me"):
  - New `md/nez_ware_digest.xml`, cue `NEZ_Digest_Tick`, unrestricted start only. Every 10 minutes, on every player station with a working NEZ Scrap Reclaimer, each container ware with the tags `container` and `economy` that is not Energy Cells and not a production resource, product or supply resource of that station is removed, and 10 percent of its average value comes back as Ore and Silicon in equal numbers. A logbook line (Upkeep) lists what was eaten and what came back. Solids and liquids are never touched.
  - The switch is the module: a station without a NEZ Scrap Reclaimer is never touched. Being a trade ware does not protect a ware, because the junk IS a trade ware: the Recycle mod adds every payout ware as a trade ware with buying and selling off on a station that has its Recycle Module (`md/recycleship.xml`, `Helper_ApplyResourcesToStation`), and without that module it does not pay the ware out at all. MD has no property for "buying or selling is on".
  - Held back: what open research still needs. Open = queued at the HQ, plus Diplomacy Network while it is not done (88 Advanced Composites, 35 Advanced Electronics). At the HQ the full need is kept, elsewhere what the HQ still lacks.
  - Why 10 percent: on the wares list merged in Robert's load order (below) a recycled Xenon part pays up to 95 percent of its default recipe, and those default recipes are worth about 6 to 10 times the part's Xenon recipe at his prices (DeadAir Eco, VRO). Break-even rates for build, recycle, convert: `weapon_xen_m_laser_02_mk1` and `weapon_xen_m_mining_02_mk1` 10.0 percent, thrusters 11.7, most Xenon shields, engines and turrets near 14.5. Above that the loop makes Ore from nothing. The Recycle mod pays recycled STATIONS in money, so modules are not part of this.
  - Worked example, one recycled PE-TM by Robert's logbook report of 2026-12-08 (288 Antimatter Converters, 174 Engine Parts, 74 Advanced Electronics, 78 Weapon Components, 61 Turret Components, 23 Field Coils, 23 Shield Components) at the merged prices: 35 Advanced Electronics are kept for Diplomacy Network, the rest is worth 247,902 Cr, 10 percent of that is 24,790 Cr, one Ore plus one Silicon is 150 Cr: 165 Ore and 165 Silicon, 40 Cr carried over.
  - Nothing is lost to full storage: what a station is still owed is kept per station (`global.$nez_digest_owed`) and paid on a later run.
  - Unproven from files, in the file's header too: that a shipyard's `resources` lists what its build modules want (a NEZ game needs nothing but Energy Cells, Ore, Silicon and, for one weapon, Nividium: all 225 Xenon-method recipes in the merged list were checked), that the HQ's `research` lists an item that waits for wares, that `add_cargo` stops at the storage limit, and that a non-Xenon workforce's food counts as a station resource.
  - Text: the Reclaimer's description says so (id 261), logbook texts 280 to 282.
- Not changed, and why:
  - The ship trader. Cosmetic, and I do not know which script or engine rule picks it.
  - Diplomacy Network. A NEZ copy on Xenon wares is the same recipe as NEZ Teleportation; it waits until that one has been seen to finish in game, and on whether Robert wants diplomacy for a Xenon at all.
  - The Ventures module recipes (moot for him, harmless).

## Test list for v0.7.4 (NEW unrestricted game)
1. Miners: listed under the yard on Mine, not Defend, and mining without being told.
2. Build menu at the yard: one G, one I, one K.
3. The managers of the yard and of the HQ are NEZ.
4. Still true: no Timelines ships in the build menu, the yard builds S, M and XL, the Research menu lists NEZ Teleportation.
5. Log: no new error naming `nez_`, `zzz_dag_xenon_rogue` or one of the three `_b_macro` files.
6. Optional, story start: no Sapporo and no racers in the build menu after the first 15 seconds.
7. Crews: open the crew list of the PE-TM, a miner, the transport, the tug and the builder. All NEZ, none of another race. A ship with NO crew at all means the crew set found no character; tell me.
8. Recycling: recycle a ship carrying a part you have no blueprint for (a claimed commonwealth ship is the real test). The logbook report lists materials and no new blueprint.
9. DeadAir blueprints: install DAG Mod Defaults v1.12 first. The logbook line reads "Mod defaults applied: 85 settings" and "4 features started", and DeadAir's Blueprints menu shows the feature disabled.
10. Carried over from v0.7.3: the research cost (item 8 there; the HQ needs storage for 15000 solid and 2000 container volume first), and who captains a built ship now that the yard has a Habitat Node with workforce.
11. Ware digest (works on a running unrestricted save too): have commonwealth wares on the yard (recycle a ship, or move loot in), make sure the yard's NEZ Scrap Reclaimer is built, wait up to 10 minutes. The wares are gone, Ore and Silicon went up, and the logbook (Upkeep) has a line "NEZ Scrap Reclaimer: foreign wares digested" with the list. With Diplomacy Network not researched, 35 Advanced Electronics and 88 Advanced Composites stay (less what the HQ already holds).
12. Ware digest, must NOT happen: Energy Cells, Ore, Silicon, Scrap Metal, Raw Scrap untouched; a station without a Reclaimer untouched; no log error naming `NEZ_Ware_Digest`. If nothing is eaten at all, send the log: the line starts with "NEZ digest:" when it ran.

## In-game results on v0.7.4 (2026-12-09, Robert, the running unrestricted save; log `nez_test.log` and save `save_003` of 4:51 PM)
- Built ships and crew: a ship built at the yard with the NEZ Habitat Node in place gets a NEZ crew. The station still reports "0 crew available" in red letters; Robert's guess is the workforce, about 100 at the time against the roughly 2,500 the station wants (our Reclaimer alone can employ 1,250, the value of the base game module it copies). Open: where exactly that red line is shown and whether it matters, since the crew arrives anyway.
- Ware digest: Robert saw no sign of it in game. Read from the save's script state: the cue ran every 10 minutes for the hour he played, found the yard's Reclaimer, skipped the HQ, listed the yard's cargo (Energy Cells, Scrap Metal, Silicon, Ore: no commonwealth ware at all) and built the research hold correctly (88 Advanced Composites, 35 Advanced Electronics, 450 Energy Cells from Diplomacy Network). Nothing to eat, so it said nothing, as written. No ship was recycled in that session. No error in the log names the script.
- So proven: the cue runs on a save that predates it; `find_station`, `find_object_component`, `cargo.list`, `ware.research.resources.table`, `player.headquarters` behave as the reference file says. Still unproven: eating and paying.
- Seen in the save: `averageprice / 1Cr` is stored as type money (value 50 for Ore, 100 for Silicon).

## v0.7.5 changes (2026-12-09, untested in game)
- Ware digest speaks up. Once per station, when a working Reclaimer is first found on it: a ticker line and a logbook entry "NEZ Scrap Reclaimer online". Each time it eats: a ticker line with the Ore and Silicon stored, next to the logbook entry it already wrote. With nothing to eat it stays silent in game; the debug log gets one line per run ("NEZ digest tick: N station(s) with a working Reclaimer, M had something to eat").
- Ware digest arithmetic: the three price reads are cast to plain integers before use, and paying is skipped if the price of Ore plus Silicon were ever zero. The stations already announced are kept in a table of their own (`global.$nez_digest_online`).
- Texts 283 to 286. Version marker and `content.xml`: 0.7.5 (75).

## Test list for v0.7.5 (add to the v0.7.4 list; a running unrestricted save works for these)
1. Within 10 minutes of loading: ticker line and logbook entry (Upkeep) "NEZ Scrap Reclaimer online" for the yard. Once, never again for that station.
2. Build the Recycle mod's Recycle Module on the yard first (see the note below), then recycle a ship there (a PE-TM is a good one) and wait up to 10 minutes: ticker line "... digested foreign wares", logbook entry with the list, the commonwealth wares gone, Ore and Silicon up. With Diplomacy Network not researched, 35 Advanced Electronics stay.
3. If item 2 shows nothing: send the log. The lines to look for start with "NEZ digest".

Note on where the junk comes from (found 2026-12-09 while reading the save): the yard in Robert's save has NO Recycle Module; it recycles because it is a shipyard. The Recycle mod then pays out only wares the station already has a storage target for (`md/recycleship.xml`, `Helper_ApplyResourcesToStation`): on a clean NEZ yard that is Energy Cells, Ore and Silicon, and every commonwealth ware of the payout is dropped without a word and without a line in the report. Only with the Recycle Module does the mod add those wares as trade wares and store them. The report of 2026-12-08 listed Antimatter Converters and the rest because the yard still wanted such wares then (the Timelines blueprints). So: no Recycle Module, no junk and nothing for the digest to do; Recycle Module plus Reclaimer, and the commonwealth half of every stripped ship comes back as Ore and Silicon. Loot moved into the yard by hand is eaten either way.

## In-game results on v0.7.5 (2026-12-10, Robert, NEW unrestricted game; save slot 1 and `nez_test.log`)
Confirmed by Robert in game:
- Miners start on Mine (save: yard group 2 = mining, all three on MiningRoutine). The v0.7.4 cue works.
- K, I and G are listed once each in the build menu.
- The managers of the yard and the HQ are NEZ.
- Every start ship has a NEZ pilot.
- Ships built with the NEZ habitat operational get NEZ pilots and NEZ crew, as long as the station has enough workforce. The red "not enough crew" warning still shows when crew is added to a ship order and does not stop the crew from arriving. Cosmetic.
- NEZ Teleportation, on an earlier save: researched, and teleporting works in-system. The vanilla Teleportation entry never showed up as completed, and nothing was missing for it.

Not right yet:
- Start crews. PE-TM and miners: NEZ only. SE-T: four random rookies, no NEZ. SE-TG: four random rookies, one of them NEZ by luck. H-EB: 28 NEZ veterans and four random rookies (two droids of the droid mod, an OTAS, a Yaki). Cause, read from the save and `gamestarts.xml`: those three ships carry `<crew role="service" exact="4"/>` in their loadout. The game seats the loadout crew first, from every race the player may hire, at rookie skills, and the crew set only gets the seats left: none on the two four-seat hulls, 28 of 32 on the H-EB (the set's 25 service fit, its 6 marines were cut to 3). The miners (`exact="0"`) and the PE-TM got crew from the set only. Fixed in v0.7.6.
- One of the two D carries a single Terran rookie marine. The D has no loadout crew line and, by Reemergence's macro, no crew seat. Not explained. Watch whether it is there in the first minute of a new game.
- Ship trader of the yard: still "Unknown", and it cannot be transferred or fired. See the section on it below.
- The four modules Robert adds by hand in every new game (NEZ Scrap Reclaimer, Scrap Processor, Recycle Module, L habitat) were not in the start plan. In the start since v0.7.6.
- Ware digest: nothing in game. The debug log has its three runs ("0 station(s) with a working Reclaimer"): no Reclaimer was built yet, and with none it said nothing. Says hello since v0.7.6.
- Logbook menu broke again, at game time 1174 s: `OnlineGetVentureLogbook() called from non-verified source 'ui/addons/ego_detailmonitor/menu_playerinfo.xpl'`, then `extension_multiversemap.lua:2540: bad argument #1 to 'sort'`, three clicks. The same bug as on 2026-12-08: Kuertee UI Extensions replaces that menu file, and the Ventures tab of the logbook calls a function the game refuses from a replaced file. Not this mod. Way out: `/reloadui` in chat, and stay off the Ventures tab.
- Diplomacy Network is still offered with commonwealth resources. Decided by Robert the same day: it stays as the base game has it (88 Advanced Composites, 35 Advanced Electronics, 450 Energy Cells). A Xenon pays for it with wares stripped from other races' ships; the ware digest keeps exactly those amounts back while the research is not done. No NEZ copy and no hiding.
- Also seen in the save, not asked about: the yard's build storage has its own manager, a random human (a Terran in this save). `<manager race=..>` on the station does not reach it.

Not ours in the log: the "Duplicate or reserved gamestart player property id" lines (ours, known, harmless so far), `Property lookup failed: ware.engine_xen_xl_mothership_01_allround_01_mk1` (not referenced anywhere in this mod), a missing `kuertee_menu_map` Lua module of Kuertee UI Extensions.

## The yard's ship trader "Unknown" (read 2026-12-10, not fixed)
- In the save the yard's ship trader is a component of class `computer` with the macro `character_xenon_generic_01_macro`, post `shiptrader`, sitting next to the station's Defence and Engineering computers. That macro has no name, so the UI prints "Unknown". The manager next to it is a real NEZ person.
- No script creates it. The base game's `md/npc_shiptrader.xml`, `npc_instantiation.xml`, `npc_management.xml`, `finalisestations.xml` and `setup.xml` (read from Robert's unpacked 8.00hf4) only handle a ship trader that already exists: conversation, placing it in a room. So the engine makes it, and `gamestarts.xsd` has no field for it (there is `<manager>`, nothing for the trader).
- The base game's `characters.xml` gives the tag `shiptrader` to: one generic computer of race `drone` ("Ship Trader Computer", the one the CPU ship has), the trader characters of the Argon, Teladi, Paranid and Split (their faction lists include the player), and `xenon_generic` (race `xenon`, faction `xenon`). Our race `nezxenon` has no character with that tag.
- The yard has had the Xenon one in every new game, never a human, so the pick is not random over the player's pool. My reading, NOT proven: the engine asks for the race of the build module or of the station's modules (Xenon), finds no player character of that race with the tag, and falls back to the Xenon computer.
- Not being able to transfer or fire a ship trader is how the post works; there is no order for it in the scripts read.
- Options, none built: (a) a character of race `xenon` with the tag `shiptrader`, the player as faction and the NEZ body: cheap, but it is global, and if the engine ignores the faction it could also turn up as the ship trader of NPC Xenon wharfs; (b) a NEZ copy of the XL fabrication module with our own maker race: larger, and only helps if the module's race is what the engine reads; (c) swap the entity by script at game start (`create_control_entity` on the post): needs the base game's `aiscripts/build.shiptrader.xml` read first, because the trader runs the builds. It is cosmetic: the "Unknown" trader builds ships.

## v0.7.6 changes (2026-12-10, untested in game)
Unrestricted start only.
- SE-T and SE-TG start as the yard's trader and salvager (Robert: "Set them up on the save the way I'd like them"). Both get `commander="nezu_expedition_station"`; two new cues, `NEZ_Unrestricted_Tug_To_Salvage` (7 s) and `NEZ_Unrestricted_Freighter_To_Trade` (9 s), give them the order AssignCommander with group 3 / salvage and group 1 / trade, the form that is proven for the miners (group 2 / mining at 5 s). The SE-T goes last because its order turns group 1, where every `commander=` ship starts, into the trade group. End state as in his save: group 1 trade (SE-T), 2 mining (miners), 3 salvage (SE-TG). The default orders come from the station, as they did when he assigned the ships by hand.
- Stray crew: loadout crew of the SE-T, SE-TG and H-EB set to 0, so only the NEZ crew set seats people. SE-T and SE-TG use a new service-only set, `player_nez_xenon_veteran_service_crew` (text 272), because the 40 / 10 sets seem to round each role down and would leave one of four seats empty. H-EB keeps the freighter set.
- Start yard: new plan `nez_xenon_salvage_yard` = the 13 modules of `nez_xenon_test_station` plus NEZ Scrap Reclaimer, Scrap Processor, Recycle Module and the L habitat, positions from his plan "XenonTestStation" as saved 2026-12-10 (its first 13 entries match ours, checked by script). The story start keeps the 13-module plan.
- OPEN RISK: the Recycle Module's macro belongs to the optional mod Recycle Ships and Stations. Without that mod the plan names a macro that does not exist, and what the game does then is not known. Robert always runs it. See the comment in `libraries/constructionplans.xml`.
- Consequence: the Reclaimer is on the yard from the first second, so the ware digest is switched on there from the start. The start cargo (Energy Cells, Ore, Silicon, drones) holds nothing it eats.
- Ware digest says hello: cue `NEZ_Digest_Hello`, once per save, when the game is at least 30 seconds old (within 10 seconds of loading an older save): logbook entry (Upkeep) and ticker line "NEZ ware digest running", with "no NEZ Scrap Reclaimer found" or the number of stations that have one. Texts 287 to 291.
- Version marker and `content.xml`: 0.7.6 (76).

## Test list for v0.7.6 (NEW unrestricted game)
1. Yard subordinates in the first minute: SE-T under Trade, SE-TG under Salvage, the three miners under Mine. Nothing left on Defend.
2. Crew lists: SE-T and SE-TG four NEZ each, H-EB all NEZ (31 of 32 is expected), nobody of another race. Check the two D as well: is the Terran marine there right at the start?
3. The yard stands with 17 modules: Reclaimer, Scrap Processor, Recycle Module and the L habitat are there without building anything.
4. Within the first minute: ticker and logbook (Upkeep) "NEZ ware digest running. Stations with a NEZ Scrap Reclaimer: 1." The entry "NEZ Scrap Reclaimer online" for the yard may come at second 0 (it may only be in the logbook) or with the next run.
5. Now the digest can finally eat: recycle a ship at the yard (it has the Recycle Module from the start) and wait up to 10 minutes. Ticker "... digested foreign wares", logbook entry with the list, the commonwealth wares gone, Ore and Silicon up; 35 Advanced Electronics stay while Diplomacy Network is not researched.
6. On the old save (slot 1), without a new game: within 10 seconds of loading, the logbook says "NEZ ware digest running" with either no Reclaimer found or 1.
7. If the SE-T or SE-TG sits on Defend: the log has a line "cannot use specified assignment" from the order; send it.

## Foreign blueprints and commonwealth wares (proposal, 2026-12-09, NOT decided)
STATUS: PARKED by Robert on 2026-12-09. His words: park it at "don't randomly make them show up"; his worry is not the wares but the ship order screen turning into "a menagerie of every ship/component I've ever seen" when every stripped ship leaves blueprints behind. To be revisited when the non-violent side of the NEZ is planned, probably as a mix of vanilla hacking, DeadAir's scanning, Recycle and a NEZ hack of our own. Any future version must therefore also answer "what does the build menu look like afterwards". What he asked for in its place is below ("Converting commonwealth wares").

Robert, 2026-12-09: he wants (1) the two blueprint features off for now, (2) a long-term, Xenon-like way to "hack" blueprints when he does want them, (3) a long-term answer for commonwealth wares once he trades or does diplomacy with the factions.

The root of the trouble is one thing: a yard lists the resources of every blueprint the player owns, by the Xenon method where the part has a Xenon recipe and by the standard one where it has none. A foreign part without a Xenon recipe is what puts Field Coils on a Xenon yard. The blueprint is not the problem; the missing recipe is.

Proposal for (2), in two layers:
- Layer 1, recipes by rule: give every ship, part and module that has no Xenon recipe one, by the base game's own arithmetic. Measured on the base game's `wares.xml`: all 19 Xenon parts cost raw inputs worth 20.8 percent of their average price, all 12 Xenon ships 20.0 percent, the 7 Xenon modules 100 percent (energy cells, ore and silicon at average prices; parts and ships split the non-energy part evenly between ore and silicon, modules use ore 2.53 and silicon 1.48 per energy cell). Example: Paranid M Shield Mk1, 13,350 Cr, 20 energy cells in its standard recipe, becomes 20 energy cells, 14 ore and 14 silicon. A script writes the guarded lines; the base game alone has 241 parts, 144 ships and 177 modules to cover, the DLCs and VRO add more. A surcharge for foreign tech is one number in that script. Global like our other Xenon recipes: it only matters on the Xenon build method. It needs the DLC `wares.xml` files, which are not in the cloud copy.
- Layer 2, how a blueprint is earned. With layer 1 in place the two features that are now switched off become harmless, and both already are "hacks": Recycle Ships and Stations researches a blueprint by taking a captured ship apart at the yard (dissection), DeadAir Scripts by scanning. Cheapest first step: take our off-switch for the Recycle research out again in the NEZ starts. Later, for things no wreck can teach (station modules, story tech): NEZ research items like NEZ Teleportation, paid in Scrap Metal from the salvage loop, with a done cue that hands out the blueprints. Gating those on kills or on a captured sample is possible (the events exist in the schema; parameters not read yet).

Proposal for (3), a rule of thumb more than a feature:
- What the NEZ builds for itself (ships, parts, modules, research) never needs a ware it cannot make. Layer 1 covers ships, parts and modules; research gets NEZ copies as it comes up (Diplomacy Network is the next candidate).
- Commonwealth wares are trade goods. They belong on a trade station with container storage, bought and sold like any player does, and not on the yard. That needs nothing new once relations allow trade.
- Later, if he wants to sell to the factions and not only buy: a NEZ fabricator, a production module in the pattern of the NEZ Scrap Reclaimer that makes a few chosen commonwealth wares from ore, silicon and energy cells. Same global footprint as the Reclaimer's recipes: one more production method on those wares, used only by our module.

Open, his call: whether layer 1 goes ahead and with what surcharge; which unlock he wants first; whether the fabricator is wanted at all.

## Converting commonwealth wares: the script now, module options later (2026-12-09)
Robert wants a module that turns commonwealth wares he ends up with into their base materials, and a script as the short-term answer. He has seen Nexus modules with many recipes in one module and names their weak spot himself: they cycle through the recipes and hang on the first input they do not have.

What can be said from the files:
- A production module makes exactly what its macro lists: `<production wares="..."><queue><item ware= method=/>...</queue></production>`. The one base game module with two queue items, the Scrap Recycler, feeds both from the same input, so the base game never shows what a queue does when ONE item lacks its input. That is engine behaviour and not in any XML or script. Robert's own observation (the module waits on the missing input) is the best evidence there is; plan as if the queue blocks.
- A recipe belongs to the PRODUCT ware. "Hull Parts to Ore" and "Claytronics to Ore" would be two more production methods on Ore, and so on for every input: about 50 commonwealth container wares (52 in his list, DeadAir's three included) times two products. Every one of them shows in the encyclopedia entry of Ore and Silicon in every start.

Options:
- A, what v0.7.4 has: the script does the work, the NEZ Scrap Reclaimer is the switch. Cannot hang, no new assets. Instant and free, and the rate is a number in a script.
- B, a switch module of its own ("NEZ Digester": own macro on a base game component, own ware, blueprint in the start). Same script, but junk is only eaten where that module stands, each module could add throughput per run, and the script could charge Energy Cells per run. Cannot hang. About as much work as the Reclaimer was.
- C, the kind he has seen: a real production module with one queue item per commonwealth ware. Inherits exactly the hang he describes, adds about 100 methods to Ore and Silicon globally, and still cannot do "whatever happens to be in storage". Not recommended.
- D, script in front, real module behind: the script turns junk into ONE intermediate ware and a production module with a single input does the rest. The intermediate can be Scrap Metal, and then the module already exists: the Reclaimer (75 Scrap Metal + 3500 Energy Cells = 800 Ore or 300 Silicon, 300 s). Conversion then costs time and energy, shows in the production UI, takes the workforce bonus, and cannot hang because there is one input. Against it: junk competes with salvage for Reclaimer time, and the rate has to be set through the Reclaimer's recipe (about 8 percent into Scrap Metal gives the same 10 percent in Ore and Silicon at his prices).
My pick: keep A until it has been seen working, then D if he wants the conversion to cost time and energy, B if he wants the switch separate from scrap processing.

## Reference copy of the game's ware lists (2026-12-09, NOT in this repo)
Robert let me copy files out of his unpacked game (X: drive, read-only) and his mods folder. They are in the project's shared files, folder `x4-reference-8.00hf4`, and never go into this public repo (Egosoft's and other authors' files).
- `base/libraries`: 50 library files of 8.00hf4, among them `wares.xml`, `modules.xml`, `scriptproperties.xml` (the script property reference) and the schemas `md.xsd`, `common.xsd`, `aiscripts.xsd`, `libraries.xsd`, `diff.xsd`.
- `dlc/<id>/libraries/wares.xml` for the seven DLCs, `mods/<extension id>/libraries/wares.xml` for the 28 mods in his list that have one (8 were packed and are unpacked here).
- `merged/wares_merged.xml`: everything applied in the order his game loads it (order read from his debug log), with `merge_report.txt`. Every DLC patch applied. 24 patch lines did not match: 4 of Xenon Ships Research, 7 and 13 of two Reemergence add-ons; not looked into yet.
- Our mod loads before four of his mods: `boron_eel`, `re_expansion_pirate`, `re_sb_plateandfire`, `re_spl_splitfury`. A recipe of ours can be changed by those.
- Prices differ from the base game (DeadAir Eco alone changes 1512 lines): Silicon averages 100 Cr there, not 130; Antimatter Converters 400. Any rule measured on the base file has to be measured again on the merged one.

## Does this mod change anything in a non-Rogue start with Research loaded?
Checked 2026-12-07 against Research's `wares.xml`, `characters.xml` and MD.
- MD: every cue is scoped to our two gamestart ids. Nothing runs in other starts.
- AI scripts (since v0.6.5): the `move.park` patch adds two blocks that run only when the parking target is our CPU ship macro. For any other target the vanilla script is unchanged.
- Construction plans (since v0.6.6): one new plan id, `nez_xenon_test_station`. Only our two gamestarts reference it. No existing plan or module macro is changed.
- Ware tags: where we and Research both set tags the values are identical, and the rest of ours are guarded on `noplayerblueprint`, which Research has already removed. Net change: none.
- Recipes: ours are added only where a ware has no `xenon` recipe. Research's `default` recipes are untouched. Side effect: wares Research moved to `default` also get a `xenon` recipe from us, which only matters to a player who picks the Xenon method.
- Build method: exposing `xenon` repeats what Research does. We no longer add a default race (vanilla has it). Only a player whose character race is xenon gets the Xenon method by default, and only our two starts create one.
- v0.6.3 adds a race, `nezxenon`, and makes it a second default race of the xenon method. No character, faction or job uses that race except the player character of our unrestricted start, so other starts never see it. The vanilla xenon race is not changed.
- Global leftover to keep an eye on: the CPU hull patch now really applies (v0.6.2), in every start. It only adds `con_nez_*` connections that no vanilla or VRO macro references, so the vanilla CPU ship is unchanged. It does not touch Research.
- Guarded ware patches are `silent="true"` since v0.6.2, so they no longer log "No matching node" when Research got there first.
- v0.6.7 wares: every new line is guarded. New `xenon` recipes go only on wares without one and copy the ware's own default amounts where a mod defines them; default recipes are untouched. The `noplayerblueprint` drop is guarded on 20 ship wares and 5 equipment wares; in the mod files I read, 11 of those ships (VRO, Reemergence, Overhaul) and all 5 parts carry the tag, the 8 base game ships I could not read. Those ships also list the player as an owner. No start other than ours grants those blueprints, so nothing becomes buildable elsewhere. The Overhaul blueprints are granted by a cue scoped to the unrestricted start.
- v0.6.7 SE-T: only our own macro, ware and index entries change.
- v0.6.8 Xenon people, global parts: the race `nezxenon` now carries `tags="workforce"`, and 15 crew characters of that race list the player faction. By the vanilla file that puts them in the player's crew pool in every start, the same way every vanilla race and Reemergence's otas crew are in it. How often they are picked is not known. No NPC faction is listed, so NPC crews and NPC stations are unchanged. The `workunit_busy` and `workunit_idle` recipes are added on the `xenon` method only, which only a workforce race defaulting to that method uses; the vanilla xenon race has no workforce. The three Habitat Node wares are owned by the player and their blueprints are granted only in the unrestricted start. Nothing here patches a Research file.
- v0.6.8 torpedo launcher: the tag change on `weapon_gen_s_xentorp` is global, guarded on `noplayerblueprint` like before. NPC ships get the launcher through their loadouts, which name the macro, not the ware tags. No start but ours grants its blueprint.
- v0.6.8 and the droid mod: the dependency is optional and we patch none of its files. What the droid mod itself changes in every start is listed in the section on it above.
- v0.6.9 recipes, global: 48 Xenon recipes that vanilla, VRO or Research define lose their `noplayerbuild` tag, and four base game wares gain a Xenon recipe. For a non-Rogue player this matters only on the Xenon build method, which Research exposes on purpose: thrusters, flares, mines, deployables and base game missiles are then built from energy cells, ore and silicon instead of silently falling back to standard wares. Standard recipes, NPC builds and every other build method are unchanged.
- v0.6.9 Overhaul laser: the tag change on `weapon_xen_l_laser_lc4_01_mk1` applies in every start where the Overhaul is loaded. It matters only to a player who owns that blueprint, and only our unrestricted start grants it.
- v0.7.0 SE-T hull: a new component of our own; the vanilla SE miner and its hull file are untouched.
- v0.7.0 Q engine group: applies in every start where the Overhaul is loaded. The engines keep their names, tags and positions, and the Q's preset still names them by connection, so NPC Q ships are built as before. A player in any start can now pick the Q's engines in the build menu.
- v0.7.0 LX preset: applies in every start (VRO is always loaded). NPC LX ships gain the internal shield of the M fighter (1918 points), like every other VRO Xenon ship has one. This is the one v0.7.0 change that alters NPC ships. To undo it, delete `extensions/vro/assets/units/size_s/macros/ship_xen_s_fighter_lx_macro.xml` from this mod; the player's LX then has an empty internal slot again.
- v0.7.1 S/M Ship Fabrication recipe: the tag change applies in every start. It matters only on the Xenon build method. Research hands out this very module as its "Xenon Wharf"; a Research player on the Xenon method now pays for it in energy cells, ore and silicon, where the tagged recipe would have sent them to the standard one (Claytronics, Hull Parts). The standard recipe and NPC stations are unchanged.
- v0.7.4 ware digest: one MD cue scoped to the unrestricted start. Global footprint: the description text of our own NEZ Scrap Reclaimer and three logbook texts. The module ware itself is only handed out in our start.
- v0.7.1 blueprint top-up cues: scoped to our two starts by the cue's `module` attribute, like every other cue of ours. Other starts never run them.
- v0.7.2 Recycle Module recipe: applies in every start where that mod is loaded, and only on the Xenon build method. The standard and Terran recipes are untouched. Nothing of Research is patched.
- v0.7.3 pilots and cargo: gamestart entries of our two starts only.
- v0.7.3 VRO cue: the cancel lives in a sub-cue of a cue scoped to the unrestricted start. In every other start VRO's cue runs untouched and hands out its blueprints as before. No VRO file is patched.
- v0.7.3 HQ: a gamestart entry and a story state of the unrestricted start only.
- v0.7.3 recipes: the two Sapporo missiles and the eight Ventures modules gain a Xenon recipe in every start, guarded on having none. It matters only on the Xenon build method. Standard recipes are untouched.
- v0.7.3 NEZ Teleportation: the ware `research_nez_teleportation` exists in every start, but the research menu only lists items whose encyclopedia entry is known, and the only cues that make it known (and the cues that react to it) are scoped to our two starts. Vanilla research wares and their costs are not changed, and nothing of Research is patched.
- v0.7.3 salvage: the Xenon recipes for the tow beam and the Scrap Processor are guarded adds on the `xenon` method. The tug, the NEZ Scrap Reclaimer and their wares are new ids with the player as only owner, and only our unrestricted start grants the blueprints. ONE global change: Ore and Silicon gain a `recycling` recipe (their first recipe of any kind in the base game), so their encyclopedia pages show it in every start. Only a module whose macro lists Ore or Silicon with that method uses it, and the only one is ours. The vanilla Scrap Recycler's macro names Claytronics and Hull Parts and is not changed. Worth a look in a non-Rogue game some day: that no NPC station grows a "NEZ Scrap Reclaimer". None should; no NPC faction owns the module.
- v0.7.4 twins: the three alias patches apply in every start where the Overhaul is loaded, and our lines that made the `_b` wares player-buildable are gone. A player who owns the K, I or G blueprint (in a non-Rogue start: through Research's K and I unlocks) now gets one of each in the build menu. Before v0.7.4 our own lines made the twin buildable there too, so this takes back something we added. NPC Xenon build and fly the twins as before: their ware, their recipe, their jobs and ship groups are untouched.
- v0.7.4 miners cue, manager race, Timelines cue in the story start: cues and gamestart entries of our two starts only.
- v0.7.4 crew sets: two new entries in `libraries/people.xml`. No vanilla set is changed. Because they are `playeronly`, the Custom Gamestart editor offers them as crew for a start ship in its drop-down; they are used only where a gamestart names them, and only our unrestricted start does.
- v0.7.4 Recycle blueprint switch: a cue scoped to the unrestricted start. In every other start the Recycle mod researches blueprints as before. No file of that mod is patched.
- v0.7.6: two cues, the `commander=` and crew lines and the plan reference are in the unrestricted start only. Global footprint: one new construction plan id (`nez_xenon_salvage_yard`, referenced by that start alone), one more `playeronly` crew set in the Custom Gamestart editor's drop-down, six texts. The digest's hello cue is scoped to the unrestricted start like the digest itself. Nothing of Research is patched.
