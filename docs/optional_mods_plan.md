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
- Auto-select works like the Terran starts: a production method with `<default race="X"/>` is picked for a player whose character macro has `race="X"`.
- v1 fallback (approved): give the player a Yaki-race character with the Xenon name and add `<default race="yaki"/>` to the `xenon` method. Test this after HANDOFF test 1, and check it doesn't collide with Research's own patch to that method.
- Long term: a real Xenon player character, if the engine allows it (workforce race is an open question).

## Phase-out order
1. Inventory what we use from Research (above).
2. Move the needed recipes and unlocks into our `wares.xml`.
3. Test a Rogue start with Research disabled.
4. Downgrade Research to "compatible, not used".
