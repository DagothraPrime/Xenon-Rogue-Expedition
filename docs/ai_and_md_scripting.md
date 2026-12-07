# X4: Foundations AI Scripts and Mission Director Scripting Spec
Last reviewed: 2026-12-06 | Reviewed by: DagothraPrime + Claude (Anthropic)

> **NOTE ON SOURCES:** Base content compiled by ChatGPT from Egosoft wiki, community HOWTO, and tooling documentation. Citations stripped (were ChatGPT-internal markers). Findings from in-session work carry the evidence tags below. Items marked **[UNSPECIFIED]** lack verified evidence.

> **EVIDENCE TAGS (revised 2026-12-06):** **[IN-GAME]** = Robert observed it in game. **[FILES]** = confirmed by reading vanilla or mod XML. **[UNVERIFIED]** = an assertion (ChatGPT's or Claude's) that has not been tested; treat as a hypothesis. The earlier blanket **[CONFIRMED]** tag mixed all three and has been retired.

---

## Executive summary

X4 scripting has two main planes: **AI scripts** (ship orders/behaviors) and **Mission Director (MD)** scripts (cue/event-driven orchestration for missions, world logic, and system glue). AI scripts are order-centric and run in response to an order lifecycle; MD is cue-centric and runs in response to conditions and events, with explicit save-compat mechanisms.

For **AI scripts**, the canonical pattern is an `<aiscript>` root containing an `<order>` definition, plus optional `<params>`, `<interrupts>`, `<init>`, and one or more `<attention>` blocks whose `<actions>` implement behavior. Production mods (e.g., TaterTrader) demonstrate parameters, interrupt handlers, version patching via `<patch sinceversion="…">`, attention gating, and file logging via `<debug_to_file>`.

For **MD**, the root is `<mdscript name="…">` (schema `md.xsd`), whose only direct child is `<cues>`. MD's core abstraction is the **cue**: conditions and actions, optional nested cues, event conditions that must appear first inside `<conditions>`. MD has explicit semantics for cue lifecycle, delays, and save compatibility.

For **9.00 beta**, treat script changes as API breaks: `<event_area_discovered>` removed, `<get_highest_resource_yield>` removed, cluster-based mining find actions replaced, build event parameters changed. Migrate explicitly — silent non-behavior in logs is what you'll get otherwise.

**What to do next:**
1. Pull XSDs from your unpacked game files (`libraries/common.xsd`, `libraries/md.xsd`, `libraries/aiscripts.xsd`) into your working directories and validate against them
2. Freeze a minimal test harness mod (one AI order + one MD script + a gamestart hook) and run it on both stable and 9.00 beta
3. Make a migration checklist mapping each removed action/event/property to its 9.00 replacement and grep your mod for those identifiers

**Common failure modes:**
- Editing shipped scripts directly instead of diff patches — you lose the merge war every patch
- Relying on delay assumptions in MD — sub-cues become active before parent actions run if `<delay>` is used
- Ignoring 9.00 removals — scripts load fine until they silently stop doing what you intended

---

## Script file organization, naming, and load model

### Where files live

AI scripts: `aiscripts/` folder in your extension, mirroring the game path.

MD scripts: `md/` folder. **All XML files in that folder are loaded at game start.** File ordering among MD files is not guaranteed — design around explicit conditions/events and well-namespaced variables, not file-load order.

### Naming conventions

For MD, the script name comes from `<mdscript name="ScriptName">`, not the filename. Keep filename and internal name identical to avoid lookup pain. Names must be unique, start with uppercase, no spaces.

For AI scripts, `<aiscript name="…">` provides the internal identifier. Production scripts include `version="…"` and link the schema with `xsi:noNamespaceSchemaLocation="aiscripts.xsd"`.

**[UNSPECIFIED]** Egosoft does not publish an authoritative file naming taxonomy for AI order files. In practice vanilla and community examples use `order.*.xml` (e.g., `order.mining.routine.basic.xml`), but treat this as convention, not guaranteed engine rule.

### Load order and mod overrides

X4 overlays base catalogs and extensions into one merged filesystem view. This determines which script file wins when multiple mods provide the same path. Prefer diff patches over full-file replacements for any existing script to stay in the merge game.

---

## Schemas and XSD inventory

Core schema files to pull from your unpacked game install:

- `libraries/md.xsd` and `libraries/common.xsd` — MD guide states they must be in the correct folder for XSD-capable editors
- `libraries/aiscripts.xsd` — referenced for `<order>` attribute details
- `scriptproperties.html` in the root of unpacked files — part of the script API documentation

**[UNSPECIFIED]** Additional XSDs beyond those above are not enumerated in accessible official sources. Extract what you can from your game install and label the rest unspecified.

### diff.xsd quick reference

A public `diff.xsd` defines:
- Root `<diff>` element
- Operations `<add>`, `<remove>`, `<replace>`
- Required selector attribute `sel`
- `pos` enumerations: `before`, `after`, `prepend`
- `<remove>` whitespace mode attribute `ws`: `before`, `after`, `both`

> Note: Some versions of the game-distributed `diff.xsd` have strict validation rules for `<replace>` (only one child element), which can cause validation failure for patches that work fine in-game. If that happens, treat the game behavior as authoritative and the XSD validation as a hint.

---

## AI scripts — anatomy, primitives, and runtime semantics

### Structural overview

```xml
<aiscript name="tatertrade"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:noNamespaceSchemaLocation="aiscripts.xsd"
          version="12">
  <order id="TaterTrade" name="TaterTrade"
         description="Advanced Trader Logic"
         category="trade"
         infinite="true"
         allowinloop="false">
    <params> ... </params>
    <skill min="20"/>
    <requires> ... </requires>
  </order>

  <interrupts>
    <handler ref="SectorChangeHandler"/>
    <handler ref="AttackHandler"/>
  </interrupts>

  <init>
    <set_value name="$debugchance" exact="0"/>
    <debug_to_file name="this.ship.idcode" directory="'TaterTrader'"
                   text="'Starting Log File Version: 10'"
                   append="false" output="false"/>
  </init>

  <patch sinceversion="3"> ... </patch>

  <attention min="unknown">
    <actions>
      <label name="verystart"/>
      <do_if value="..."> ... </do_if>
    </actions>
  </attention>
</aiscript>
```

### Key elements

**`<order>`** — defines the order ID, display name, category, and behavioral flags (`infinite`, `allowinloop`). The full attribute set is defined in `aiscripts.xsd`.

**`<params>`** — defines user-facing parameters presented when the order is issued. Supports typed params with `type="number"` and `<input_param>` constraints (min/max/step). Note: parameter enumeration is UI-only; some framework logic belongs in UI rather than aiscripts.

**`<interrupts>`** — declares interrupt handlers by reference (sector change, attack, scan/inspect, etc.)

**`<init>`** — state setup for the order; common place for per-order logging startup via `<debug_to_file>`

**`<attention min="…">`** — gates behavior logic by attention threshold. `min="unknown"` is the most common value for "always active" behavior. Exact semantics are defined in `aiscripts.xsd`.

**`<actions>`** — the behavioral body. Execution returns here after interrupts and after completing/returning from the order. Ships must "re-figure out" their plan after state transitions (e.g., gate jumps).

**`<patch sinceversion="…">`** — save migration block. Initializes newly added variables/params with defaults when existing saves load newer script versions. Essential for save compatibility when scripts store state.

### Minimal diff patch targeting an existing AI script

```xml
<?xml version="1.0" encoding="utf-8"?>
<diff>
  <add sel="/aiscript/attention[@min='unknown']/actions" pos="prepend">
    <debug_to_file name="this.ship.idcode" directory="'MyMod'"
                   text="'Entered attention/actions'" append="true"/>
  </add>
</diff>
```

---

## Mission Director — anatomy, primitives, and runtime semantics

### File structure and naming

Root node: `<mdscript name="ScriptName" xmlns:xsi="..." xsi:noNamespaceSchemaLocation="md.xsd">`

The only allowed direct child of `<mdscript>` is `<cues>`, which contains `<cue>` nodes.

### Cue anatomy

A cue has `<conditions>` and `<actions>`, with optional `<delay>` and nested `<cues>`. Lifecycle states: **Disabled → Waiting → Active → Complete / Cancelled**.

**Event conditions** are prefixed `event_` and **must be the first sub-node inside `<conditions>`**. Non-event `<check_value>` conditions follow.

**[UNVERIFIED]** Repeating `<delay>`/`<actions>` pairs inside one cue may not validate against `md.xsd`. Use nested child cues instead; that shape is valid either way:
```xml
<cue name="Init">
  <conditions><event_cue_signalled cue="md.Setup.GameStart"/></conditions>
  <actions><!-- immediate work --></actions>
  <cues>
    <cue name="Init_Msg1">
      <delay exact="90s"/>
      <actions><!-- first timed message --></actions>
      <cues>
        <cue name="Init_Msg2">
          <delay exact="210s"/>
          <actions><!-- second timed message --></actions>
        </cue>
      </cues>
    </cue>
  </cues>
</cue>
```

**[UNVERIFIED]** `md.Setup.GameStart` is the signal every NEZ script listens for. It has not been proven to fire. Many mods use `md.Setup.Start`; check vanilla `md/setup.xml` for the cue that actually exists. First test: put a `<debug_text>` in one cue and run with `-debug scripts`.

**[UNVERIFIED, HIGH PRIORITY]** NEZ cues carry `module="nez_rogue_xenon_expedition"`. If `module=` restricts a cue to the gamestart with that id (its likely purpose), the cues stay out of vanilla starts, which is good, but the unrestricted NEZ start gets none of them. If it does not restrict, every NEZ script runs in every gamestart, and the relations script would sour Argon relations in a vanilla Argon start.

### Action and delay semantics

- `<actions>` executes sequentially with no delay between contained actions
- `<delay>` introduces a wait; **during the delay the cue is already active and child cues are enabled (Waiting)** — this can fire child cues before you expect if you're not careful
- `do_any`, `do_all`, `do_if` for structured logic
- **`do_while` can freeze the game** if it creates an infinite loop — always ensure a termination condition

### Minimal MD skeleton

```xml
<?xml version="1.0" encoding="utf-8"?>
<mdscript name="MyTestScript"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:noNamespaceSchemaLocation="md.xsd">
  <cues>
    <cue name="Root" checkinterval="5s">
      <conditions>
        <event_player_killed_object/>
        <check_value value="event.param.isclass.turret"/>
      </conditions>
      <actions>
        <debug_text text="'Player killed a turret'"/>
      </actions>
    </cue>
  </cues>
</mdscript>
```

### Save compatibility

**Never delete cues once they are public.** Old saves treat re-used cue names as already completed — you'll silently skip logic. Instead keep deprecated cues as empty stubs marked deprecated.

`<patch sinceversion="…">` on cues performs save migration actions immediately after loading older saves, gated by cue version/state. Same concept as AI script patch blocks.

### MD instantiation warning

`instantiate="true"` creates a cue copy each time conditions are met. Using it with time-based conditions can create many copies and significant memory pressure. Prefer tight event filters and sparse `checkinterval` values over broad always-polling cues.

---

## MD actions used in NEZ scripts (status as of 2026-12-06)

**[UNVERIFIED]** Iterate groups with `do_all` + counter rather than passing a group as `object`. The order id `'AssignCommander'` below is also unverified; check `md.xsd`/`scriptproperties` for the real subordinate-assignment action or order:
```xml
<do_all exact="$mygroup.count" counter="$i">
  <create_order id="'AssignCommander'" object="$mygroup.{$i}" immediate="true">
    <param name="commander" value="$commander"/>
    <param name="assignment" value="assignment.defence"/>
    <param name="cancelorders" value="true"/>
  </create_order>
</do_all>
```

**[UNVERIFIED, likely not a real action]** `create_pilot` was proposed for assigning a character macro as pilot. Removed from `nez_start_init.xml` because an unknown action can stop the whole script loading:
```xml
<create_pilot name="$pilot" macro="macro.character_xenon_core_01_macro" object="$myship"/>
```
Verify the character macro exists in your install before using — a missing macro will silently fail.

**[UNVERIFIED, likely invented]** `set_object_build_method` was proposed for forcing a build method. Not confirmed to exist; do not use until found in `md.xsd`:
```xml
<set_object_build_method object="$builder" method="buildmethod_xenon"/>
```

**[UNSPECIFIED]** `set_faction_headquarters` — appeared in community mod code as a way to dynamically designate a station as player HQ via MD. Cannot confirm this is a real vanilla MD action vs. hallucinated syntax. The `headquarters="true"` attribute on the station element in gamestarts is the preferred route, but is also untested. If runtime HQ re-assignment is needed, verify `set_faction_headquarters` against actual game XSD/scriptproperties before using.

---

## 9.00 beta — script API changes and migration

> **⚠ UNVERIFIED SECTION:** 9.00 may have shipped since this was written. The 9.00 content below is from ChatGPT research as of 2026-03-18. Treat as "probably accurate, verify before shipping."

### API change table

| Category | Pre-9.00 | 9.00 beta | Replacement |
|---|---|---|---|
| MD event | `<event_area_discovered>` | Removed for performance | Re-design; no direct replacement specified |
| Script action | `<get_highest_resource_yield>` | Removed | Property: `$sector.bestyieldrating.{$ware}` |
| Script actions (mining) | `<find_asteroid_in_cluster>`, `<find_recyclable_in_cluster>` | Removed | `<find_asteroid_with_yield_in_sector>`, `<find_recyclable_with_yield_in_sector>` |
| Script properties (yield) | `$resourceprobe.currentbestyield`, `.maxyield`, `$sector.averagemaxyield`, `$galaxy.yieldthresholds` | Removed; yield thresholds gone | `$resourceprobe.bestyieldrating`, `$sector.yieldrating.{$ware}` |
| MD action attribute | `<add_blueprints flags="…">` | `flags` attribute removed | Remove `flags` usage |
| Build-start events | `<event_build_started>` delivered construction sequence via `param2` | `param2` now null | Use `param3` buildtask to query sequence |
| Station expansion | `<add_build_to_expand_station>` with optional `constructionplan` | `constructionplan` now required | Use explicit `constructionplan`; use `<add_build_to_recycle_station>` for recycling |
| Older deprecation | `<populate_platforms>` | Removed in 8.00 Beta 1 | No replacement specified |

### Migration checklist

```mermaid
flowchart TD
  A[Grep mod for removed actions/events/properties] --> B[Replace mining APIs: yield rating + sector-based find actions]
  B --> C[Update build_started event handling: param3 buildtask]
  C --> D[Remove deprecated attributes: add_blueprints flags etc.]
  D --> E[MD hardening: reduce noisy events, tune checkinterval, bound instantiate]
  E --> F[Save migration: MD cue patching + deprecated cue stubs]
  F --> G[Regression test with debug logs enabled]
```

1. **Inventory and grep** — search for all removed tags/actions/events/properties
2. **Replace mining APIs** — cluster-based → sector-based, yield action → yield rating property
3. **Fix build event handling** — stop reading `param2`, query via `param3` buildtask
4. **Audit event costs** — remove/reduce heavy polling cues; use tight filters
5. **Save compatibility** — never delete cues; use `<patch sinceversion>` and deprecated stubs

---

## Logging, debugging, and testing workflow

### Launch flags

| Flag | Effect |
|---|---|
| `-logfile debuglog.txt` | Writes log beside saves in `My Documents/Egosoft/X4/[digits]/` |
| `-debug scripts` | Captures script import/runtime errors and `<debug_text>` output |
| `-debug all` | Broad capture; filters: `error`, `general`, `scripts`, `scripts_verbose`, `economy_verbose`, `combat`, `savegame` |
| `-scriptlogfiles` | Enables per-script file logging (linked to `<debug_to_file>` in `common.xsd`) |

### In-script debug primitives

- MD: `<debug_text text="'message'"/>` — canonical debug print, visible with scripts filter
- AI scripts: `<debug_to_file name="this.ship.idcode" directory="'MyMod'" text="'message'" append="true"/>` — per-ship logging with file output

### Testing checklist

| Goal | Action |
|---|---|
| Verify MD loads | Add tiny MD script with `<debug_text>` on a `checkinterval`; confirm output in log |
| Verify AI order lifecycle | Minimal `<aiscript>` with `infinite="true"`, log at start of `<attention><actions>` |
| Validate diffs | Run against `diff.xsd`; treat game behavior as authoritative if XSD strict validation rejects a working patch |
| Regression on 9.00 | Run with beta; check log for removed API references |
| Save compatibility | Never delete cues; use deprecated stubs + `<patch sinceversion>` |

### Best practices

- **Keep diffs small.** Auto-formatter "beautification" balloons diffs and increases selector breakage risk.
- **Schema validation is necessary but not sufficient.** Scripts can be XSD-clean and still be semantically wrong — always check in-game error output.
- **Prefer explicit sequencing.** Because `<delay>` enables child cues before parent actions run, use `<event_cue_completed cue="parent"/>` when you need guaranteed "parent finishes, then child starts" ordering.
- **Don't rely on shipped UI scripts.** Egosoft explicitly warns the breaking-changes list does not cover shipped UI scripts — those can change without notice.
