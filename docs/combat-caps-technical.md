# 9 Kings combat caps: what the game really computes

*Findings from a static analysis of 9 Kings' compiled game code, December 2026.*

*Player-friendly version: [combat-caps.md](combat-caps.md).*

## 1. The question

9 Kings stats can grow far past any sensible size. Plot popups show HP and damage at E40, E100 or even E300. Players kept noticing a mismatch:
- units showing E21 to E91 HP die in a few hits;
- a tower showing E12 damage seems to hit no harder than one at 1e9.

This investigation set out to answer, from the game's own code:

1. **Damage.** Is per-hit damage capped, at what value, and where in the pipeline?
2. **HP.** Is there an HP cap, and why do units with enormous displayed HP die quickly?
3. **Spawns.** How are spawned units' stats derived, the Reactor in particular? Can spawned units go above the HP cap?
4. **Bypasses.** Do any effects bypass the cap: Weakspot, Carnage, Combustion, Smite, instakills and the rest?
5. **Platforms.** Do mobile and Steam behave differently?
6. **Endings.** Can a multiplayer battle time out, and how do battles end, stalemates included?

Community claims tested along the way:
- "Damage is capped at about 1e9 per hit."
- "Around 1e25 HP, 1e9 hits stop registering because of floating-point spacing."
- "Reactor can spawn troops above the HP cap."
- "Buildings can only be enchanted through a rare effect."
- "Weakspot applies after the damage cap."
- "Warlord banners give at most 5e8 HP."
- "Carnage tops out at 10 stacks and Combustion at 5."
- "Steel Coat caps at 99."

## 2. Method

**Build analysed.** Android 1.1.1, build 80, package `com.playdigious.ninekings`, arm64.
- All three APK splits (base, `config.arm64_v8a`, `UnityDataAssetPack`) pass Android v2/v3 signature verification.
- They are signed with the Google Play App Signing certificate (SHA-256 `50796d37abe8de5bcc4eeb8dc335cca286c426cd63c097225190e16b1e03ea2b`), so they are unmodified.

**Engine.** Unity 6000.3.8f1, IL2CPP (arm64 `libil2cpp.so`), metadata version 39. The metadata is not encrypted.

**Tools.**
- **Cpp2IL**, built from source; it supports metadata v39. It produced a type dump with field offsets and method RVAs, plus an ISIL dump: per-method disassembly and lifted code with resolved call names.
- **Il2CppDumper** was tried first but supports only metadata ≤ v31.
- **Custom Python scripts:**
  - extract a method's disassembly and annotate branch targets from an RVA index;
  - map virtual addresses to ELF file offsets;
  - resolve IL2CPP metadata-usage slots (TypeInfo / MethodRef) through the metadata registration;
  - scan raw stores and loads to a field offset;
  - parse Unity serialized objects without type trees.
- **UnityPy**, to read assets.

**Verification process.**
- Each area went to an analysis agent working from the disassembly.
- Each set of findings then went to a separate agent instructed to *refute* it from the raw instructions.
- A final critic looked for gaps.
- The most consequential claim, ghost Reactor rays (§7), got a dedicated second round: four independent lenses, each with its own refuter.
- Only findings that survived, or were corrected, are reported here.

**What this document contains.** Formulas, data values, class and method names, and function addresses (RVAs in the Android 1.1.1 arm64 `libil2cpp.so`) so others can check the findings. It contains no decompiled source code.

**Evidence tiers used below:**

| Tier | Meaning |
|---|---|
| **Code** | AArch64 instructions read and independently re-checked |
| **Code (names)** | From lifted code with call names only, not traced instruction by instruction |
| **Data** | Values read from serialized assets |
| **Sim** | A re-implementation of decompiled logic, run at chosen frame rates and game speeds |
| **Inference** | Reasoning from the above |

**Platform note.** The iOS build is FairPlay-encrypted and was not examined; it is assumed to be compiled from the same project. The Android client sends multiplayer version `"1.0.5"` (§12). Every cap value matches the community fan reference written for Steam 1.0.5 (9/31/51/99.999, 1e9, 99, 49).

---

## 3. Summary of findings

| Topic | Finding | Tier |
|---|---|---|
| Damage per hit | Every incoming hit is clamped to **1,000,000,000** by the *receiving* unit. The target's received-damage multiplier is applied **after** the clamp: Weakspot ×(1 + stacks/2), exposed base in a base stalemate ×4. A raw hit of +Infinity (instakill) skips the clamp. | Code |
| Max HP in combat | **1e9** for every unit except Reactor troops. Combat stats are rebuilt and clamped at each wave start. Displayed HP comes from separate, uncapped getters. | Code |
| Overheal | Warlord banners, Reinforce (≤ 3× max) and Walls give bounded overheal. **Heartvine has no ceiling**: it heals by the Treant's uncapped attack value. All overheal resets at the next wave. | Code |
| Reactor | Its troops are built from the Reactor's **displayed** stats with caps disabled: uncapped HP, no attack-rate floor. Rays per attack = the **viewer's** Jack of Rainbows card count, including for an opponent's (ghost) Reactor. | Code |
| Other spawners | All capped | Code |
| Cap bypasses | Weakspot and base exposure multiply after the clamp. +Infinity hits skip it. Nothing else does: Carnage, Combustion, Smite, Static, Venom, Frost, reflects and stalemate are all clamped. | Code |
| Attack rate | Caps are 9/s (Hourglass, Reactor), 31/s (troops) and 51/s (buildings). The scheduler advances the next-attack time twice per attack, so effective rates are about **45% of each cap** (~4.1 / ~14.1 / ~23.2 per game second). | Code + Sim |
| Speed → damage | Speed converts to damage only past **99.999** uncapped hits/s. Speed between the real cap and 99.999 is wasted. | Code |
| Stalemate | Starts at 180 s (multiplayer) / 300 s (single player) of game time. Every second each troop takes 2% of its **current** HP, clamped like any hit. Buildings are exempt. | Code |
| Timeout / draw | **Neither exists** in battle | Code |
| Mobile vs Steam | No platform-specific combat code. Battles are simulated on the viewer's device. Frame rate and game speed affect how many separate hits fast attackers land. | Code + Sim |

---

## 4. The per-hit damage cap

### 4.1 The damage pipeline: `Entity.Damage` (RVA 0x3362C14)

Every hit on a troop, base target or wall passes through this function. In order:

1. **Early exits.** No PlayData, not alive or disposed, or `InvisibleForEnemies` → return −1.
2. **Hit text.** `shown = max(raw × R, 1)`. This uncapped value goes to the floating damage number.
3. **Clamp.** `capped = (raw == +Inf) ? +Inf : clamp(raw, 0, StrengthCap)`, with `StrengthCap = 1e9` (WaveOptions +0x114, read at 0x3362E20; clamp at 0x3362E94–0x3362EAC).
4. **Received-damage multiplier.** `d = max(capped × R, 1)`. `R = PlayData.m_ReceivedDamageMultiplier` (EntityData +0x60), normally 1. Every hit removes at least 1.
5. **Steel Coat.** If `m_SteelCoatPower ≥ 1`, one stack is consumed and `d = shown = 0`. This blocks any hit, including +Infinity and stalemate ticks.
6. **Victory-wave multiplier.** Otherwise `d ×= Wave.WaveDamageMultiplier`: 0.2 in single-player Victory waves, 1 everywhere else, including all of multiplayer.
7. **HP update.** `CurrentHP = max(CurrentHP − d, 0)`. Death occurs only when `CurrentHP == 0`. On a kill the function returns the pre-hit HP; otherwise it returns `d`.

**Where the cap lives.** It is applied on the **receiver**, for every attacker and every effect. A unit's attack stat is never capped (`set_attackStrength = max(Sanitize(v), 0.001)`): an E40 tower stores E40, but each target takes at most `1e9 × R`.

**Overrides:**
- `Building.Damage` and `Sporeling.Damage` return 0, so buildings never lose HP.
- `Ghost.Damage` (the `Ghost` troop class, not to be confused with multiplayer "ghost" opponents) returns −1.
- `CastleBase.Damage` returns the raw value and touches no HP; only the separate base *target* created on exposure can die.
- `Troop.Damage` adds spike reflection (§8) before calling the base.

**EnemyStrengthCap.** The settings also hold `EnemyStrengthCap = 1e9` (+0x11C), but nothing in Assembly-CSharp reads it, so enemy hits use the same `StrengthCap`. This was confirmed by a control-flow taint scan validated on known fields.

### 4.2 After-cap multipliers
- **Weakspot**: `EntityData.ApplyWeakspotDebuff` (0x3262A68).
  - Formula: `R *= 1 + WEAKSPOT_STACKS/2` (PolicyVariables +0x130).
  - One decree pick adds exactly one stack, and picks are unlimited (`RepeatableTimes = −1`).
  - It applies **once per unit per wave** (flag at EntityData +0xD0; reset when PlayData is rebuilt at wave start), using the stack count at that moment. The trigger is the unit first receiving Freeze or Venom stacks, or an Orchard root.
  - One stack makes a capped hit 1.5e9.
- **Base stalemate**: `PlayerBase.ExposeTarget` (0x33125B8). If both sides' base targets exist and the timed stalemate UI is not already active, both targets get `R = 4` (an overwrite, not a multiply): 4e9 per capped hit.

### 4.3 +Infinity hits (instakills)
A raw +Infinity skips the clamp. `max(HP − ∞, 0) = 0`, so the target dies unless a Steel Coat absorbs the hit or it is invisible to enemies. Sources:

- **Ruthless.** A King of Spells perk, and the only writer of `CASTLE_INSTAKILL_CHANCE` (PolicyVariables +0xF0).
  - Formula: `c' = clamp((1 + c)(1 + 0.05·level) − 1, 0, 1)`, so 5% per perk level.
  - Perk levels are not clamped to the asset's MaxLevel 3, and some perks add levels (Code (names)).
  - `CastleBase.StartCastleAttack` (0x335894C) selects +Inf when `Random < chance` (FCSEL at 0x3358AE4). Treant grass rolls the same chance.
- **Boss exemption.** `Core.Entities.Boss` and its subclasses are exempt only at some call sites: `Entity.Explode`, the castle attack coroutine, Citadel, and the grass roll. Bastion and Wat pass +Inf through with no Boss check.
- **Single-player bosses.** Greed, Joker and Chaos call `Damage(+Inf)`.
- **Propagation.** A +Inf killing blow makes Combustion splash infinite (0.2 × ∞). A Smite ray triggered by a received +Inf hit is also infinite.

### 4.4 Not caps
- **Crits, the first-hit multiplier and catch-up counts.** All enlarge the raw hit before the clamp. The crit multiplier is clamped to `CritMultiplierCap = 999` and crit chance to 1.
- **SafeMath.** NaN or ±Inf → 1e300, and values above 1e300 → 1e300 (constant at VA 0x1133A00). `CapLong` clamps whole-number stack counters at 1e16. This is almost certainly the "1E+16 bearer cap" the fan reference lists for Frost.

---

## 5. The HP cap

### 5.1 How combat HP is built
- **When.** At every wave start, `Entity.Wave_Begin` (0x33648BC) calls the virtual `GetPlayData(false)`, then sets `CurrentHP = PlayData.m_MaxHP` (0x3364A2C).
- **`Entity.GetPlayData`** (0x3364CA4) computes `maxHP = waveBoost.HP × config.MaxHP × (clusterSize + 1)` and constructs an `EntityData`.
- **The `EntityData` constructor** (0x3262624) sets `m_HpCap = isEnemy ? EnemyHPCap : HPCap`, both 1e9 (raw-offset reads at 0x3262704–0x326273C).
- **`set_maxHP`** (0x3261E34) computes `SafeMath.Clamp(v, min(0.001, cap), cap)`.
- **`disableCaps = true`** sets `m_HpCap` and the walk-speed cap to `double.MaxValue` and the attack-delay cap to 0 (0x3262838–0x3262848). Crit and stack setters still clamp.

**Display is separate.**
- `Entity.GetMaxHP` (0x3359638) = `SafeMath.Multiply(HPBoost, config.MaxHP)`, with no cap, saturating at 1e300.
- `Troop.GetMaxHP` (0x338B300) multiplies once more by `TROOPS_MAX_HP_BOOST` without sanitizing. It can therefore exceed 1e300, which is likely why some screens show values like 5.2E+301.

**Result.** Displayed HP above 1e9 has no combat effect for normal units, on either side, ghosts included. That explains the community reports of E21–E91 HP units dying to roughly 1e9 hits.

### 5.2 Troop grouping (clusters)

Big plots are simulated as bundles: one battle entity stands for several troops. Its HP and attack are multiplied by the bundle size, then HP is clamped to 1e9 (§5.1).

**Bundle size (Code).**
- k comes from the plot's own physical troop count, `c = Min(T, 4999)`.
  - T is the plot's troop count, the number shown on the plot (`_inPlotCount` +0x194).
  - The cap is `KingdomAreaPhysicalTroopCap`, read by `get_TargetPhysicalTroopCount` at 0x32EF2F0.
- The thresholds:
  - k = 1 if c < 100;
  - k = 4 if 100 ≤ c ≤ 449;
  - k = 9 if c ≥ 450.
- k is always 1 for troop types with `canBeClustered = 0`. Only the player Boar and Raptor have it at 0; 64 of 66 troop assets are clusterable (Data).
- k is not based on a kingdom-wide count. `TroopCountExactThreshold` (250) is only read by the battle-bar UI. The `disableClusters` argument is never set by any caller.

**Two code paths build a plot's entities (Code):**

1. **Wave-end rebuild.** This is the normal state at the start of the next battle.
   - `KingdomArea.Wave_End` (0x3302248) removes every troop entity on the plot, then calls `TroopSo.Regen(c)` (virtual call at 0x33024A8).
   - `TroopSo.<RegenCoroutine>` (0x331DE08) spawns floor(c/k) full bundles, then c mod k **single** troops.
   - Thresholds: `CMP 0x64` at 0x331E048 and `CMP 0x1C1` / `B.LS` at 0x331E05C. The bundle size is written at 0x331E22C.
   - **Entities = floor(c/k) + (c mod k).**
2. **Top-up when troops are added** (`AddTroops` → `KingdomArea.<AddTroops_Internal>`, 0x330AA48).
   - It loops while `c − live ≥ 1`. Each pass spawns one entity holding `Min(k, missing)` troops (0x330AC54/0x330AC58; size written at 0x330ACA8).
   - Thresholds: `CMP 0x64` at 0x330AD1C and `CMP 0x1C2` at 0x330AD30.
   - Existing entities are never resized. The remainder becomes one smaller bundle, and earlier entities keep their size.

**History matters until the next wave end.**
- Troops added since the last wave end are appended in chunks sized by the new c, and earlier entities are not merged. Adds come from placing a card, spells, decrees, and battle-start effects such as Farm or Mercenary.
- Removals (`RemoveTroops`, 0x32F2DC0) drop whole entities from the end of the list and never split a bundle.
- Every wave end resets the plot to the rebuild layout.
- **Save load:** the card's starting troops arrive as singles, then a top-up to the saved count, clustered normally.
- **Multiplayer ghosts:** they are skipped at wave end (0x3302424). Instead the viewer's device rebuilds them with an instant top-up from the opponent's saved troop count, giving about F + ceil((c − F)/k) entities, where F is the card's starting troop count. (Inference: this assumes the instant top-up completes synchronously.)

**Mecha exception.** `FillFormationSpecifier` (0x3304A30) runs at battle start, and only when the plot holds Mechas. It merges 81 entities into one big Mecha, or 9 into a normal one. It counts entities, not troops. This is the only 81 anywhere in troop-related code. That it is old content comes only from names (`m_OldMecha*`, `zOLDMecha_*`).

**Scaling (Code).** HP, strength, crit chance (capped at 1), lifesteal and enchantment powers scale by the bundle size; attack delay, walk speed, crit multiplier and first-hit do not. The popup shows one troop's stats. Player projectile troops fire at `_additionalRangedEnemies + clusterSize` targets, each arrow carrying the full bundle strength; enemy and ghost troops get no fan-out.

**Community formula checked.** A Discord dataminer proposed `physical targets = 81 + ceil((Population − 81) / ClusterSize)`, with 4-bundles from 300 and 9-bundles from 1,800. It is **false** for Android 1.1.1.
- The thresholds are 100 and 450, not 300 and 1,800. No troop, kingdom or wave code compares against 300, 299, 1,800 or 1,799.
- No fixed block of 81 single troops exists.
- The formula has no 4,999 cap.
- What it gets right: the bundle sizes 1/4/9, and that a top-up's remainder becomes one smaller bundle.
- Its shape matches a top-up of a plot that already holds 81 singles (Inference).
- Other builds (Steam/PC, other mobile versions) were not examined. A graphics option `clusterSettings` (defaultcluster / cluster4 / cluster9) is written by `SetClustersSize` (0x30EB5CC), but nothing in this build reads it.

| Plot troops | Bundle size | Entities at battle start (after a wave-end rebuild) | Entities from one top-up of an empty plot | Discord formula |
|---|---|---|---|---|
| 99 | 1 | 99 | 99 | 99 |
| 100 | 4 | 25 | 25 | 100 |
| 299 | 4 | 77 | 75 | 299 |
| 300 | 4 | 75 | 75 | 136 |
| 449 | 4 | 113 | 113 | 173 |
| 450 | 9 | 50 | 50 | 174 |
| 600 | 9 | 72 | 67 | 211 |
| 900 | 9 | 100 | 100 | 286 |
| 1,200 | 9 | 136 | 134 | 361 |
| 1,500 | 9 | 172 | 167 | 436 |
| 1,799 | 9 | 207 | 200 | 511 |
| 1,800 | 9 | 200 | 200 | 272 |
| 4,999 | 9 | 559 | 556 | 628 |
| 6,000 | 9 | 559 (capped) | 556 (capped) | 739 |

The player's Boar and Raptor always field min(T, 4999) single entities.

**Still open:**
- The rebuild leaves its leftovers at the prefab's default bundle size. That default was confirmed to be 0 (single) only for the Soldier and Archer prefabs.
- A troop add during the ~1 s before a wave-end rebuild finishes might briefly leave extra entities until the next wave end (unconfirmed).
- None of this has been observed in play.

### 5.3 Floating-point limit
- HP is a 64-bit double. A 1e9 subtraction rounds away once HP > 2^83 ≈ 9.67e24. A 1.5e9 hit lasts until about 2^84 ≈ 1.93e25.
- This only matters for units that bypass the HP cap: Reactor troops (§7) and Heartvine-overhealed units (§6.2).
- In practice such units are unkillable by damage far earlier. HP from about 1e15 up can't be removed by capped hits in realistic time.

---

## 6. Current HP above max (overheal)

### 6.1 Bounded paths

| Path | Mechanism | Bound | Tier |
|---|---|---|---|
| **Warlord banner** (closure at 0x33AC5AC) | `add = 0.5 × warlord.maxHP(capped) × (ally.clusterSize + 1)`. `set_maxHP(maxHP + add)` is capped, but `CurrentHP += add` is **unclamped**. Attack: `+= warlord strength × (cluster + 1)`. | ≤ 5e8 per single troop, ≤ 4.5e9 per 9-cluster per banner. Linear growth. One banner per base-attack firing (WarlordSO base delay 4.5 s). No heal-block check, so it continues during a multiplayer stalemate. | Code |
| **Reinforce** | Forced regeneration through `Heal_Internal(force)`, min-bounded | ≤ 3× max (`ReinforceMaxHPMultiplier`), ≤ 50% of max per tick. Blocked in multiplayer stalemate. | Code |
| **Walls** (`Walls.CreateLayer`) | `CurrentHP +=` each WallMaker's **capped** max HP | n × 1e9 for n Wallmakers | Code |
| **Boar mount** (0x337738C) | Rider `CurrentHP` reset to capped max. Attack ×k and delay ÷k, where `k = boar.CurrentHP × 0.01 + 1`. | No HP overheal. Attack gain is moot under the receiver clamp. | Code |

**One slot per side.** Warlord banners and Treant grass share the single `PlayerBase.SetupAttack` delegate, so only one of them fires per side in a given wave. Setup order comes from a HashSet and was not determined.

### 6.2 Heartvine: unbounded overheal
Heartvine is a King of Nature **decree** (`Policies.Heartvine`), offered only with a Treant castle. Its `Apply` (0x32A9704) sets `HEARTVINE_ENABLED` (PolicyVariables +0x115).

- **Heal value.** Each Treant castle attack (`CastleBase.StartCastleAttack` → `Ent.Attack` 0x3359F34) creates a grass patch with `heal = damage = CalculateAttackDamage(...)`: attack strength × first-hit (first attack only) × crit. It is not clamped to 1e9; only the SafeMath 1e300 limit applies. The patch's damage is clamped per target as usual; the heal is not.
- **Ticks** (`Ent.Grass`, Data):
  - one immediate heal, then every 1.7 s (`EntGrassDelay`);
  - up to 15 patches at once (`MaxSimultaneousAttacks`), a new one per castle attack (EntSO AttackDelay 7.0 s base);
  - radius = ProjectileRange 2.0 × (1 + 0.15 × card level) × `AREA_DAMAGE_SIZE_BOOST`.
- **Revitalize.** `Entity.Heal_Internal` (0x3361B3C) multiplies heals on non-enemy targets by `2^REVITALIZE_STACKS` (unsanitized). Revitalize is repeatable without limit.
- **No ceiling.** With `force = HEARTVINE_ENABLED`, `CurrentHP = max(CurrentHP + hp, 0)` (FADD at 0x3361D74) has no upper bound.
- **Limits:**
  - all healing stops once the multiplayer stalemate starts (`StalemateManager.IsHealingBlocked`, 0x30A025C);
  - grass is deleted and HP reset at the next wave.
- **Ghosts.** A ghost Treant reads the opponent snapshot's PolicyVariables (`PolicyVariables.GetInstance(true)`, 0x32ABF3C), so it overheals ghost units on the viewer's device. Ghost-side targets probably skip Revitalize, because they are flagged IsEnemy (Inference).
- **Infinity → NaN** (Code for the path; reachability unknown):
  1. A patch created by a Ruthless +Inf castle shot heals by +Inf.
  2. A unit at +Inf HP then takes either an infinite hit, or any stalemate tick (∞ × 0.02 skips the clamp).
  3. Its HP becomes NaN. It can never die that wave, because death requires `HP == 0`.

  This needs Ruthless (King of Spells) and a Treant (King of Nature) on one side; whether a normal run allows that is unknown.

---

## 7. Spawned units

### 7.1 Reactor (Code)
- **Rays.** `Reactor.GetProjectiles` (0x3346128) returns `Wave.Data.JackOfRainbowCardsUsed × ReactorSO.RaysPerRainbowCard`.
  - `Wave.Data` is a static `GameplayData` (Wave static +0x8). The counter is GameplayData +0x16C, and RaysPerRainbowCard is 1 (Data).
  - The function has no side check and ignores its `levelDelta` argument.
- **Zero rays.** `Reactor.Attack` (0x33457D8) returns at 0x33458DC when the count is below 1: no ray, troop, animation or sound.
- **What counts.** `KingdomArea.PlaceCardFromHand` increments the counter when a card whose `Owner == JackOfRainbow (0x800)` is placed from hand onto a non-multiplayer-enemy plot (gate at 0x32FBD24).
  - Reactor and Gacha are themselves Jack of Rainbows cards (Data), so placing a Reactor counts.
  - The counter is restored from the player's own save on Continue (`GameplayManager.LoadGame`).
- **Ghost Reactors use the viewer's count.**
  - `Wave.Data` is written only at app start, run start and an aborted run start. Only one `GameplayData` is ever allocated, and no per-side GameplayData accessor exists.
  - GameplayData +0x16C has exactly three writers: the hand-placement increment, the player's own save restore, and a setter nothing calls. No reflection, JSON-populate or memcpy path reaches it.
  - The opponent's own count is downloaded in their snapshot but is used only by the enemy-board preview popup.
  - Result: a ghost Reactor fires one ray per Jack of Rainbows card **the viewer** has played this run. If the viewer has played none, ghost Reactors are inert.
  - Confidence: very high for the zero case; high for "N rays at count N", which rests on code reading and not a live match.
- **Troop cap.** Each ray spawns a random Rainbow troop while the static `Reactor.SpawnedTroops` is below `MaxTroops = 999` (Data).
  - The counter is shared by **every Reactor on both sides**.
  - It goes up per spawn and down through an on-dispose callback, so 999 limits Reactor troops **alive at once**, not the total per battle.
  - Each Reactor's `Wave_Begin` resets it to 0.
- **Troop stats.** `Reactor.ApplyReactorStats` (0x3345E84, the only caller of its kind) builds the troop's `EntityData` from the Reactor's **displayed** StatsSnapshot (virtual display getters) with `disableCaps = true` (0x3345F70), then sets `CurrentHP` to the uncapped max (0x3345FEC). So:
  - **HP:** no HP cap; up to about 1e300.
  - **Speed:** attack delay = 1 / displayed attack speed, with no type floor. With boosts, Reactor troops can attack at up to about 99.999 nominal, roughly 45/s effective (Inference). Walk speed is uncapped too.
  - **Still capped:** crit multiplier, crit chance and stack caps.
  - **Powers:** the Reactor's enchantment powers are copied into its troops.
  - **Hits:** outgoing hits are still clamped at the receiver.
- **Late spawns.** Troops spawned after any unit has the GoingToCastle job result are flagged IgnoredByEnemies. They are not counted toward keeping a base hidden and not added to the stalemate list.
- **Ghost Reactor stats.** The ghost's area is rebuilt from the snapshot, and its displayed stats are scaled to the uploader's saved values (`SetAreaStats` ratio boost), so ghost Reactor troops carry the uploader's displayed Reactor HP.

### 7.2 Warper (Code)
- **Two counters.** The static `CURRENT_MINION_QUANTITY` is for the viewer's side and `MULTIPLAYER_ENEMY_CURRENT_MINION_QUANTITY` for the ghost side, selected by `IsMultiplayerEnemy`.
- **Cap.** Each counter is compared with `WarperSO.maxMinionCap = 999` (Data, +0xA4), incremented per spawn and decremented when a minion dies. So there is a separate 999-alive pool per side, shared by all Warpers on that side.
- **Spawn spacing** is at least `spawnDelaySeconds = 0.1` s per Warper.
- **Minion stats** are the minion's own stats **plus** 0.5 × the Warper's (ratio boosts on HP, strength, walk speed and attack rate; `inheritedStatsRatio = 0.5`). The area boost, War Horns and the Warper-summons HP decree follow, then the 1e9 cap at wave start.

### 7.3 Everything else is capped (Code)
- **Wave-start spawns.** Units created through the virtual `Wave_Begin` go through capped `GetPlayData(false)`: Pagoda, Stronghold, Demon Altar, skeletons, `RespawnAsAlly` (Embalming), Great Hall champion, Blood boss imps, Boss Stone towers, Warper minions.
- **Mid-battle spawns.** Units created through `Troop.SpawnInBattle` are capped the same way: Splicer, Mangler, Slime, spore eggs, Gigafunghi, Abracadabra, Converter rats.
- **Converter** uses `disableCaps` only to build its display card (`GetSummonedTroopData`).
- **Dragons** (`DragonsDen.SpawnDragon`) have no EntityData or HP.
- **Summoner perk.** `Boost(1 + 0.1 × level)` on six stats, folded into `WAR_HORNS_BOOST`, applied before caps.

---

## 8. Effects and the cap

| Effect | Formula (asset values are Data) | Relation to the 1e9 clamp |
|---|---|---|
| **Carnage** (`Entity.Die` → `Explode`) | Dying unit's **capped** `m_MaxHP × 0.10 × ExplosionPower` (≤ 49). Radius = `clamp(0.9 × CARNAGE_AREA_SIZE_MULTIPLIER × AREA_DAMAGE_SIZE_BOOST, 0, 19)`, independent of stacks. Passes the dying unit's Combustion and Midas powers to victims. | Each victim clamps. At 1e9 HP, 10 stacks reach the cap (9 give 9e8). A Reactor troop reaches it with 1 stack. |
| **Combustion** (`RunCombustion` 0x3363A98) | `0.2 × d_kill × stacks` (≤ 49), where d_kill is the killing hit after clamp, R and Victory multiplier. Radius `(1.0 + 0.1 × (stacks − 1)) × AREA_DAMAGE_SIZE_BOOST`, uncapped: 1.4 at 5 stacks, 5.8 at 49. Hits the dead unit's side. Up to 1,024 colliders. | 5 stacks reach the cap from a 1e9 killing hit; 4 on a Weakspot victim; 25 in a single-player Victory wave. |
| **Smite** | On the damaged unit: ray = `0.1 × d × smitePower`. Smite power is not clamped to 49. Per-frame ray cap 9 per side (`playerSmiteRayCap = enemySmiteRayCap = 9`). Fires on stalemate ticks too. | Each ray clamps. 10 stacks reach the cap from a 1e9 hit. |
| **Static** | Flat `9 + 1 × (thunderPower − 29)` above the 29 cap, + `STATIC_ADDITIONAL_RAW_STRENGTH` (default 0) | Tiny |
| **Precision** | +1.0 first-hit multiplier per card, first attack of the wave only. An Hourglass consumes it on its silent first trigger. | Before the clamp |
| **Venom** | Flat per-tick damage = received venom (`VenomCap` 999) | Clamped |
| **Frost** | Freeze scales the attack delay *after* the type cap, so it always slows. Tick damage = received stacks × `FREEZE_DAMAGE_PER_STACK` (default 0). | Clamped |
| **Defender** | Retaliates with the value `Troop.Damage` returned | Clamped at the attacker |
| **Walls thorns** | `stacks/2 × raw` incoming | Clamped at the attacker |
| **Spike reflect** (`ENEMY_SPIKE_DAMAGE_PERCENTAGE`) | Would reflect `(p − 1) × raw` | **Never fires.** The default is 1.0, nothing writes it, and the gate needs > 1. |
| **Hourglass** | Same value to every enemy, with `author = null`: no reflection, Defender retaliation, thorns or Combustion author. The target's Smite still fires. If a Freeze, Venom or Thunder proc kills the current enemy, the rest of that pulse is skipped. | Clamped per target |
| **Hound** | `1 + 0.01 × digits(previous wave's TotalDamage)`. TotalDamage is clamped at 2,147,483,646, so the boost is ≤ ×1.10. Hound reads it before `KingdomArea.Wave_Begin` zeroes it. | Before the clamp |
| **Midas** | Gold rolls only | — |
| **Paladin** | `damageBoostToHpRatio = 1.0` | Display; combat HP capped |

### 8.1 Magic Bricks (enchanting buildings)
- **What it is.** A Rainbow **decree** (`Owner = JackOfRainbow`), not repeatable.
- **What it does.** `MagicBricks.Apply` (0x32AB7F0) sets `MAGIC_BRICKS_ENABLED` and creates **3 distinct random** enchantment cards from `[MidasTouch, Venom, Static, Adrenaline, Freeze, Combustion, Mantra]`.
- **How rare.** Policies have no rarity field. Each decree offer includes one Rainbow decree with probability `PolicyStoreSO.DefaultSpecialChance (0.18) × RAINBOW_CHANCE_MULTIPLIER` (default 1, raised by the Lucky perk), picked uniformly from eligible Rainbow policies. With all 18 eligible, that is about 1% per offer (Inference).
- **Eligibility** comes from each spell's `CanPlace`:

| Enchantment | Buildings |
|---|---|
| Steel Coat, Carnage | Reactor only, with Magic Bricks |
| Combustion, Static (the same pattern for Midas, Adrenaline, Freeze, Precision, Smite: Code (names)) | Offensive BuildSo except Castle, Cemetery, Spire, Repeater, with Magic Bricks |
| Reinforce | Demon Altar, Cemetery, Converter, Mangler, Reactor, with Magic Bricks |
| Chaos Shields | Wallmaker, Amplifier, Cemetery, Demon Altar **without** Magic Bricks; Reactor with it |
| Mantra | Offensive non-castle buildings that receive boosts, or WallMaker, with Magic Bricks |
| Venom | As Combustion; also a castle with a Warlord placed |

---

## 9. Attack rate and speed

### 9.1 Caps and the double advance
- **Caps.** `m_AttackDelayCap` is set in the EntityData constructor: 1/31 s default, 1/51 for any Building, 1/9 for Hourglass, 1/9 for Reactor. The last type match wins. `set_attackDelay` clamps to `[cap, 1e8]`.
- **Jitter.** `j ~ U[0, d/5)` from a static xorshift32, mean +10%.
- **Double advance.**
  - `Entity.AttackCaller` (0x33625EC) calls `CalculateNextAttack(null, catchUp: true)` and stores the result (0x3362630).
  - After executing the attack it calls `CalculateNextAttack(null, false)` again and stores it (0x33626B0).
  - With a null start time the base is `m_NextAttack`, the value just stored, so `n2 = n1 + d + j`.
  - Each executed attack therefore costs two intervals.
  - No Troop, Building, Hourglass or Reactor override writes `m_NextAttack`.
- **Catch-up.** Missed intervals against the **same target** merge into one hit worth `strength × (firstHit + count − 1)`, which is clamped once at the receiver. Stuns, out-of-range targets and similar gates leave `m_NextAttack` in the past, so the next same-target attack can merge 10–100+ intervals.
- **Frame bound.** At most one attack per entity per frame. Buildings update every frame; troops share 700 `UpdateEntity` calls per frame.

Sim results (same target, no stuns, per **game** second):

| Frame rate, speed | Troops (31): hits / strength units | Buildings (51) | Hourglass (9) |
|---|---|---|---|
| 60 fps, 1× | 14.1 / 14.1 | 23.2 / 23.2 | 4.1 / 4.1 |
| 60 fps, 3× | 11.8 / 16.4 | 20.0 / 26.4 | 4.1 / 4.1 |
| 30 fps, 1× | 14.1 / 14.1 | 16.6 / 29.8 | 4.1 / 4.1 |
| 30 fps, 3× | 10.0 / 18.2 | 10.0 / 36.4 | 4.1 / 4.1 |

**Long-run identity.** Per game second, `(attacks + Σcount) × 1.1d = 1`.

**Implications:**
- Attackers already hitting 1e9 lose separate hits at low frame rates and high game speeds.
- Attackers below the cap regain damage through merging.
- An Hourglass strips one Steel Coat per pulse, so 99 coats take about 24 s.
- The double advance has not been observed in play. Counting Hourglass pulses over 10 s at 1× would settle it: about 41 if real, about 82 if not.

### 9.2 Speed → damage conversion
- **Where.** `KingdomArea.MaxAttackDelayCalculation` (0x32F1824), called from `PreProcessBoost` on every `AddBoost`.
- **Formula.** Let h = the area's **uncapped** hits/s, T = `TooltipHitsPerSecondCap` (99.999), m = the boost's speed factor and s = its strength factor.
  - If h < T: k = T/h. If m > k, the speed boost becomes 1/k and `strength boost = s + (m − k)`.
  - If h ≥ T and m ≥ 1: speed becomes 1 and `strength = s + (m − 1)`.
- **Consequences:**
  - Speed between the real type cap (9/31/51) and 99.999 is **wasted** in combat.
  - Policy-wide speed multipliers and Adrenaline are not converted.
  - Ghost areas arrive with the uploader's already-converted display stats.
- **Proposal: Hourglass converting from 9.** Starting conversion at 9 would turn up to ~11× of today's wasted speed into damage. That only matters while Hourglass hits are below 1e9; pulse rate and coat stripping wouldn't change.

---

## 10. Stalemate and battle end

### 10.1 Stalemate: `StalemateManager` (Update 0x30A0548, Damage 0x30A084C)
- **Start.** `_combatActivatedSeconds + (IsMultiplayer ? 180 : 300) ≤ Time.time`. Time.time is scaled game time; game speed sets `timeScale` to 1/2/3.
- **Ticks.** Every `StalemateTickDelay = 1` s, each troop in `Wave.Entities` takes `Damage(CurrentHP × 0.02)` through the normal pipeline:
  - clamped to 1e9, × R, minimum 1, Steel Coat absorbs (one stack per tick);
  - triggers Smite.
- **Exemptions.** Buildings derive from Entity, not Troop, and are never on the list. Exposed base targets are.
- **Pause.** The stalemate disables while `AlliesAlive < 1` or `EnemiesAlive == 0`.
- **Healing.** In multiplayer, healing is blocked while the stalemate is active: `Heal_Internal` and lifesteal both check `IsHealingBlocked`. Warlord banners are not blocked.

Time to die from stalemate alone (game time, no healing or coats):

| Combat HP | Time |
|---|---|
| ≤ 1e9 | ~882 s ≈ 14.7 min (geometric to ~50 HP, then 1 per tick) |
| 5e10 | ~1,420 s |
| 1e12 | ~40 min |
| 1e20 | ~3,000 years |
| > 9.67e24 | never (ticks round away) |

A multiplayer battle between capped units therefore ends within about 17.7 min of game time, about 5.9 min at 3×.

### 10.2 Ending a battle (Code)
- **Base exposure.** A base target (Troop, `DEFAULT_MAX_HP 500` × area boost, capped) is created by `ExposeTarget` in multiplayer when:
  - a side has no counted troops, including at combat start, checked in `Wave.DiedEntity` and StartCombat; or
  - an enemy troop's job requests castle damage.
- **Battle end.** `PlayerBaseTarget.OnDeath` → `PlayerBase.ReceivedLethalDamage` (0x3312CC8):
  - **Ghost base dies:** status Won, and the opponent's locally tracked `currentHP` drops by 1.
  - **Viewer's base dies:** status Lost, then the `ReceivedDamage` coroutine (0x3313D60) applies one of three outcomes:
    - instant game over on the final Victory wave (unless the gauntlet is active);
    - `ModifyLifeBy(−1)` when not in multiplayer, or when `MaxReachedWave > ADDITIONAL_MULTIPLAYER_MULLIGAN_YEARS + 3` (default 0; the Vigilant perk raises it);
    - otherwise a no-loss "mulligan".
- **Lives.** `MultiplayerPlayerMaxLives = 5`; `PlayerMaxLives = 3`.
- **No timeout, no draw.**
  - `WaveStatus` has only Not_Started, Won and Lost.
  - `GameplayData.MaxGameTime` is read by `Wave.GameFinishedByMaxTime`, but only outside battle. It defaults to −1 and is set only by a developer console command.
- **Forfeit** (shown in multiplayer too). It sets status Lost, calls `CompleteWave`, then `ReceivedDamage(false)`, the same cost as a lost battle. One corner case differs: multiplayer, final Victory wave, exactly 1 life left. **Quit** abandons the run.
- **Simulation locality.**
  - Every multiplayer battle is simulated only on the viewer's device; opponents are recorded board snapshots.
  - Opponent lives are tracked locally.
  - `SubmitMultiplayerRun` is called once per run (from `OnCompleteGame` / `GameOver`) with the final position. No per-battle network call was found.
- **Endless battles.** These are possible only when a side holds uncapped-HP units the other can't remove: Reactor troops or Heartvine-healed units. With an unkillable ghost Reactor troop, the likely result is a loss for the viewer: the ghost's base stays hidden, the viewer's troops die, and the viewer's base gets exposed.

---

## 11. What on-screen numbers are

| UI | Meaning |
|---|---|
| Popup Health / Damage | Uncapped display getters (saturate at 1e300; the troop HP getter can exceed it) |
| Popup attack speed | Display; shows "99.999 (MAX)" at the tooltip cap |
| Grouped troops' popup | One troop's stats |
| Floating damage numbers | `max(raw × R, 1)`: pre-clamp, includes Weakspot/×4, excludes the Victory multiplier, 0 on a Steel Coat block. Red = damage to the player's own units; orange with "!" = crit. Scientific notation from 1e7. |
| Per-plot "damage dealt" (`KingdomArea.AddDamage`) | Sum of `Damage` return values (capped × R × multiplier, or the target's remaining HP on a kill), clamped to [0, 2,147,483,646]. Exceptions: castle hits add raw; Raptor adds raw strength; Treant grass adds its healing. |
| HP bars (bosses, bases, walls) | Combat CurrentHP / combat max HP |

---

## 12. Mobile vs Steam
- **No platform branches** in combat, damage, stalemate or multiplayer code paths.
- **Version string.** `MultiplayerManager.GetGameVersion` (0x343FC30) returns `WaveOptions.m_MultiplayerVersion` (`"1.0.5"`), not `Application.version` (1.1.1). It is used for matchmaking, run submission and the season card pool. Whether Steam sends the same string, and how the server partitions players, is server-side and unknown.
- **Frame-rate dependence.** Battles run on the viewer's device with its code and constants, so frame rate and game speed change hit counts for fast attackers (§9.1).
- **One observed difference.** The Smite ray cap is 9 per frame in this build, versus 5 in the Steam-based fan reference.

---

## 13. Settings data: `WaveOptionsSo`

Asset `WaveOptions` (referenced by the live battle scene's `Core.Wave` component and by the `Resources` fallback; an unused `WaveOptions_DEMO` holds older values).

| Field | Offset | Value |
|---|---|---|
| m_MultiplayerVersion | 0x20 | "1.0.5" |
| StalemateStart / StalemateStartMultiplayer | 0x34 / 0x38 | 300 / 180 s |
| StalemateTickDelay / StalemateDamagePercentage | 0x3C / 0x40 | 1 s / 0.02 (double) |
| EntGrassDelay | 0x4C | 1.7 s |
| PlayerMaxLives / MultiplayerPlayerMaxLives | 0x108 / 0x10C | 3 / 5 |
| HPCap / StrengthCap / EnemyHPCap / EnemyStrengthCap | 0x110–0x11C | 1e9 each (EnemyStrengthCap unused) |
| WalkSpeedCap | 0x120 | 16 |
| HitsPerSecondCap / Tooltip / Towers / Hourglass / Reactor | 0x124–0x134 | 31 / 99.999 / 51 / 9 / 9 |
| CritMultiplierCap / CritChanceCap | 0x138 / 0x13C | 999 / 1 |
| SteelCoatCap / ExplosionCap / CombustionCap | 0x14C / 0x150 / 0x154 | 99 / 49 / 49 |
| ExplosionRangeCap | 0x158 | 19 |
| StaticCap, VenomCap, MidasTouchCap, AdrenalineCap | — | 29, 999, 50, 49 |
| ReinforceMaxHPMultiplier / MaxHealPerTickPercentage | — | 3 / 0.5 |
| TrapsCap / SporelingsCap | — | 1999 / 1999 |
| KingdomAreaPhysicalTroopCap / TroopCountExactThreshold | — | 4999 / 250 |

**Other asset values:**
- Carnage `explosionDamagePercentPerStack` 0.1.
- Combustion 0.2 / baseRadius 1.0 / radiusPerExtraStack 0.1.
- Smite damageMultiplier 0.1, ray caps 9/9.
- Static baseDamage 9, +1 per stack.
- Precision +1.0.
- ReactorSO RaysPerRainbowCard 1, MaxTroops 999.
- WarperSO inheritedStatsRatio 0.5, maxMinionCap 999, spawnDelaySeconds 0.1.
- PaladinSO 1.0. HoundSO DamageBoostPerDigit 0.01. Summoner 0.1 per level.
- EntSO AttackStrength 2, AttackDelay 7, MaxSimultaneousAttacks 15. WarlordSO baseAttackDelay 4.5.
- PolicyStoreSO DefaultSpecialChance 0.18.

---

## 14. Ruled out

- **"HPCap is only read by debug code."** Wrong: the `EntityData` constructor reads it by raw offset. Lifted code didn't name the access.
- **Units other than Reactor troops skipping the HP cap.** Converter's `disableCaps` is display-only, and every other spawner goes through capped setup.
- **Ghost Reactors using the opponent's own Jack of Rainbows count.** The opponent's count is never read in combat.
- **`Wave.Data` being swapped to opponent data during a battle**, or any per-side GameplayData.
- **The Jack of Rainbows count being lost on Continue.** It is restored from the save.
- **A battle timeout or draw.** `MaxGameTime` is not a battle timer.
- **Spike reflect firing in normal play.** It never fires.
- **Boss.Damage filtering +Inf.** It doesn't; Boss exemptions sit at specific call sites.
- **Magic Bricks unlocking every enchantment on every building.** Each enchantment has its own list.
- **Heartvine being a perk, or being capped.** It is a decree and uncapped.
- **Warlord banners stacking HP to Infinity.** Growth is linear and bounded per banner.
- **Overheal persisting across waves.** It resets at wave start.
- **Hound reading a zeroed damage total.** It reads the previous wave's total.
- **Platform-specific combat code.**

## 15. Open questions

1. **Double advance in play.** Does it show up? A 10 s Hourglass pulse count settles it.
2. **Steam code.** Exact Steam 1.0.5 code; details may differ, such as the Smite ray cap. The Windows build is also IL2CPP and could be analysed the same way.
3. **iOS.** Parity with Android is assumed, not checked (the build is encrypted).
4. **Server matchmaking.** Partitioning by `gameVersion` isn't visible client-side.
5. **Ruthless with a Treant.** Can Ruthless and a Treant coexist in one run (the +Inf → NaN case)?
6. **Ghost IsEnemy flag.** Do ghost troops carry IsEnemy? This decides whether ghost Heartvine heals get Revitalize doubling.
7. **Reinforce rate.** The per-stack regeneration rate (only the 3× and 50% bounds were confirmed).
8. **Level-up drops.** Whether dropping a Jack of Rainbows card onto an existing building to level it increments the ray counter.
9. **Base-attack slot.** Whether Warlord or castle wins the shared base-attack slot when both are present.

## 16. Sources

**Primary.** The Android 1.1.1 build itself (code and serialized assets), as described in §2.

**Community and official** (context, history, claims tested):
- **Fan reference** (code-derived, labelled v1.0.5): https://quantfieldnotes.github.io/9-kings-quick-reference/
- **LoadoutGG guides:** https://loadoutgg.com/9-kings/guides/damage-caps-crit-life-steal/ and https://loadoutgg.com/9-kings/guides/multiplayer-guide/
- **Steam patch notes:** https://store.steampowered.com/news/app/2784470
  - Patch #07 (overflow), #15 (visible speed cap, Palace 999), #26 (5 lives in multiplayer), #34 (1.0.5)
- **Steam forum threads** with the high-HP combat reports:
  - https://steamcommunity.com/app/2784470/discussions/0/592942488539439847/
  - https://steamcommunity.com/app/2784470/discussions/0/571553842245700102/
  - https://steamcommunity.com/app/2784470/discussions/0/572680722206421622/
  - https://steamcommunity.com/app/2784470/discussions/0/571556073526311792/
- **Playdigious help centre** (cross-platform multiplayer): https://playdigious.helpshift.com/hc/en/38-9-kings/faq/872-is-the-multiplayer-cross-platforms/
- **Mod projects consulted** for signatures and context:
  - https://github.com/rashadnaqeeb/9kings-access
  - https://github.com/Nils-Raettig/9-kings-mods-nr
  - https://github.com/czlttmsl/NineLink

*Addresses are for the Android 1.1.1 arm64 `libil2cpp.so` and will differ in other builds. No decompiled source code is reproduced in this document.*
