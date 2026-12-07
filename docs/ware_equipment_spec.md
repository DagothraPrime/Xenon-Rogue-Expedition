# X4: Foundations Modding Spec — Ship Macro/Component Anatomy and Wares/Equipment
Covers ship macro and component structure, wares/equipment libraries, AI/MD scripts, and gamestarts  
Last reviewed: 2026-12-06 | Reviewed by: DagothraPrime + Claude (Anthropic)

> **NOTE ON SOURCES:** Base content compiled by ChatGPT from Egosoft wiki, community HOWTO, and tooling documentation. Citations stripped (were ChatGPT-internal markers). Findings from in-session work carry the evidence tags below. Items marked **[UNSPECIFIED]** lack primary documented evidence and need hands-on verification.

> **EVIDENCE TAGS (revised 2026-12-06):** **[IN-GAME]** = Robert observed it in game. **[FILES]** = confirmed by reading vanilla or mod XML. **[UNVERIFIED]** = an assertion (ChatGPT's or Claude's) that has not been tested; treat as a hypothesis. The earlier blanket **[CONFIRMED]** tag mixed all three and has been retired.

---

## Executive summary

X4 kitbashing lives inside a dependency graph: **ware → macro → component → geometry** plus **macro connection graphs** for engines/weapons/turrets/storage/docking. If you don't treat it like a graph with strict IDs and indexes, the engine will quietly fail resolution until something in the UI explodes.

The minimum viable ship pipeline:
1. **Asset data**: compiled geometry and collisions in a `*_data/` folder (`.xmf` LOD/collision variants) referenced by a component `<source geometry="…_data"/>`.
2. **Component**: `<component name="…" class="…">` defines geometry and connection points; must be registered in **index/macros.xml** (see index section below).
3. **Macro**: `<macro name="…" class="…"><component ref="…"/></macro>` plus `<connections>` attaching nested macros at defined connection refs; must be in **index/macros.xml**.
4. **Ware/blueprint** (when needed): wares surface objects into the economy/build system and are merged into the game at load.

For 9.00 beta specifically — three hard breaking points for ship kitbashes:
- **All `.jcs` collisions must be re-converted** (Jolt physics update); new `.jcs` incompatible with older versions without legacy converter.
- **S/M ships switch `standard` → `advanced`**; `advanced` encodes new S/M weapon/turret sizing.
- **S/M surface elements resized; engines/shields integrated into hull** (no external modular meshes); turrets visually integrated into hull.

Common failure modes:
- Missing index entries → game can't resolve the thing you know exists
- Treating paths as extension-relative → paths are game-root-relative in the merged filesystem view
- Shipping 9.00 `.jcs` collisions to 8.x users (or forgetting to rebuild for 9.00) → crashes, not edge cases

---

## Ship macro and component anatomy

### Index files and resolution

At runtime, the engine resolves macro IDs through index files:
- **index/macros.xml**: maps macro name → file path. This is required for the game engine to find your macros.
- **index/components.xml**: maps component name → component file path.

> **Rule (Robert's working notes):** a new entity that brings a new **component** needs entries in both `index/macros.xml` and `index/components.xml`. A new macro that reuses an existing component (e.g. the custom S+M clamp reusing Re-emergence's `dockarea_invisible_m`) needs only the `index/macros.xml` entry. (Corrected 2026-12-06: an earlier version called the components index tooling-only.)

Index entry format (diff against vanilla index):
```xml
<diff>
  <add sel="/index">
    <entry name="my_ship_macro" value="extensions\zzz_my_mod\assets\units\size_m\macros\my_ship_macro" />
  </add>
</diff>
```

Paths in index entries are game-root-relative, not extension-relative, so extension files carry the `extensions\<mod_id>\` prefix. Match whatever root/diff format your existing, working index file already uses.

### Macro composition diagram

```mermaid
flowchart LR
  W[Ware / Blueprint record] -->|references / unlocks| M[Macro: name + class]
  IM[index/macros.xml] -->|maps name→path| M
  M -->|component ref| C[Component: name + class]
  C -->|source geometry| D[Geometry folder *_data/]
  D -->|contains| XMF[*.xmf LOD / collision variants]
  D -->|contains / references| JCS[*.jcs collisions]
  M -->|connections| N[Nested macros at connection refs]
```

### Canonical macro XML structure

| Element | Placement | Required attributes | Purpose |
|---|---|---|---|
| `<macros>` | root | — | Container for macro definitions |
| `<macro>` | child of `<macros>` | `name`, `class` | Declares a macro object and its type/class |
| `<properties>` | child of `<macro>` | type-specific | Holds type-specific properties (flight, heat, visuals, etc.) |
| `<component>` | child of `<macro>` | `ref` | Binds macro → component definition |
| `<connections>` | child of `<macro>` | — | Contains connection attachments |
| `<connection>` | child of `<connections>` | `ref` | Selects a connection point defined by the component |
| nested `<macro>` | child of `<connection>` | `ref`, optionally `connection` | Attaches a sub-macro at a connection slot |

Example nested macro attachment:
```xml
<connection ref="con_shipstorage_xs_01">
  <macro ref="shipstorage_gen_xs_01_macro" connection="object" />
</connection>
```

**Macro XSD:** No definitive `macros.xsd` or `components.xsd` is confirmed in official sources. Mark as **[UNSPECIFIED]** unless extracted from local game install. Use `md.xsd`, `common.xsd`, and `diff.xsd` for the scripting/patching layers where XSDs are confirmed available.

---

## Component types, connections, tags, and slot constraints

### Canonical component structure

Components commonly include `<source geometry="..._data"/>` where the `*_data/` directory holds compiled `.xmf` files including collision and LOD variants. File paths are game-root-relative in the merged filesystem view.

### Tags and compatibility constraints

Equipment installation compatibility is mediated by tags on component connections:
- `engine` tag: connection accepts engines; engine macro must share matching tags
- `weapon` tag: connection accepts weapons; weapon subtypes include `heavy`, `energy`, `standard`
- `turret` tag: connection accepts turrets; turret subtypes include `medium`, `large`, `heavy`, `energy`, `mining`, `dumbfire`, `guided`
- `hittable`/`unhittable`: surface element collision gating; `hittable` typically applies to L/XL ships and stations, `unhittable` to medium ships

### Component type matrix

| Component type | Macro attach pattern | Notes / confirmed behavior |
|---|---|---|
| Hull / base ship body | Ship macro → single component via `<component ref>` | Missing or mismatched connection refs break equipment attachment silently |
| Engines | Nested macros under ship `<connections>` | 9.00: S/M has no external modular engine meshes |
| Thrusters | **[FILES]** Declared as virtual macros via `<virtualmacros><thruster macro="..."/></virtualmacros>` inside the loadout block, NOT as regular nested `<connection>` macros | Structural difference from engines/weapons — do not attach via `<connections>` |
| Weapons (forward guns) | Nested macros under ship `<connections>` | 9.00 changes weapon heat model (`cooldelay` + `overheatcooldelay`) |
| Turrets | Nested macros under ship `<connections>` | Tags define turret type; 9.00: turrets visually integrated into hull on S/M |
| Surface elements | Parts of ship hull component + hitboxes | 9.00 resizes S/M surface elements; old placement assumptions break |
| Physical docking bays | Dockingbay macro/component with approach geometry | See docking section below — distinct from invisible carrier clamps |
| Invisible carrier clamps | Dockarea wrapper → dockingbay child macro pair | See docking section below |
| Cargo / shipstorage | Nested macros: `con_shipstorage_xs_01` → `shipstorage_gen_xs_01_macro connection="object"` | Missing storage affects role/function; connection names must match component |
| Cargo drones | **[UNVERIFIED, under test on SE-T]** `<dockingbay allowunits="1"/>` in properties + `con_cargotube_01` in component | No separate drone bay macro connection needed; cargotube is the functional launch/recovery point |
| Builder modules | **[IN-GAME]** `class="ship_xl"` in macro is required for builder type recognition | Hull geometry class does not matter; engine gates builder function on macro class only |

### Docking system — two distinct mechanisms

**1. Physical docking bays** (stations, visible ship bays, large carrier hangars):
- The Egosoft dockingbay guide covers this path
- Key connections: `con_todock`, `con_dockpos`, `con_launchpos`
- These must be aligned on the vertical axis or ships will slide on the pad
- Dockingbay components have approach geometry, animating doors, visible landing areas

**2. Invisible carrier clamps** (TM-style external docking clamps):
- **[FILES]** Two-layer system: `dockarea_xxx_macro` (wrapper) → `dockingbay_xxx_macro` (child)
- The `docksize` tags live in the **dockingbay child**, not the dockarea wrapper
- Diffs targeting the dockarea wrapper for docksize changes will silently no-op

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

---

## Builder ships — confirmed engine constraints

**[IN-GAME]** Builder ships must declare `class="ship_xl"` in their macro regardless of hull geometry class. The engine gates builder type recognition on macro class, not physical hull size or geometry tags. A ship with `ship type="builder"` in properties but `class="ship_l"` in the macro will NOT function as a builder.

**[UNVERIFIED]** Station construction speed is capped at 30 active construction drones per module build simultaneously.

The builder classification in the vanilla game is XL-only, but this is because the engine enforces it — it is not merely a convention.

---

## Wares and equipment library spec

### Wares.xml basics

`libraries/wares.xml` is merged into the game's stock wares.xml at load. Key rules:
- **New content** (entirely new wares you're adding) goes in a standalone wares XML file without a `<diff>` wrapper — a bare `<wares>` root with your new `<ware>` entries
- **Patching existing wares** (modifying vanilla or other mod wares) requires a `<diff>` wrapper with `<add>`, `<replace>`, or `<remove>` operations
- Wares have `id` attributes (internal names) and `tags` attributes with categories including `equipment` and `ship`

> **Common mistake:** reading "adding new content does not require `<diff>`" and concluding you can use a bare `<wares>` root to patch existing content. You cannot. The no-diff rule applies only to wholly new ware definitions. Patching always requires `<diff>`.

### The ware → macro → component chain

Same dependency graph as ships applies to equipment wares. A ware that represents buildable/buyable equipment should wire:
- `libraries/wares.xml` entries (ware definition + production recipes)
- `<component ref="..."/>` in the macro pointing to a component
- `index/macros.xml` entry for the macro

For ships specifically intended to be buildable at wharfs/shipyards, the ware entry needs production entries with the appropriate `method=` value matching the player faction's build method.

### Production method system

Production methods are defined in `libraries/wares.xml` under `<production>` nodes:
```xml
<method id="xenon" name="{20206,601}">
  <default race="xenon" />
</method>
```

**[FILES]** The Terran DLC defines its method this way. **[UNVERIFIED]** The `<default race="..."/>` child appears to auto-select the method for players whose character macro declares that race. No MD action for forcing a build method has been confirmed yet; find one in `md.xsd`/`scriptproperties` before writing a fallback.

**[FILES]** + **[IN-GAME]** The `@tags` attribute on a method definition controls UI visibility. Setting tags to a space or empty string makes the method visible in the player's global orders dropdown. Vanilla `xenon` method is hidden from the player UI by default; the Xenon Ships Research mod exposes it by patching `@tags` to a space character.

### Baskets and AI trade integration

`libraries/baskets.xml` defines trade baskets. Adding a ware to the economy may require hooking it into the relevant basket so AI traders carry and trade it. New wares that exist in `wares.xml` but aren't in any basket will be invisible to the AI economy.

### Ware XSD

**[UNSPECIFIED]** A definitive `wares.xsd` was not confirmed in primary sources. The community HOWTO recommends checking `libraries/*.xsd` as documentation for many library file structures. Validate against `diff.xsd` for patching operations; for ware structure validation, extract schemas from local game install.

---

## AI scripts

AI script structure:
- Root: `<aiscript>`
- Contains `<order>` with `<params>`, `<init>`, `<interrupts>`, `<attention>`, and `<actions>`
- `<params>` defines parameters presented to the user when issuing an order
- Execution reaches `<actions>` when an order is issued after interrupts/returns
- Schema: `libraries/aiscripts.xsd` — use for validation and autocomplete
- Key mental model: AI scripts are structured around **orders + actions** and must re-evaluate state after gate transitions

---

## Mission Director (MD) scripts

- MD scripts are XML-based; schema files `md.xsd` and `common.xsd` enable validation/autocomplete
- Schema-based tooling works when XSD files are in the correct folder (game install or editor config)
- Gamestarts tie to MD via setup cues: vanilla `md/Setup_Gamestarts.xml` and custom equivalents
- The gamestart `id` determines which init cue fires at game start
- **[UNVERIFIED]** Repeated delay/actions pairs in one cue may not validate; use nested child cues
- **[UNVERIFIED]** `md.Setup.GameStart` as the init signal, and `module=` gamestart scoping; see the scripting spec

Recommended tool: **X4CodeComplete** (community, GitHub/Nexus) provides XSD-driven validation and autocomplete for both AI and MD scripts, pulling from `scriptproperties.xml` for context-aware suggestions.

---

## Gamestarts spec

### Structure

- Gamestarts live in `libraries/gamestarts.xml` as `<gamestart>` nodes
- This file has its own XSD (referenced in community HOWTO)
- An accompanying MD file runs setup cues at game start keyed by the gamestart `id`
- **[UNVERIFIED]** `headquarters="true"` on a `<station>` element is meant to make it the player HQ at spawn (research access without the HQ story)
- **[UNVERIFIED]** a `<research>` block in the player element is meant to pre-complete researches at spawn
- `<property>` block contains all ships/stations not attached to the player's starting ship

### Gamestart behaviors (status as of 2026-12-06)

**[UNVERIFIED]** `commander="ship_id"` on a `<ship>` element should make it a subordinate of the named ship at spawn. Untested when the commander is the player's own ship (which sits outside `<property>`).

**[FILES]** Working loadouts put `<ammunition>` inside `<loadout>`. **[UNVERIFIED]** that a bare `<ammunition>` directly under `<ship>` is ignored.

**[UNVERIFIED]** `buildmethod="xenon"` on `<player>` is not a known attribute and is assumed ignored. No confirmed MD replacement yet.

**[UNVERIFIED]** Faction relations set in the `<universe><factions><relations>` block in gamestarts are applied at start but can be overridden by MD scripts. Use both the gamestart block for initial state and an MD cue with a short delay for reliability.

### Gamestart creation checklist

1. Create `libraries/gamestarts.xml` as a `<diff>` adding your `<gamestart>` node
2. Add an MD setup script keyed to the setup signal (verify `md.Setup.GameStart` vs `md.Setup.Start`) for any dynamic configuration (relations, buildmethod, subordinates, HQ assignment)
3. Ensure all connection names in `<loadout>` blocks match the actual connection names in ship component files
4. Register all custom ship macros in `index/macros.xml` before testing
5. Test with a fresh save; late-game saves may have cached state that masks start issues

---

## 9.00 "Empire Update" beta — macro/component migration

> **⚠ UNVERIFIED SECTION:** 9.00 may have shipped since this was written. The 9.00 beta content below is from ChatGPT's research as of 2026-03-18. Treat as "probably accurate, verify before shipping."

### Behavior comparison table

| System | Pre-9.00 | 9.00 beta | Mod impact |
|---|---|---|---|
| Collision handling (.jcs) | Existing pipeline; tools v0.6.8 for ≤8.00 | All `.jcs` must be re-converted (Jolt); new `.jcs` incompatible with older versions | Crash at load without reconversion; dual-build needed for multi-version |
| S/M ship sizing tags | `standard` tag | `standard` → `advanced`; encodes new S/M weapon/turret sizes | Tag-based filters need updates; loadout incompatibilities |
| S/M surface elements | Legacy sizes, external modular meshes | Resized; engines/shields integrated, no exterior modular meshes; turrets in hull | Visual/attachment assumptions break |
| Weapon heat | `cooldelay` only | Adds `overheatcooldelay`; `cooldelay` meaning changed | Weapon mods need XML update |
| Builder constraints | **[IN-GAME]** `class="ship_xl"` required | No change expected | Re-check after 9.00 |
| Drone bay schema | Existing behavior | **[UNSPECIFIED]** | Monitor patch notes |
| Attachment-point naming | Ship-defined `con_*` | **[UNSPECIFIED]** beyond integrated hull changes | Monitor |

### Migration steps

```mermaid
flowchart TD
  A[Clone your ship kitbash project] --> B[Split targets: <=8.x and 9.0+]
  B --> C[Rebuild .jcs collisions with XUConverter for target version]
  C --> D[Update S/M ship tags: standard -> advanced]
  D --> E[Rework S/M hull visuals for integrated engines/shields/turrets]
  E --> F[Re-check surface element sizing + hittable/unhittable logic]
  F --> G[Re-run docking alignment checks if applicable]
  G --> H[Spawn via test gamestart; validate loadout connections resolve]
  H --> I[Regression: save/load, UI ship config, combat, docking]
```

Tool version boundaries:
- **Blender Mod Tools 0.7.0** → X4 v9.00+
- **Blender Mod Tools 0.6.8** → X4 v8.00 and below
