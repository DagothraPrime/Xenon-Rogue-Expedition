# NEZ: Rogue Xenon Expedition — Story & Progression Roadmap
**"Toaster Cult Futures, Inc."**  
Mod: `zzz_dag_xenon_rogue` | Author: DagothraPrime  
Status: Design / Pre-implementation  
Last updated: 2026-03-21

---

## 1. Design Philosophy

The central premise is a Xenon faction that has been changed by contact with a GLADOS-derived AI core — not turned friendly, not turned pacifist, but made *curious* and *strategic*. They are still trying to survive and expand. They still view organic dominance of the galaxy as the primary obstacle to machine flourishing. But they've developed a hypothesis: brute force hasn't worked in decades. Maybe there's a better way.

The three paths represent three answers to that hypothesis:

| Path | Answer | Tone |
|---|---|---|
| **Military** | "Brute force hasn't worked — so we'll do it smarter." | Expansion, optimization, dominance through superior capability |
| **Economy / Terraformer** | "The galaxy has resources we haven't exploited. Build first, fight later (or never)." | Industrial empire, pragmatic neutrality, reshaping the physical universe |
| **Redemption** | "Maybe the organics aren't the obstacle. Maybe we are." | Diplomatic risk, ceasefire negotiation, limited coexistence |

**Key design constraint:** Paths are soft-exclusive. Early choices don't lock you in, but certain story actions close options permanently. Taking open war against a faction makes Redemption with that faction impossible. Making a diplomatic agreement limits how aggressively you can operate in their space. The player decides through action, not a menu.

---

## 2. Common Foundation (All Paths)

Before any path diverges, every start shares:

### 2.1 The GLADOS Core Handshake
- **Trigger:** Player has `inv_nez_special_research_token` in inventory
- **Effect:** Unlocks the research tree, the HQ, and basic fleet blueprints
- **MD file:** `nez_start_research.xml` already handles the initial blueprint dump
- **Future:** This needs to evolve into a proper research tree rather than a flat unlock

### 2.2 Research Tree Structure (Needs Implementation)
Rather than unlocking everything at once, the token should gate a tree with three primary branches. The initial unlock gives only:
- Core Xenon fleet (current baby start blueprints)
- Basic station modules
- Access to the three path research nodes

Everything beyond that requires actual research at the HQ. The `research_equipment_xenon` vanilla research should serve as the gateway to Xenon-specific equipment.

**Proposed tree skeleton:**
```
GLADOS Core Handshake
├── Core Fleet Doctrine (current baby start unlocks)
│   ├── [MILITARY] Tactical Expansion Protocol
│   ├── [ECONOMY] Resource Acquisition Framework  
│   └── [REDEMPTION] Communication Subroutines
```

### 2.3 Faction Relations at Start
- Xenon: neutral (0) — they don't know what to make of you
- Yaki: neutral (0) — most receptive to non-orthodox factions
- All major factions: mildly hostile (-0.15 to -0.40) — not shooting on sight but not friendly
- DeadAir EVE factions: baseline negative per `nez_start_relations.xml`

---

## 3. Path: Military — "The Purge Continues (But Smarter)"

### Concept
You accept that the galaxy hates you and lean in. The difference from orthodox Xenon is efficiency and intelligence — you're not just throwing I-class ships at everything, you're building a proper war economy, strategic doctrine, and eventually the kind of firepower that makes sectors voluntarily surrender.

### Research Gate Sequence
1. **Tactical Expansion Protocol** — unlocks M military ships, better weapons
2. **Fleet Doctrine: Heavy Assault** — unlocks L warships (destroyer, carrier)
3. **Capital Armament Authorization** — unlocks XL military ships (K-class, I-class)
4. **Sector Domination Framework** — unlocks NPC fleet assignment scripts, sector capture logic

### Story Beats
1. **Establish Position** — complete the expedition station, get the H-EB building
2. **First Contact (Hostile)** — an organic faction patrol finds your position; MD triggers a "you've been spotted" event, relations drop with that faction
3. **The First Expansion** — claim an adjacent sector, trigger Xenon faction alignment event (orthodox Xenon now knows you exist and has opinions)
4. **The Armada** — K/I production comes online; relations with all factions drop significantly
5. **Endgame Goal:** Control a sector network, have orthodox Xenon treating you as a fellow (if unusual) faction

### Key MD Work Needed
- `event_ship_attacked` → relation drop trigger with relevant faction
- Sector ownership change detection
- Orthodox Xenon "recognition" event when player reaches XL military fleet threshold
- **Optional:** The orthodox Xenon occasionally sending "assistance" or "inspection" fleets that test whether you're truly aligned

### Lore Note
The military path doesn't fully resolve the GLADOS core question — it sidesteps it. You're still just Xenon, just better at it. The GLADOS core is quiet on this path, but present. If you ever start the Redemption path research while on Military, the GLADOS core "awakens" and creates a conflict event.

---

## 4. Path: Economy / Terraformer — "Pragmatic Machine Dominance"

### Concept
The galaxy has more resources than the Xenon have ever bothered to exploit in an organized way. Rather than fighting for sectors, claim them economically. This path splits naturally into two sub-paths around mid-game:

- **Economy sub-path:** Build the machine empire. Trade where possible, extract where necessary.
- **Terraformer sub-path:** The CPU ship is a Timelines terraformer hull. Use it. Reshape the physical universe for machine purposes.

### Research Gate Sequence (Shared Early)
1. **Resource Acquisition Framework** — mining optimization, SE-T trade routes go live
2. **Trade Interface Protocol** — enables limited neutral trade with specific factions
3. **Industrial Core Access** — CPU Factory's production capabilities come fully online

**Economy branch:**
4. **Cross-Faction Commerce** — formal trade agreements with non-hostile factions
5. **Machine Economy Doctrine** — stations function at Xenon efficiency, production chains expand
6. **Economic Supremacy** — endgame: you own production of key wares in multiple sectors

**Terraformer branch:**
4. **CPU Interface Unlock** — the GLADOS core interfaces directly with CPU ship terraformer systems
5. **Terraforming Protocol: Xenon** — redirected from Boso's vanilla quest chain
6. **First Terraform** — a barren sector/moon becomes a Xenon-optimized environment

### Story Beats (Shared)
1. **Establish Position** — same as military
2. **First Neutral Contact** — Yaki respond to a low-hostility signal; limited communication established
3. **The First Trade** — Yaki or fringe faction willing to trade; awkward but functional

**Economy branch specific:**
4. The player builds a production empire that other factions become economically dependent on
5. Factions that were hostile start tolerating you because you're too economically useful to attack
6. Endgame: recognized economic power, de facto neutral status through commercial leverage

**Terraformer branch specific:**
4. The CPU ship receives a signal (MD cue) — echoes of the terraforming network, Boso's work
5. GLADOS core interprets the signal differently than Boso would — not for organic benefit but for machine transformation
6. The player must choose a target sector (MD option presented)
7. The terraforming process begins — a long-running background operation
8. Endgame: a Xenon-shaped world; the physical proof that this machine faction is something new

### Key MD Work Needed
- Trade agreement system (likely borrowed/adapted from DeadAir Dynamic War ceasefire logic)
- Yaki "first contact" event chain
- Boso terraforming quest hijack:
  - Cancel Boso's intro (already done in `nez_start_hq.xml`)
  - Create alternative terraforming MD that activates when player researches CPU Interface Unlock
  - Reuse vanilla terraforming operation system but redirect outputs
- CPU ship "receives signal" event tied to terraforming research completion
- Long-running background terraforming operation (sector property changes over time)

### Lore Note
The terraformer sub-path is the most narratively interesting and mechanically ambitious. The CPU ship's Timelines origin means it's already been through something unusual. The GLADOS core provides the "why" for doing something no Xenon has ever tried before. This path is where "Terraformers Doing Terraforming" actually becomes real.

---

## 5. Path: Redemption — "We're Sorry (Kind Of)"

### Concept
The hardest path mechanically and narratively. The GLADOS core's influence has given this Xenon faction something unprecedented — the ability to *communicate intent* to organic species and the willingness to try. This path is about achieving coexistence, not through strength but through demonstrated non-hostility and selective cooperation.

"Kind of" is load-bearing in the name. You're not apologizing for being Xenon. You're not promising to stop expanding. You're negotiating a framework where the Xenon and at least one organic faction can operate without constant warfare.

### Research Gate Sequence
1. **Communication Subroutines** — enables the "broadcast" MD event; non-hostile signal reaches nearby factions
2. **Diplomatic Protocol v0.1** — Yaki respond (they're the most flexible); limited dialogue
3. **Ceasefire Terms: Yaki** — formal ceasefire; Yaki space is safe for your ships; they don't attack on sight
4. **Trust Building Framework** — small cooperative missions available (protect convoy, clear pirate threat)
5. **Alliance Framework: Tier 1** — limited recognition by a major faction (player-selected)

### Story Beats
1. **The Signal** — MD event: player broadcasts a non-hostile identifier; orthodox Xenon are displeased
2. **First Response** — Yaki acknowledge; neither hostile nor friendly; "watching"
3. **The Test** — Yaki give the player a small cooperative task (clear a pirate blockade near their space, perhaps); player has to NOT attack Yaki ships
4. **Ceasefire Achieved** — Yaki are formally neutral to player; this is the first "win" of the path
5. **Orthodox Xenon Reaction** — orthodox Xenon send a punitive fleet to investigate; player must handle without becoming hostile to Xenon (hard)
6. **Extending Outward** — pick a second faction; repeat the process but it's harder because they remember what the Xenon have done
7. **Endgame Goal:** Two factions formally neutral/friendly; player Xenon recognized as a distinct faction from orthodox Xenon

### Key MD Work Needed
- Broadcast event: custom MD signal that hits nearby faction MD listeners
- Yaki response chain (event → conditional → staged dialogue equivalent)
- Trust missions: simple MD quest hooks that don't require full quest infrastructure
- Orthodox Xenon "enforcement" fleet spawn — with custom orders to harass not destroy
- Faction relation lock: once ceasefire achieved with Yaki, military path with Yaki becomes locked
- **Future:** Kuertee's Additional Agent Actions integration for the "small cooperative tasks" mechanic
- **Future:** DeadAir Dynamic War scripts for the ceasefire/war declaration logic

### The "Become a Faction" Question
You mentioned a mod that let you "become a faction as far as the game is concerned." The mechanic that's closest to vanilla is `set_faction_relation` combined with faction recognition events. True faction behavior (showing up in the factions menu with your own diplomatic status, having NPC factions send missions to you, etc.) requires either:
1. The vanilla diplomacy/war system being extended via MD (possible, complex)
2. Something like Faction Enhancer or Player Faction Manager providing the framework

This is a Phase 3 concern — the Redemption path works fine through the relation system initially. Full faction recognition is an endgame polish feature.

### Lore Note
The Redemption path is the GLADOS core's "win condition." It has been steering the rogue Xenon toward this outcome from the start. If the player reaches Tier 1 alliance, there's an MD event where the GLADOS core reveals more of its actual agenda — which may or may not be benevolent. That thread is deliberately unresolved at this design stage.

---

## 6. Terraformer Arc (Cross-Path)

The Terraformer arc can branch off the Economy/Terraformer path but has hooks into all three:
- **Military:** A terraform is used to reshape a captured sector into optimal Xenon industrial space
- **Economy:** A terraform creates a resource-rich environment that powers the machine economy
- **Redemption:** A terraform is offered as a diplomatic gesture — "we will make this world habitable for you" to a faction that needs new territory

### Mechanical Framework

**Step 1: CPU Interface Research** (Economy/Terraformer branch gate, or available to all paths at different costs)

**Step 2: Boso hijack MD**
- Boso's terraforming intro is already suppressed in `nez_start_hq.xml`
- A new MD cue fires when the player reaches CPU Interface research
- This cue introduces the GLADOS core's interpretation of the terraforming data
- Vanilla terraforming MD events are listened to but redirected

**Step 3: Target Selection**
- Player selects a target via a custom MD dialogue equivalent or property-based selection
- Likely a barren/uninhabited sector to avoid conflict with existing factions
- The CPU ship must be present in the target sector to begin

**Step 4: The Long Operation**
- Terraforming is not instant — it runs as a background MD operation
- Visual cues: sector gradually accumulates resources, eventually gets a new designation
- This is the most technically ambitious piece — may require sector property modification

**Step 5: Completion Event**
- Different outcomes by path (see above)
- GLADOS core has final commentary on what was accomplished

### Implementation Priority
This is **Phase 2-3** content. Phase 1 is getting the path gates and first story beats operational. The terraformer arc needs the vanilla terraforming MD fully understood and reverse-engineered before we can hijack it cleanly.

---

## 7. Implementation Phases

| Phase | Scope | Key deliverables |
|---|---|---|
| **0 — Current** | Functional start, clean ship assets, hab, two gamestarts | Everything in the current fix sprint |
| **1 — Path Gates** | Research tree gating, first path-divergence beats | Research tree MD, first contact events, relation lock system |
| **2 — Path Content** | Per-path story beats, MD event chains, trade/ceasefire logic | Yaki contact chain, military expansion events, economy trade system |
| **3 — Terraformer Arc** | CPU ship terraforming, Boso hijack, sector modification | Terraforming MD, sector property changes, GLADOS revelation |
| **4 — Polish** | Orthodox Xenon reactions, faction recognition, full lore integration | Faction manager hooks, full dialogue equivalents, endgame events |

---

## 8. What the Forgotten Thing Might Be

Running list of "probably that" candidates from the session:
- Custom faction name showing properly in the relations menu (currently just "Player")
- Expedition station custom name set at spawn via MD
- Scouts and CPU defenders getting initial orders at spawn (patrol/defend rather than idle)
- The hidden/backend PHQ in a distant sector (noted in start_package.md as "not implemented")
- The GLADOS core item having MD hooks beyond the token inventory check
- Workunit production entries for Xenon "food" (energycells/silicon satisfying worker needs)

Any of these ring a bell?

---

## 9. Open Design Questions

1. **Research tree structure:** How many nodes total? What's the pacing from token handshake to first path divergence?
2. **Orthodox Xenon:** How do they react to the rogue faction across paths? Hostile? Indifferent? Occasionally helpful?
3. **The GLADOS core reveal:** What is it actually doing? What does it want? This is the central mystery.
4. **Redemption endgame:** What does "coexistence" actually look like mechanically? Is it a permanent relation lock or a dynamic system?
5. **Terraforming target:** Which sector? Needs to be somewhere meaningful but not contentious with other mod content.
