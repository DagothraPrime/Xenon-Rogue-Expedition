# Optional mods plan: Xenon Ships Research and Xenon Overhaul

Decided 2026-12-06 (Robert): both mods are **optional** dependencies. Rogue Xenon Expedition must run without them, run cleanly alongside them, and over time stop needing them.

## Today (v0.6)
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
- Auto-select: a production method with `<default race="X"/>` is picked for a player whose character macro has `race="X"`. v0.6.1 adds `<default race="xenon"/>` (guarded) and tests it with a xenon-race player character in the **unrestricted** start only (`libraries/character_macros.xml`).
- The Yaki fallback is off the table for now: Reemergence already defines a `yaki` method with `<default race="yaki"/>`, so a Yaki-race player would get Reemergence's Yaki method, not Xenon.
- If the xenon-race player does not auto-select the method, the next step is finding a real "set player build method" hook in `md.xsd` / the UI Lua. `set_object_build_method` from the old notes is unverified and not used.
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
  - CPU ship: no cargo hold, no auxiliary orders, M ships cannot dock. The hold, the clamps and the build module all hang off our patch to the Timelines hull, so the leading theory is that the patch does not apply. Needs the debug log or the unpacked hull file to confirm.
  - Starting station has no L/XL dock and 18 power arrays: it uses the placeholder plan `xen_power_array`, which is not ours and not Reemergence's. Plan: Robert builds the wanted layout in game, saves the construction plan, and we ship that.

## v0.6.1 changes (2026-12-07, untested in game)
- Gamestarts: SE-T starts with 20 cargo drones and 5 resource probes; PE-TM with 10 probes and 5 satellites; H-EB with 5 of each; CPU ship with 20 cargo and 10 repair drones. Both starts get blueprints `resourceprobe_01`, `satellite_mk1`, `satellite_mk2`.
- Ship macros: `deployable` capacity on PE-TM (30), SE-T (20), H-EB (40), CPU ship (100). Bogus `<dockingbay allowunits="1"/>` removed from the SE-T.
- CPU ship is now an auxiliary: `purpose primary="auxiliary"`, `ship type="resupplier"`, `buildmodule_gen_resupplier_macro` on `con_buildmodule_s`, XS drone storage. Pattern copied from Reemergence's Genthus.
- Dock test built in: two CPU clamps (`front_left_01`, `front_right_01`) use Reemergence's M-only `dockarea_invisible_m_macro`. If M ships dock only there, the dual `dock_m dock_s` tag does not work for M.
- Hull patch tidied to the form Research uses on its Timelines hull patch.
- `wares.xml`: exposes the `xenon` method, guarded `<default race="xenon"/>`, guarded xenon recipes for the three deployables, fighting drone tags now match Research (`drone equipment`).
- Unrestricted start: xenon-race player character (experiment) and its own MD file for identity, relations and HQ cleanup.
- Removed the dead `dockarea_invisible_m_macro.xml` diff (wrong path, wrong selector, never applied).

## Does this mod change anything in a non-Rogue start with Research loaded?
Checked 2026-12-07 against Research's `wares.xml`, `characters.xml` and MD.
- MD: every cue is scoped to our two gamestart ids. Nothing runs in other starts.
- Ware tags: where we and Research both set tags the values are identical, and the rest of ours are guarded on `noplayerblueprint`, which Research has already removed. Net change: none.
- Recipes: ours are added only where a ware has no `xenon` recipe. Research's `default` recipes are untouched. Side effect: wares Research moved to `default` also get a `xenon` recipe from us, which only matters to a player who picks the Xenon method.
- Build method: exposing `xenon` repeats what Research does. `<default race="xenon"/>` only affects a player whose character race is xenon, which only our unrestricted start creates.
- Global leftovers to keep an eye on: the Timelines CPU hull patch (adds unused connections to the vanilla hull) and `launchtube_xen_s_01_macro.xml` (adds `allowunits` to the Xenon S launch tube, if that diff applies at all). Neither touches Research.
- Our `remove .../production[@method='xenon']/@tags` lines can log "nothing to remove" errors when Research is loaded. Log noise only.
