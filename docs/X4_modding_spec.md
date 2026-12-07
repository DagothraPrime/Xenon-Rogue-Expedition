# X4: Foundations Modding Technical Brief
Comprehensive rules, formats, quirks, and 9.00 beta migration guidance  
Last reviewed: 2026-12-06 | Reviewed by: DagothraPrime + Claude (Anthropic)

> **NOTE ON SOURCES:** The structural/tooling sections of this document were originally compiled by ChatGPT from Egosoft forums, community wiki, and XSD tooling documentation. Citations have been stripped as they were ChatGPT-internal web search markers. The engine quirks and docking sections incorporate corrections and additions from direct in-session modding work with Claude. The 9.00 beta section is marked separately — see the warning there.

> **EVIDENCE TAGS (revised 2026-12-06):** **[IN-GAME]** = Robert observed it in game. **[FILES]** = confirmed by reading vanilla or mod XML. **[UNVERIFIED]** = an assertion (ChatGPT's or Claude's) that has not been tested; treat as a hypothesis. The earlier blanket **[CONFIRMED]** tag mixed all three and has been retired.

---

## Executive summary

X4 modding is a file-overlay system driven by **extensions** (mods) plus a **virtual file system / catalog layer** (`.cat/.dat`) and an **XML patch mechanism** ("diff files") that should be your default for compatibility. The most leverage comes from:

1. Disciplined structure and naming
2. Tiny diff patches instead of full-file replacements
3. Validating against the shipped **XSD schemas**
4. Explicitly tracking version breakpoints — especially the **9.00 "Empire Update" beta**

The 9.00 beta introduces several **mod-breaking** changes: all collision shapes (`.jcs`) must be re-converted due to a Jolt physics engine update; S/M ships replace the `standard` tag with `advanced` for weapon/turret sizing; and the resource system pivots from region-based resources to **sector resource areas** with new library files and removed script properties/actions.

**Minimum viable discipline:** adopt strict extension layout + ID prefixing; use `ext_` catalogs (not `subst_`) unless you have no choice; validate diff XML against `diff.xsd`; validate MD/AI/UI XML against their XSDs; maintain a repeatable test harness (fresh save + log filters + minimal mod set).

---

## Mod packaging and structure norms

### Extensions as the unit of deployment

X4 mods are distributed as **extensions**: a folder representing one mod, with a `content.xml` manifest, and game data organized under canonical subfolders (`libraries/`, `assets/`, `md/`, `aiscripts/`, `ui/`, `t/`, `maps/`, etc.). The folder is placed in the game's `extensions/` directory.

### Catalog files and load order

X4 uses catalog pairs `.cat/.dat` as an archive layer. The game first loads base catalogs `01.cat` through `99.cat` (stopping at the first missing number), then for each enabled extension loads catalogs in order: **subst** catalogs first, then **ext** catalogs, with optional version-qualified forms.

- **`ext_` catalogs** are the recommended approach — they layer over the base game for better compatibility.
- **`subst_` catalogs** behave like root-file replacements and should be used only as a last resort (some UI edge cases historically required them).

**Practical rule:** prefer loose files during development, ship as `ext_01.cat/ext_01.dat` for release, especially for Steam Workshop distribution.

### `content.xml` semantics and Workshop packaging

Key rules:
- `content.xml` requires `name`, `description`, and a `version` attribute where **version is display version × 100** (e.g., 2.50 → 250)
- Dependencies can be declared on other extensions by ID, and on minimum game version
- After Workshop publishing, WorkshopTool writes `sync="false"` to avoid your local copy being overwritten by Workshop sync
- Workshop publishing expects game files stored in catalogs; tooling can auto-build with `-buildcat`

**DAG convention:** mod prefix `zzz_dag_` forces late load order. Extension IDs follow `zzz_dag_<modname>` pattern. Author field: `DagothraPrime`.

### Canonical folder layout

```text
<extension_root>/
  content.xml                   # required manifest
  preview.png                   # optional Workshop thumbnail
  ext_01.cat / ext_01.dat       # recommended for release packaging
  index/
    macros.xml                  # registers all new macro asset paths
  libraries/                    # wares, waregroups, constructionplans, etc.
  assets/
    structures/dock/macros/     # docking macros (community + base game convention)
    structures/dock/            # docking component files
    units/size_s/macros/        # S-class ship macros
    units/size_m/macros/        # M-class ship macros
    units/size_l/macros/        # L-class ship macros
    units/size_xl/macros/       # XL-class ship macros
  md/                           # Mission Director scripts (XML)
  aiscripts/                    # AI scripts (XML)
  ui.xml                        # UI addon entry point (UI mods only)
  ui/                           # Lua files for UI addon
  maps/                         # universe/sectors/highways (XML)
  t/                            # localization / text resources (XML, e.g. 0001-L044.xml)
```

> **Note:** X4 does not enforce asset subfolder structure — the `index/macros.xml` `value=` path tells the engine where to find files. The above layout follows base game unpacked conventions and community standards for consistency.

---

## Required file formats and schemas

### XML diff ("patch") files

The standard mod-compatibility approach is **diff XML**: ship a minimal patch with a `<diff>` root and `<add>`, `<replace>`, and `<remove>` operations using XPath-like selectors.

```xml
<?xml version="1.0" encoding="utf-8"?>
<diff>
  <replace sel="/wares/ware[@id='energycells']/price/@min">9</replace>
</diff>
```

**Selector rigor rule:** use attribute predicates like `[@id='...']` to ensure specificity. Ambiguous selectors that match multiple nodes produce unpredictable results.

**`<add>` options:** `sel` (required), `pos` (`before`, `after`, `prepend`), `type` (for attribute insertion: `@attrname`)  
**`<replace>`:** `sel` (required)  
**`<remove>`:** `sel` (required), `ws` (`before`, `after`, `both`) for whitespace handling  
**`silent="true"`:** suppresses errors on optional/conditional patches

Validate all diffs against `diff.xsd` before running the game.

### MD scripts (Mission Director)

- Location: `md/` folder; all XML files loaded at game start
- Root node: `<mdscript name="...">` — script name is read from this attribute, not the filename, but match them to avoid lookup pain
- **[UNVERIFIED]** Repeated delay/actions pairs in one cue may not be valid; use nested child cues (see the scripting spec)
- Schema files `md.xsd` and `common.xsd` enable editor validation
- Debug: use `<debug_text>` inside scripts; launch with `-logfile <n>` and `-debug scripts`

### UI (Lua + `ui.xml`)

- Entry point is `ui.xml`; Lua files go under `ui/` subfolder (not extension root)
- Lua files must be `.lua` without bytecode
- **VOLATILE:** Egosoft explicitly warns shipped UI scripts can change without notice. Minimize deep hooks, re-diff upstream changes every patch increment.

---

## Coding conventions

### Naming and ID hygiene

- Prefix **every new ID** (wares, macros, components, mdscript names) with your mod namespace — e.g., `dag_` for shared assets, or ship-macro convention of using full descriptive names matching game patterns
- Keep MD script names unique, start with uppercase, no spaces
- Use lowercase filenames (Steam Deck/Linux users will find case-sensitivity bugs)
- Never use `ego_` prefix for your addon names

### Patch-first policy

- **Default: diff patches** for any change to existing game content
- **Avoid full-file replacements** — they freeze vanilla values and explode when Egosoft updates that file
- New content files (new macros, new wares) are whole files by necessity, not diffs
- Small diffs only: change what you mean, not what your editor pretty-printed

---

## Engine quirks, limitations, and confirmed behaviors

> Evidence tags as defined at the top of this document.

### Builder ships and construction

**[IN-GAME]** Builder ships must be `class="ship_xl"` in their macro for the game engine to recognize the builder type. The underlying hull geometry class (e.g., L-class hull used for H-EB) does not matter — the macro class is what gates builder functionality. A builder declared as anything other than `ship_xl` will not function as a builder regardless of `ship type="builder"` in properties.

**[UNVERIFIED]** Station construction speed is capped at 30 active construction drones per module build simultaneously.

### Docking system quirks — CRITICAL

**[FILES]** The dockarea/dockingbay system is two-layer:
- `dockarea_xxx_macro` — the wrapper/connector macro; exposes a named connection
- `dockingbay_xxx_macro` — the child macro where `<docksize tags="..."/>` actually lives

**This means:** diffs targeting `dockarea_xxx_macro` for `docksize` attributes will silently fail because those attributes don't exist at the dockarea level. To modify what ship sizes a clamp accepts, you must diff the **dockingbay** child macro, not the dockarea wrapper.

Connection names live in two layers and are easy to mix up:

| Where | `<connection ref="...">` names | `<macro ... connection="...">` names |
|---|---|---|
| Ship macro to dockarea | a slot on the **ship component** (e.g. `con_dockingarea_left_01`, tags `dockarea`) | the **dockarea component's** attach point; vanilla uses `Connection01` |
| Dockarea macro to dockingbay | the **dockarea component's** internal slot, e.g. `ConnectionFor_dockingbay_m_invisible_macro` | the dockingbay component's attach point, `position` |

- **[FILES]** Egosoft's own H terraformer macro attaches `dockarea_arg_s_ship_01_macro` with `connection="Connection01"`. Robert's original CPU and PE-TM macros used `Connection01` for the Re-emergence invisible dockareas too.
- `ConnectionFor_...` belongs **inside the dockarea macro only**. It is never the `connection=` value in a ship macro.
- Slot names are defined by the **component**, not the macro. A custom dockarea macro that reuses an existing component keeps that component's `ConnectionFor_` name, even when its child dockingbay macro is new.
- Wrong names fail silently: no crash, the clamp just never exists.

Ship macro attaching the custom S+M clamp:
```xml
<connection ref="con_dockingarea_left_01">
  <macro ref="dockarea_dag_invisible_ms_macro" connection="Connection01" />
</connection>
```

Inside the custom dockarea macro (component reused from Re-emergence):
```xml
<component ref="dockarea_invisible_m" />
<!-- ... -->
<connection ref="ConnectionFor_dockingbay_m_invisible_macro">
  <macro ref="dockingbay_dag_invisible_ms_macro" connection="position" />
</connection>
```

> **Correction 2026-12-06:** an earlier version of this spec said ship macros should use `ConnectionFor_...` as the `connection=` value and called `Connection01` wrong. That was backwards and contradicted vanilla files. It had been applied to the CPU Factory, H-EB and PE-TM macros; the 2026-12-06 handoff reverts them.

**[FILES]** Re-emergence's invisible S and M dockarea components name their internal dockingbay slot differently:
- S: `ConnectionFor_dockingbay_arg_s_01_macro` (has `arg_` faction prefix)
- M: `ConnectionFor_dockingbay_m_invisible_macro` (no faction prefix)
This inconsistency is Re-emergence's own convention, not vanilla. Do not assume naming is predictable across factions.

### Weapon, turret, and combat behavior

**[IN-GAME]** Turrets and AI-controlled ships **cannot intentionally target or fire on allied ships**. The game engine enforces this at the targeting level — there is no friendly fire from turrets or AI. (The original "turrets can't shoot ships" quirk was a garbled version of this — turrets absolutely shoot enemy ships, they just cannot shoot friendlies.)

**[IN-GAME]** Repair drones can only target and repair the ship they were launched from. They cannot be directed at other ships. This makes logistics/logi-ship designs (EVE-style remote repair) non-functional without significant scripting workarounds.

### Cargo drone deployment behavior

**[UNVERIFIED, under test on the SE-T]** L/XL ships with `<dockingbay allowunits="1"/>` and a valid `con_cargotube_01` in the component will deploy cargo drones for trade operations. The cargotube connection in the component is the functional drone launch/recovery point — no additional macro connection is needed in the ship macro.

**[IN-GAME]** M-class ships with cargo drone capacity set (`storage unit="N"`) and `allowunits="1"` declared will generally **not** deploy cargo drones in practice. The AI's drone dispatch logic appears gated at the ship class level. Observed behavior: M ships with valid drone setups will slow-travel between objectives rather than deploying drones. This is not a mod bug — it is a game behavior. Scripting workarounds exist but are complex.

**[IN-GAME]** The same goes for S ships: the AI generally won't use drones on S/M hulls. Scripting can force it; it's rarely worth the effort.

### Class/size quirks

**[IN-GAME]** The `class` attribute in a macro (e.g., `class="ship_xl"`) and the `tags` in the component `space` connection (e.g., `tags="ship_l ship"`) can deliberately mismatch when needed for engine behavior gating. The H-EB intentionally uses `class="ship_xl"` in its macro (required for builder recognition) while the component retains `ship_l` tags (original hull geometry). The game handles this without crashing.

**[IN-GAME]** The in-game ship type label (Carrier, Freighter, etc.) is determined by `<ship type="..."/>` in the macro properties. The game engine applies the type label consistently regardless of size — an M-class ship with `type="carrier"` will be labeled "Carrier" in-game just like an XL super-carrier. See the Ship Sizes and Classes reference section at the end of this document.

### Software/ware IDs

**[UNVERIFIED]** `software_trademk1` = Basic Trade Computer, `software_trademk2` = Advanced Trade Computer. Standard vanilla names, not yet checked against unpacked wares.

**[UNVERIFIED]** Non-existent ware IDs in `<software>` blocks most likely log an error and are skipped rather than crashing. Check the debug log rather than assuming silence.

---

## Balancing, performance, and compatibility

### Compatibility layering

Use three layers:
1. **`content.xml` dependencies** — declare what you depend on, including minimum game version where relevant
2. **Steam Workshop versioning** — Steam supports associating workshop item versions with different game branches; use this during beta churn
3. **`subst_` avoidance** — prefer `ext_` for mod compatibility; `subst_` is root-file replacement and creates conflicts

### Testing workflow

- Maintain two saves: a **fresh-start test save** and a **late-game regression save** (AI traffic, economy, fleets running)
- Always test with **minimal mod set** + your mod + declared dependencies first, then with popular conflict candidates
- Validate all diff XML against `diff.xsd` before launching
- Debug flags: `-logfile <n>`, `-debug scripts`, `<debug_text>` in MD scripts

**Common failure modes:**
- Selectors match nothing after a game patch → silent patch failure, old behavior persists
- Full-file replacement freezes vanilla values → breaks on any Egosoft update to that file
- Wrong connection names in ship macros → docking silently non-functional
- Diff targets dockarea wrapper for docksize changes → silently no-ops (target dockingbay child instead)

---

## 9.00 "Empire Update" beta — VERIFY AGAINST LIVE PATCH NOTES

> **⚠ UNVERIFIED SECTION:** 9.00 may have shipped since this was written. The 9.00 beta changes below were compiled by ChatGPT from patch notes as of 2026-03-18 and have **not been independently verified** by Claude from training data. Treat this section as "probably accurate, needs hands-on verification" before acting on it for production mods.

### High-impact changes

**Physics/collisions:** All `.jcs` collision shapes must be re-converted due to Jolt physics engine update. New `.jcs` files are incompatible with pre-9.00 game versions; a legacy converter exists. Asset mods with custom collisions will crash at load without reconversion.

**S/M equipment tagging:** `standard` tag replaced with `advanced` on S/M ships. `advanced` encodes new weapon and turret sizes. Any ship or equipment mod filtering by these tags needs updating. S/M surface elements resized; engines and shields integrated into hull (no exterior modular meshes); turrets integrated visually.

**Weapon heat schema:** Added `overheatcooldelay` to `<heat>`; `cooldelay` meaning changed. Weapon rebalance mods need XML updates.

**Mining/resource overhaul:**
- `<yielddensities>` removed from `<miningparams>`, replaced by `<resources>` node
- `region_definitions.xml` no longer contains `<resources>` or `<scaneffect>`; resources now defined via sector resource areas in `mapdefaults.xml` and `resourceyields.xml`
- `regionyields.xml` structure completely changed
- Yield thresholds removed entirely — "no longer a thing in 9.00"
- Removed `$galaxy.yieldthresholds` and related properties; new properties: `$resourceprobe.bestyieldrating`, `$sector.yieldrating.{$ware}`

**MD script changes:**
- `<event_area_discovered>` removed for performance
- `<get_highest_resource_yield>` removed (replacement: `$sector.bestyieldrating.{$ware}`)
- `<find_asteroid_in_cluster>` and `<find_recyclable_in_cluster>` removed (replaced by sector-based actions)
- `build_started` event parameter changes

**UI (Beta 2):** `GetEfficiencyUpgrades()` deprecated, returns empty. `efficiencyfactor`/`efficiencybonus` deprecated. Related script properties removed.

### Migration checklist

**Asset mods (ships, stations, custom geometry):**
1. Re-convert all `.jcs` collisions with latest `XUConverter.exe`
2. If supporting both 8.x and 9.x, produce separate packages (new `.jcs` incompatible with older game)
3. Update S/M ship equipment tag usage: `standard` → `advanced`

**Resource/mining mods:**
1. Stop patching `region_definitions.xml` for resources — nodes are removed in 9.00
2. Replace `<yielddensities>` in `<miningparams>` with new `<resources>` node
3. Update scripts: replace removed actions/properties with new yield rating system

**Script/UI mods:**
1. Remove/replace removed MD actions and events
2. Re-diff upstream UI scripts every beta increment
3. Migrate away from `GetEfficiencyUpgrades()` and efficiency properties

### 9.00 behavior comparison table

| System | Pre-9.00 (8.x) | 9.00 beta | Mod impact |
|---|---|---|---|
| Collision files | `.jcs` compatible with tools v0.6.8 for 8.00 | All `.jcs` must be re-converted (Jolt); new `.jcs` incompatible with older versions | Crash at load without reconversion; dual-build needed for multi-version support |
| S/M equipment tags | `standard` tag | `standard` → `advanced`; encodes new weapon/turret sizes | Tag-based filters need updates; loadout incompatibilities |
| S/M surface elements | Visible modular meshes for shields/engines; separate surface elements | Resized; engines/shields integrated, no exterior modular meshes; turrets in hull | Visual/attachment assumptions break; models may need re-export |
| Weapon heat | `cooldelay` only | Adds `overheatcooldelay`; `cooldelay` meaning changed | Weapon mods need XML update |
| Mining/resources | `region_definitions.xml <resources>`; `<yielddensities>` in miningparams | Resources → sector resource areas (`mapdefaults.xml`, `resourceyields.xml`); `<yielddensities>` removed | Region resource mods need redesign |
| Yield thresholds | `$galaxy.yieldthresholds` and related | Removed entirely | Mining scripts must migrate to new ratings model |
| MD events/actions | `<event_area_discovered>`, `<get_highest_resource_yield>`, cluster find actions | Removed; replacements provided | MD exploration/mining scripts break |
| UI efficiency APIs | `GetEfficiencyUpgrades()` and related | Deprecated, returns empty; props removed | UI mods must migrate |

---

## How people screw this up (don't be these people)

- Ship full-file replacements instead of minimal diffs → freeze old vanilla values, explode on any Egosoft patch to that file
- Target the dockarea wrapper for docksize changes instead of the dockingbay child → silent no-op, nothing actually changes
- Put `ConnectionFor_...` (the dockarea's internal slot) in a ship macro's `connection=` instead of the dockarea's attach point (`Connection01` in vanilla) → clamp silently missing
- Rename a component-defined slot in a custom macro that reuses the component → child macro never attaches
- Ignore the `standard` → `advanced` tag change in 9.00 → S/M equipment compatibility breaks silently
- Forget `.jcs` reconversion for 9.00 → crash on load (physics engine doesn't care about your feelings)
- Build UI mods that hook deep into shipped UI scripts → breaks on every significant patch, despite explicit Egosoft warning

---

## Ship sizes, classes, and type designations

> **Important caveat:** This table reflects ship type designations available in-game as of 2026-03-18 in a modded install (Re-emergence + associated mods). This is **not fully canonical vanilla** — some entries (e.g., M-class "Carrier") exist because the game engine applies type labels based on functional behavior (`ship type="carrier"`) regardless of hull size. An M-class TM ship configured as a carrier gets the "Carrier" label in-game, identical to an XL super-carrier. Use this as a reference for what `<ship type="..."/>` values are valid and recognized per size tier, not as a strict definition of what each designation means in lore or gameplay terms.

| Size | Available type designations |
|---|---|
| **S** | Fighter, Scout, Heavy Fighter, Interceptor, Bomber, Miner, Courier |
| **M** | Bomber, Gunboat, Corvette, Frigate, Carrier, Heavy Fighter, Miner, Envoy, Transporter, Tug |
| **L** | Battleship, Carrier, Compactor, Corvette, Cruiser, Destroyer, Expeditionary Ship, Freighter, Frigate, Gunboat, Miner |
| **XL** | Auxiliary, Builder, Battleship, Carrier, Cruiser, Destroyer, Freighter, Miner |

**Key design notes:**
- `Builder` is XL-only by engine requirement. Any ship intended to function as a builder must declare `class="ship_xl"` in its macro regardless of hull geometry.
- `Carrier` appears at M, L, and XL — the engine does not size-gate this type. It is determined entirely by `ship type="carrier"` in the macro.
- `Expeditionary Ship` is L-only in this list. This is likely a Re-emergence addition rather than vanilla.
- `Tug` and `Envoy` are M-only. `Compactor` is L-only. `Auxiliary` is XL-only.
- `Courier` is S-only and primarily used for fast-delivery mission roles.
