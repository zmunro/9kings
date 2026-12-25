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

**Platform note.** The iOS build is FairPlay-encrypted and was not examined; it is assumed to be compiled from the same project. The Android client sends multiplayer version `"1.0.5"` (§12). The main cap values match the community fan reference written for Steam 1.0.5 (9/31/51/99.999, 1e9, 99, 49). The one known difference is the Smite ray cap (§12).

---

## 3. Summary of findings

| Topic | Finding | Tier |
|---|---|---|
| Damage per hit | Every incoming hit is clamped to **1,000,000,000** by the *receiving* unit. The target's received-damage multiplier is applied **after** the clamp: Weakspot ×(1 + stacks/2), exposed base in a base stalemate ×4. A raw hit of +Infinity (instakill) skips the clamp. | Code |
| Max HP in combat | **1e9** for every unit except Reactor troops. Combat stats are rebuilt and clamped at each wave start. Displayed HP comes from separate, uncapped getters. | Code |
| Overheal | Reinforce (≤ 3× max) and Walls (own max + ≤ 1e9 per WallMaker) give bounded overheal. Warlord banners are bounded **per banner** (≤ 5e8 per single troop, ≤ 4.5e9 per 9-bundle) but have no total ceiling: they stack linearly, ignore the stalemate heal block, and their rate is limited only by one banner per frame. **Heartvine has no ceiling**: it heals by the Treant's uncapped attack value. All overheal resets at the next wave. | Code |
| Reactor | Its troops are built from the Reactor's **displayed** stats with caps disabled: uncapped HP, no attack-rate floor. Rays per attack = the **viewer's** Jack of Rainbows card count, including for an opponent's (ghost) Reactor. | Code |
| Other spawners | All capped | Code |
| Cap bypasses | Weakspot and base exposure multiply after the clamp. +Infinity hits skip it. Nothing else does: Carnage, Combustion, Smite, Static, Venom, Frost, reflects and stalemate are all clamped. | Code |
| Attack rate | Caps are 9/s (Hourglass, Reactor), 31/s (troops) and 51/s (buildings). The scheduler advances the next-attack time twice per attack, so effective rates are about **45% of each cap** (~4.1 / ~14.1 / ~23.2 per game second). | Code + Sim |
| Speed → damage | Speed converts to damage only past **99.999** uncapped hits/s. Speed between the real cap and 99.999 is wasted. | Code |
| Stalemate | Starts at 180 s (multiplayer) / 300 s (single player) of game time. Every second each troop takes 2% of its **current** HP (× R; × 0.2 in single-player Victory waves), clamped like any hit. Buildings, Ghost-class troops, Sporelings and invisible troops are exempt. | Code |
| Timeout / draw | **Neither exists** in battle | Code |
| Mobile vs Steam | No platform-specific combat code. Battles are simulated on the viewer's device. Frame rate and game speed affect how many separate hits fast attackers land. | Code + Sim |

---

## 4. The per-hit damage cap

### 4.1 The damage pipeline: `Entity.Damage` (RVA 0x3362C14)

Every hit on a troop, base target or wall passes through this function. In order:

1. **Early exits.** No PlayData, not alive or disposed, or `InvisibleForEnemies` → return −1.
2. **Hit text.** `shown = max(raw × R, 1)`. This uncapped value goes to the floating damage number.
3. **Clamp.** `capped = (raw == +Inf) ? +Inf : clamp(raw, 0, StrengthCap)`, with `StrengthCap = 1e9` (WaveOptions +0x114, read at 0x3362E20; clamp at 0x3362E94–0x3362EAC).
4. **Received-damage multiplier.** `d = max(capped × R, 1)`. `R = PlayData.m_ReceivedDamageMultiplier` (EntityData +0x60), normally 1. The 1-HP floor comes before the Victory-wave multiplier, so a hit removes at least 1 HP, or 0.2 HP in single-player Victory waves (0 when Steel Coat blocks it).
5. **Steel Coat.** If `m_SteelCoatPower ≥ 1`, one stack is consumed and `d = shown = 0`. This blocks any hit, including +Infinity and stalemate ticks.
6. **Victory-wave multiplier.** Otherwise `d ×= Wave.WaveDamageMultiplier`: 0.2 in single-player Victory waves, 1 everywhere else, including all of multiplayer.
7. **HP update.** `CurrentHP = max(CurrentHP − d, 0)`. Death occurs only when `CurrentHP == 0`. On a kill the function returns the pre-hit HP; otherwise it returns `d`.

**Where the cap lives.** It is applied on the **receiver**, for every attacker and every effect. A unit's attack stat is never capped (`set_attackStrength = max(Sanitize(v), 0.001)`): an E40 tower stores E40, but each target takes at most `1e9 × R`.

**Overrides:**
- `Building.Damage` and `Sporeling.Damage` return 0, so buildings never lose HP.
- `Ghost.Damage` (the `Ghost` troop class, not to be confused with multiplayer "ghost" opponents) returns −1.
- `CastleBase.Damage` returns the raw value and touches no HP; only the separate base *target* created on exposure can die.
- `Troop.Damage` adds spike reflection (§8) before calling the base.
- **Ranged-hit splash (oddity).** After the base call, if `projectRange > 0` and depth < 8, `Troop.Damage` hits every live troop on the **target's own team** within the target's `ProjectileRange`, for the **target's** own `m_AttackStrength`, with `author = null` (0x3382AE4–0x3382C1C). `Troop.Attack`'s direct ranged path passes the attacker's `ProjectileRange` (0x3385FD4/0x3385FE0), so this runs on ordinary ranged hits (Code). It probably hits nobody: the overlap search uses the target's *enemy* mask (+0x18C), but the filter keeps only *teammates* (Inference).

**EnemyStrengthCap.** The settings also hold `EnemyStrengthCap = 1e9` (+0x11C), but nothing in Assembly-CSharp reads it, so enemy hits use the same `StrengthCap`. This was confirmed by a control-flow taint scan validated on known fields. A possible read through a cached options pointer (Wave instance +0x88) was flagged but not checked.

**More pipeline details:**
- **Steel Coat ≤ 99** (the community claim is true). `EntityData.set_steelCoatPower` (0x3262300) clamps to `SteelCoatCap` (WaveOptions +0x14C = 99). Both the constructor (0x32629C4) and the per-hit decrement in `Entity.Damage` (0x3362F14) use it. Each stack absorbs a whole hit of any size, instakills and stalemate ticks included. (Code)
- **NaN.** A NaN raw hit passes the clamp unchanged, because every compare with NaN is false. It then sets `CurrentHP` to NaN (Code). SafeMath maps NaN to 1e300 in stat setters and products, so normal attack damage never produces one (Inference).
- **Chain depth.** `Entity.m_DamageDepth` is one static counter shared by every entity (`MAX_DAMAGE_DEPTH = 9`). It goes up on entry to `Entity.Damage` and down on exit. `CanReactToIncomingDamage` needs depth < 8 (0x3360F78) and `CanReactToDamage` needs depth < 9 (0x3360F28). Spike, thorn and Defender reactions, poison spikes, Smite (0x33635B4), Carnage (0x3363854), Combustion (0x3363B68) and `Explode` all stop once a hit is 8 levels deep in a chain (for example Carnage → Combustion → Carnage → …). (Code)
- **Authorless hits.** Combustion splash, spike and thorn reflections, Defender retaliation, Hourglass pulses, Carnage and stalemate ticks pass `author = null`. Their targets therefore trigger no reflection, no poison spikes and no `OnDamageEvent`. (Code)
- **Poison spikes.** When an enemy-flagged attacker hits a non-enemy unit, `Entity.Damage` puts `POISON_SPIKES_STACKS` Venom stacks (PolicyVariables +0x258, from the victim side's instance) on the **attacker** (0x3362D38–0x3362D9C). It needs depth ≤ 8 and a live author. It runs before the clamp and before Steel Coat, so a hit that a coat blocks still poisons the attacker. Authorless hits never trigger it. The policy value was not read. (Code)
- **Single death path.** `Entity.Damage` is the only code that subtracts from `CurrentHP`. `Entity.Die` (0x3363680) is reached only from it, plus `Exploder.Die`'s base call. Every kill therefore passes through the receiver clamp, Steel Coat and the `CurrentHP == 0` test. (Code)
- **Where the Victory multiplier lives.** `Wave.WaveDamageMultiplier` is a static float (Wave statics +0x170), written only in the `StartCombat` coroutine at 0x325CF18: 0.2 when `WaveType == Victory (5)` and not multiplayer (+0x1A8), otherwise 1. `Entity.Damage` (0x3362FE0) is its only combat reader. It applies after the 1-HP floor, so the smallest possible hit in a single-player Victory wave is 0.2. (Code)

### 4.2 After-cap multipliers
- **Weakspot**: `EntityData.ApplyWeakspotDebuff` (0x3262A68).
  - Formula: `R *= 1 + WEAKSPOT_STACKS/2` (PolicyVariables +0x130).
  - One decree pick adds exactly one stack, and picks are unlimited (`RepeatableTimes = −1`).
  - It applies **once per unit per wave** (flag at EntityData +0xD0; reset when PlayData is rebuilt at wave start), using the stack count at that moment. The trigger is the unit first receiving Freeze or Venom stacks, or an Orchard root.
  - One stack makes a capped hit 1.5e9.
- **Base stalemate**: `PlayerBase.ExposeTarget` (0x33125B8). If both sides' base targets exist and the timed stalemate UI is not already active, both targets get `R = 4` (an overwrite, not a multiply): 4e9 per capped hit.
  - The stalemate banner also appears, with its own text. This is almost certainly the "Base Stalemate" message players see (the text key is Inference).
- **Whose stacks.** `ApplyWeakspotDebuff` reads WEAKSPOT_STACKS from the PolicyVariables of the side that applied the Freeze, Venom or Orchard root. In multiplayer, your picks weaken ghost units you freeze or poison; the opponent's picks weaken your units on your device. (Code)
- **Gate.** `NegativeEffects` (0x3262A38) applies it only if the unit has received Freeze > 0 or Venom ≥ 1. (Code)
- **Only three writers of R:** the EntityData constructor (R = 1, 0x326285C), `ApplyWeakspotDebuff` (0x3262AC4), and `set_receivedDamageMultiplier` (0x3261F1C), called only from `PlayerBase.ExposeTarget` (0x3312AC8/0x3312AE0). No other effect changes received damage. (Code)
- **Exposure overwrites Weakspot.** If Weakspot hit a base target before `ExposeTarget` set R = 4, the Weakspot is lost. If it is applied after exposure, it multiplies: R = 4 × (1 + n/2), for example **6e9** per capped hit with one stack. (Code)
- **Victory waves.** The ×0.2 applies after R, so one stack gives 3e8 per capped hit. (Code)

### 4.3 +Infinity hits (instakills)
A raw +Infinity skips the clamp. `max(HP − ∞, 0) = 0`, so the target dies unless a Steel Coat absorbs the hit or it is invisible to enemies. Sources:

- **Ruthless.** A King of Spells perk, and the only writer of `CASTLE_INSTAKILL_CHANCE` (PolicyVariables +0xF0).
  - Formula: `c' = clamp((1 + c)(1 + 0.05·level) − 1, 0, 1)`, so 5% per perk level.
  - Perk levels are not clamped to the asset's MaxLevel 3, and some perks add levels (Code (names)).
  - `CastleBase.StartCastleAttack` (0x335894C) selects +Inf when `Random < chance` (FCSEL at 0x3358AE4). Treant grass rolls the same chance.
- **Boss exemption.** `Core.Entities.Boss` and its subclasses are exempt only at some call sites: `Entity.Explode`, the castle attack coroutine, Citadel, and the grass roll. Bastion and Wat pass +Inf through with no Boss check.
- **Single-player bosses.** Greed, Joker and Chaos call `Damage(+Inf)`.
- **Propagation.** A +Inf killing blow makes Combustion splash infinite (0.2 × ∞). A Smite ray triggered by a received +Inf hit is also infinite.
- **Bastion off-screen shots.** In `Bastion.Attack` (0x3355C68), each target's position goes through `IsInsideScreen` (0x308A1AC) against the Bastion's main camera (field +0x328): viewport 0 < x < 1, 0 < y < 1, z > 0. A target outside the view gets +Infinity instead of the shot's damage (FCSEL at 0x3355FA4; +Inf loaded at 0x3355EB4). No Ruthless roll and no Boss check, so off-screen Bosses die too unless a Steel Coat absorbs the hit. This branch is not behind the cheat flag. (Code) What counts as off-screen depends on the viewer's camera framing and screen shape (Inference).
- **Citadel** skips Bosses on +Inf. Walls and the exposed base target get the pre-roll damage instead (`m_DamageBeforeInstakill` +0x2F8, stored by `StartCastleAttack` at 0x33589D8, applied at 0x3359CDC–0x3359D44). A Ruthless roll from Citadel therefore instakills only ordinary units. (Code)
- **Wat** (uses `PalaceSO`) passes a Ruthless +Inf through. Against Bosses, base targets and Walls it multiplies the damage by `PalaceSO+0x84` in place inside its target loop (0x33607F4–0x336080C), so each further such target in the same attack gets the factor again. (Code; asset value not read)
- **Stronghold and Pagoda** ignore the damage argument, so Ruthless does nothing for them. (Code)
- **Mothership** attacks through `Entity.Explode`, so it inherits that call site's Boss exemption. (Code)
- **Treant grass from an instakill shot.** `Ent.Attack` builds the patch with `Damage = Heal =` the castle shot (0x335A0BC/0x335A0C4). If that shot rolled +Inf, every tick of the patch deals +Inf, Bosses included; the Boss test guards only the per-tick roll. (Code)
- **Grass roll.** `Ent.Grass.Attack` (0x335B4E4) rolls `CASTLE_INSTAKILL_CHANCE` (grass side's PolicyVariables) only when the grass's own isEnemy byte (+0x68) is clear and the target is not a `Core.Entities.Boss` (0x335B744–0x335B7A8; +Inf set at 0x335B838). (Code)
- **Greed** deals +Inf, with `author = null` and no Boss test, to every live opposite-side unit in range (0x3320834). (Code)
- **Cheat flag.** A static flag in `CheatSystem.CheatsManager` gates three branches, so none happens in normal play (Code): a second +Inf branch in `Ent.Grass.Attack` (0x335B7AC–0x335B7E4); a player-side +Inf in `Bastion.Attack` (0x3355D78–0x3355D98); a 0.01 s castle-cooldown override in `PlayerBase.Update` (0x3311E60–0x3311E7C). The same flag was seen near +Inf branches in Wat and Citadel (Code (names), not separately verified). Apart from Bastion's off-screen rule and the single-player bosses, Ruthless is the only normal-play +Inf source.
- **Ruthless: no compounding on Continue.** `GameplayManager.<Start>` calls `ApplyPerks` (0x30F144C) only when `LoadSnapshotBuffer` (static +0x38) is null (0x30F12F4–0x30F12F8). A Continue runs `LoadGame` (0x30F159C) instead, which restores PolicyVariables from the save. Ruthless is applied once per run. (Code)
- **Ruthless in challenge runs.** Daily challenges and other snapshot-started runs take the same `LoadGame` path, so they apparently skip `ApplyPerks` (Inference).
- **Ruthless ceiling.** `PerkSlotSettings.SetLevel` (0x3392958) has no MaxLevel clamp (Code). Horizontalist, Leftist, Verticalist and Nationalist add levels (Code (names)). From the default of 0 the chance is min(0.05 × L, 1), so it reaches 100% at effective level 20; Summoner's 0.1 per level scales the same way. `CASTLE_INSTAKILL_CHANCE` is 0 in all 82 bundled PolicyVariables blobs (Data).

### 4.4 Not caps
- **Crits, the first-hit multiplier and catch-up counts.** All enlarge the raw hit before the clamp. A crit multiplies by `min(critMult, 999) × CRITICAL_MULTIPLIER`. The 999 cap (`CritMultiplierCap`) applies to the stored multiplier; the policy factor (PolicyVariables +0x118, default 1.0) applies after it, so the effective factor could exceed 999 if any effect raises it (writers not traced). The hit is still clamped at the receiver. A hit crits when `m_CriticalChance ≥ Random.Range(0, 1)` (`IsCriticalDamage` 0x3362760); crit chance is clamped to 1. The popup's crit multiplier (`GetCriticalDamageMultiplier` 0x3365B64) uses the same formula. (Code)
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

This covers every high-HP combat report found: E21 and E24 units killed by an E12 Hourglass, 4E19 Paladins melted by 1e8 hits, E+91 units dying in under 5 s, and the 1.0.5 meta in which one Hourglass hit wipes any uncoated unit. A capped 1e9 hit removes a full 1e9 HP pool.

**Popup HP vs combat HP: exact formulas.**
- **Combat (Code).** `Entity.GetPlayData` gives `min(HPBoost × base × (clusterSize + 1), cap)`. For player and multiplayer-ghost troops only, `Troop.GetPlayData` (0x3387BC0) then multiplies by `TROOPS_MAX_HP_BOOST` (PolicyVariables +0x260) and clamps again (0x3387CDC). Single-player enemy troops skip this step.
- **Popup (Code).** `KingdomArea.TryGetPopupData` shows either the wave-begin `StatsSnapshot.MaxHP` or `CardSo.GetHealth` (0x3317FD4, the first alive unit's `GetMaxHP`): `HPBoost × base` (× TMHB for troops), with no cap and no bundle factor.
- **Mismatch (Code).** Popup and combat HP agree only below 1e9 and without bundling. `Troop.GetMaxHP` applies the player's TMHB to **every** troop, so a single-player enemy's popup HP is off from its combat HP by that factor.
- **HPBoost** = `GetWaveBoosts()`: the unit's `IndividualBoost`, plus the plot's area boost (KingdomArea +0x218), plus an optional Manipulative term; troops add Solitude. (Code (names))

**Display getters also feed combat boosts.** The uncapped display getter `GetAttackStrength` (one troop, no bundle factor) is also read by `Swords.GetBoost`, `ChaosSwords.GetBoost`, `Balance.GetBoost`, `Gigafunghi.Apply` and `Mangler.WaveBeginOnceEffect_OneShot`, which compute combat boosts from it. Balance, Shields, Chaos Shields, Chaos Sacrifice, Darkness and Randomfy likewise derive boosts from uncapped stats. The result is still a boost, capped in combat. (Code for the getter; Code (names) for the callers)

**Building HP only matters as an input (Code).** Buildings never lose HP (`Building.Damage` returns 0), and `Building.GetPlayData` (0x3329C70) leaves HP alone. A building's max HP, and `BUILDINGS_HP_MULTIPLIER`, matter only as inputs: a WallMaker's capped max HP becomes a Walls layer (§6.1), a Reactor's displayed HP becomes its troops' HP (§7.1), and the popup.

**HP field layout** (for readers checking addresses):
- `Entity`: PlayData +0x20, `_config` (EntitySo) +0x28, `CurrentHP` (double) +0x58, `clusterSize` +0x80, `IndividualBoost` +0xD0.
- `EntityData` (doubles): `m_HpCap` +0x10, walk cap +0x18, attack-delay cap +0x20, `m_MaxHP` +0x28, lifesteal +0x30, attack delay +0x40, crit multiplier +0x48, `m_AttackStrength` +0x58, first-hit multiplier +0x68, Reinforce % +0xC8.
- `EntitySo.MaxHP` (+0x48) and the WaveOptions caps are floats widened to double; all HP arithmetic is in doubles. (Code)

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

**Scaling (Code).** HP, strength, crit chance (capped at 1), lifesteal and the Freeze, Static, Smite, Combustion, Carnage, Steel Coat, Venom and Midas powers scale by the bundle size (EntityData constructor 0x33650C0). One enchantment card therefore gives a 9-bundle 9 stacks, before stack caps (Inference). Attack delay, walk speed, crit multiplier, first-hit, Adrenaline and Reinforce do not scale. The popup shows one troop's stats. Player projectile troops fire at `_additionalRangedEnemies + clusterSize` targets, each arrow carrying the full bundle strength; enemy and ghost troops get no fan-out.

**When bundling actually costs stats.**
- **Thresholds.** Bundle HP is min(k × hp, 1e9), so HP is lost only when one troop's HP exceeds 1e9/k: about 2.5e8 at k = 4, about 1.11e8 at k = 9. A 9-bundle of 2e8-HP troops has 1e9 in combat, not 1.8e9. Damage is lost only when one troop's strength exceeds 1e9/k, per target. Below those levels bundling is neutral or better: crit chance and most enchantment powers scale by k, an area hit lands on the pooled HP once instead of k times, and player projectile bundles fan out. The 4,999-troop plot cap is the hard loss. (Inference from Code)
- **All or nothing.** A bundle dies as one entity: `Wave.DiedEntity` subtracts k from AlliesAlive (0x3253D38). Until then it keeps full damage output. (Code)
- **Overkill.** Single-target attackers put k × strength into one target. Merged catch-up hits and k × strength share one 1e9 clamp per Damage call. (Inference)
- **Update slots.** A bundle uses one of the 700 per-frame troop update slots. (Code)
- **Other per-bundle terms.** `Entity.GetPlayData` also adds a Cauldron count × (clusterSize + 1) to venom power (0x3365018–0x336503C) and `CRITICAL_CHANCE_BOOST` (PolicyVariables +0x11C) to crit chance (0x3364FF4–0x3365004). Max HP is only `HPBoost × base × (clusterSize + 1)`. (Code)
- **Buildings are never bundled.** The serialized `clusterSize` of the Hourglass, Reactor, Scout Tower, Flame Tower and Trebuchet prefabs is 0, so a building's combat strength equals its popup strength. (Data)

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
- **Other limits.** An exposed-base 4e9 hit rounds away above 2^85 ≈ 3.87e25. Between 2^82 ≈ 4.8e24 and 2^83, a 1e9 hit still lands but removes 2^30 ≈ 1.07e9. (Code + IEEE-754 arithmetic)
- **Numbers keep rising.** When a hit rounds away, `Damage` still returns d because HP is not 0. The floating number still appears and the attacker's plot counter still rises (up to its clamp), while the target's HP doesn't move. (Code)
- **Army rate.** A whole army of capped attackers removes on the order of 1e13 HP per second, so combat HP from about 1e15 up won't fall to damage within a battle; only a Steel-Coat-free +Infinity hit removes it. (Inference)

### 5.4 HP decrees, perks and flat boosts
- **First-placement multipliers (Code (names)).** `NEW_TROOPS_MAX_HP_MULTIPLIER` (+0x28C), `BUILDINGS_HP_MULTIPLIER` (+0x8C), `DEFENDERS_HP_MULTIPLIER` (+0x2E4), `WALLS_HP_MULTIPLIER` (+0x90), `BOAR_HP_MUIPLIER` (+0x2DC) and `CASTLE_START_MAX_HP_BOOST` (+0xD8) are read only in `KingdomArea.ApplyFirstPlacementPolicyModifiers`. Each becomes an HP boost added to the plot's area boost once, when the card is first placed, and is not re-applied later. It raises popup and combat HP alike; combat HP stays capped.
- **Live troop multiplier.** `TROOPS_MAX_HP_BOOST` (+0x260) is read live by `Troop.GetMaxHP`, `Troop.GetPlayData` and the summon previews (Great Hall, Spore, Converter, Mangler). (Code (names))
- **Writers (Code (names)).** Nurturer and Resilience write `TROOPS_MAX_HP_BOOST`; Armored the defenders multiplier; Brickmaster the buildings multiplier; Sturdy the walls multiplier.
- **Flat HP bonuses (Code (names)).** `KingdomArea.PreProcessBoost` turns a flat HP bonus into a ratio against the plot's **uncapped** max HP (`GetEntityData(disableCaps: true)`). The same flat bonus therefore shrinks to almost nothing on a plot whose displayed HP is already huge.

---

## 6. Current HP above max (overheal)

### 6.1 Bounded paths

| Path | Mechanism | Bound | Tier |
|---|---|---|---|
| **Warlord banner** (closure at 0x33AC5AC) | `add = 0.5 × warlord.maxHP(capped) × (ally.clusterSize + 1)`. `set_maxHP(maxHP + add)` is capped, but `CurrentHP += add` is **unclamped**. Attack: `+= warlord strength × (cluster + 1)`. | ≤ 5e8 per single troop, ≤ 4.5e9 per 9-cluster per banner. Linear growth. One banner per base-attack firing (WarlordSO base delay 4.5 s). No heal-block check, so it continues during a multiplayer stalemate. | Code |
| **Reinforce** | Forced regeneration through `Heal_Internal(force)`, min-bounded | ≤ 3× max (`ReinforceMaxHPMultiplier`), ≤ 50% of max per tick. Blocked in multiplayer stalemate. | Code |
| **Walls** (`Walls.CreateLayer` 0x33AA418) | A new Walls entity first runs its own `Wave_Begin` (CurrentHP = its own capped max; Code (names)). Each WallMaker's `Wave_Begin` then calls `CreateLayer(level, WallMaker capped maxHP)`: `CurrentHP += hp` unclamped (0x33AA458), `set_maxHP(maxHP + hp)` capped (0x33AA470) | Walls' own max + n × 1e9 for n WallMakers | Code |
| **Boar mount** (`Boar.Mount` 0x337738C) | k = boar **CurrentHP** × `riderBoostPerHp` (0.01) + 1 (0x337757C–0x33775A4). Rider max HP × k (capped, 0x33775B0), attack × k (0x33775C4), attack delay ÷ k (clamped to the type cap, 0x33775DC). Then rider `CurrentHP` = the new capped max (0x33775E8). | No HP overheal. Mounting erases any rider overheal and refills the rider to min(max × k, 1e9). A boar at 1e9 HP gives k ≈ 1e7, so a rider with ≥ 100 HP reaches the 1e9 HP cap and its attack-rate cap. Boar overheal raises k. | Code |
| **Raptor mount** (`Raptor.Mount` 0x33841A0) | Rider max HP += the raptor's capped combat max HP × `transferredStatsRatio` (1.0); attack likewise. Delay = 1 / (ratio/raptorDelay + 1/riderDelay), so attack rates add (0x3384284–0x3384330). Rider `CurrentHP` = the new capped max (0x338433C). | No overheal. A raptor's own overheal does not transfer. | Code |

**One slot per side.** Warlord banners and Treant grass share the single `PlayerBase.SetupAttack` delegate, so only one of them fires per side in a given wave. Setup order comes from a HashSet and was not determined.

**Heals that never overheal; lifesteal.**
- **Capped heals (Code).** Shaman (`RecieveShamanPower` 0x3366404), Spire rays (0x334AE3C), Repeater rays (0x33486CC) and Treant grass without Heartvine heal with `force = false`, so they clamp to combat max HP. The only forced heals are Heartvine grass and Reinforce.
- **Overhealed units.** `Heal_Internal` returns early when `CurrentHP ≥ max` and the heal isn't forced, so normal heals neither add to nor remove overheal. (Code)
- **Lifesteal.** `CalculateLifeStealNewHP` (0x3362A9C) = `clamp(CurrentHP + lifeSteal × dmg × 2^REVITALIZE, 0, max)`. It returns `CurrentHP` unchanged when the unit is above max (0x3362AF8) or healing is blocked, so lifesteal never overheals. Single-target hits heal from `Damage`'s return value (the capped hit, or the target's remaining HP on a kill; `Troop.Attack` 0x3386010–0x3386050). Area melee hits heal from the **raw, uncapped** attack value, computed once before any target is hit (0x3385BA0–0x3385BB8); the max-HP clamp still applies. (Code)
- **Revitalize quirk.** Lifesteal applies `2^REVITALIZE_STACKS` with **no IsEnemy check**, reading `PolicyVariables.GetInstance(IsMultiplayerEnemy)`. Single-player enemies' lifesteal is therefore doubled by the **player's** Revitalize stacks, and ghosts' lifesteal by the opponent's. `Heal_Internal` and Reinforce do skip enemies. (Code)

**Reinforce regeneration** (`Entity.UpdateEntity` 0x335A8CC, loop 0x335AB6C–0x335ADC8) (Code): one tick every `Reinforce.effectTickDelaySeconds`; missed ticks run back to back. Per tick: `r = 2^REVITALIZE_STACKS` (1 for enemies); `heal = pct × max × r`, pct = EntityData +0xC8; applied amount `= min(heal, 0.5 × max, 3 × max − CurrentHP)` (0x335AD50 / 0x335AD60), through a forced `Heal_Internal` (0x335AD98). `max` is combat max HP, read once per update. Revitalize makes Reinforce faster but does not raise its 3× / 50% bounds. Still unknown: the per-stack percentage and the tick delay (asset values not read).

**Warlord banners: source stats, rate, slot, fallback.**
- **Banner stats are a fresh recompute (Code).** `WarlordManager.Attack` (0x33AB954) picks a random live Warlord (0x33ABB58) and reads `KingdomArea.GetEntityData(false)` (0x32F1940, called at 0x33ABB9C): a new, capped `GetPlayData(false)` of that plot's first alive unit, not the live Warlord's PlayData. Banners therefore never compound: a Warlord buffed by banners or Heartvine still passes on its base combat stats.
- **The banner rate has no floor (Code).** Banner delay = `AttackDelayBoost × 4.5 s` (0x33AB800–0x33AB824). Boosts combine multiplicatively (`Boost.AddBoost` 0x3261BA4–0x3261BC4). `SetupAttack` stores the delay unclamped (0x3312498), so the only limit is one banner per frame. At 60 banners/s that is about 2.7e11 HP/s per 9-bundle: linear and finite. `CurrentHP += add` is unclamped (0x33AC814/0x33AC81C), so banners accumulate over the wave.
- **It takes the castle's slot (Code; order unknown).** `CastleBase.Wave_Begin` (0x3359138) and `WarlordManager.Wave_Begin` (0x33AB5E8) both call `SetupAttack` on the same side's PlayerBase, which keeps one delegate set. The last to register wins (order comes from a HashSet); the loser does not fire that wave. This applies to every castle attack, Ruthless instakill shots included.
- **Fallback arrow (Code (names)).** With no live Warlord, the base shoots an arrow at the nearest enemy, using the last Warlord data's attack strength (× crit multiplier on a crit, 0x33ABE98), clamped at the receiver.

### 6.2 Heartvine: unbounded overheal
Heartvine is a King of Nature **decree** (`Policies.Heartvine`), offered only with a Treant castle. Its `Apply` (0x32A9704) sets `HEARTVINE_ENABLED` (PolicyVariables +0x115).

The card text reads "Treant attacks now heal allies beyond max HP." So a Treant whose attack shows 1e30 heals each ally in range by about 1e30 per tick, making them effectively unkillable for that wave. This is the one place where a huge displayed number becomes real HP for ordinary troops.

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
- **Ghosts.** A ghost Treant reads the opponent snapshot's PolicyVariables (`PolicyVariables.GetInstance(true)`, 0x32ABF3C), so it overheals ghost units on the viewer's device. `Entity.set_Area` (0x335EC28) flags every entity on a ghost plot IsEnemy (Code). Ghost-side targets therefore very likely skip Revitalize; that `Heal_Internal`'s test reads this flag was not traced (Inference).
- **Infinity → NaN** (Code for the path; reachability unknown):
  1. HP reaches +Inf in one of two ways: a patch created by a Ruthless +Inf castle shot heals by +Inf; or finite overflow. The 2^REVITALIZE multiply and the force-heal add are unsanitized (0x3361C4C–0x3361C74, 0x3361D74), so HP becomes +Inf once heals total more than ~1.8e308. Example: one tick with the Treant's attack at the 1e300 SafeMath ceiling and ≥ 28 Revitalize stacks (≥ 27 over two ticks).
  2. A unit at +Inf HP then takes either an infinite hit, or any stalemate tick (∞ × 0.02 skips the clamp). This includes single-player stalemates, where healing is never blocked.
  3. Its HP becomes NaN. It can never die that wave, because death requires `HP == 0`.

  The Ruthless route needs Ruthless (King of Spells) and a Treant (King of Nature) on one side. The overflow route stays within King of Nature (Treant, Heartvine and Revitalize are all King of Nature; Data) but needs a Treant attack near 1e300. Whether a normal run allows either is unknown.
- **Gate.** `Heartvine.CanBeChoosen` (0x32A9730) requires a placed plot whose entity is an `Ent` (Treant). (Code)
- **Ownership (Data).** Heartvine: Owner 128 (King of Nature), `RepeatableTimes` 3. Revitalize: also King of Nature, repeatable without limit; `Revitalize.Apply` (0x32B195C) adds one stack per pick (Code). Ruthless: King of Spells (Owner 2).
- **Readers (Code (names)).** `HEARTVINE_ENABLED` is written only by `Heartvine.Apply` and read only by `Ent.Grass.Attack`. `CASTLE_INSTAKILL_CHANCE` is written only by `Ruthless.Apply` and read only by `StartCastleAttack` and `Grass.Attack`.
- **Ghost Treants fire.** The multiplayer enemy base always auto-attacks, so a ghost Treant lays grass while the viewer's troops are alive. (Code)
- **Each new patch heals at once.** A new patch's next-tick time starts at 0, so it heals on its first update; after that every 1.7 s, rescheduled from now with no catch-up (`Grass.Update` 0x335B154 / 0x335B188). A patch lives until the 16th replaces it, about 15 castle intervals. (Code)
- **Per-ally rate.** With all patches overlapping: ≈ `(1/delay) × H × (1 + floor(15 × delay / 1.7)) × 2^REVITALIZE`, about 8.86 H/s at the base 7 s delay. Below a castle delay of about 0.113 s each patch ticks only once, so the rate is about H per castle attack, bounded by one castle fire per frame and the 1/51 s building cap. (Code + Inference)
- **Targets.** Grass heals only its own side, decided by the IsEnemy flag alone. It skips exposed base targets (`PlayerBaseTarget`, 0x335BA14–0x335BA3C), so Heartvine cannot overheal a base. Without Heartvine, the same grass heals allies up to max HP. (Code)
- **Game speed.** Castle fire and grass ticks both use scaled time, so game speed scales them alike. (Inference)

### 6.3 Within-wave persistence and Devolve
- **Within a wave.** Overheal lasts until the next wave start, unless the unit mounts a Boar or Raptor. No other path resets an existing unit mid-wave: `RespawnAsAlly` instantiates a new troop (`Wave_Begin` at 0x338B944), and `ExposeTarget` creates a new `PlayerBaseTarget` (0x3312874) and only sets R = 4 on existing ones. (Code)
- **Devolve.** `Wave.<StartCombat>g__ApplyDevolve` (0x3259488) halves max HP, strength, attack speed, walk speed and crit chance through the setters (0x32596CC–0x3259724), but never writes `CurrentHP`. A devolved unit keeps a `CurrentHP` above its new max (still ≤ the old max, so ≤ 1e9). Normal heals and lifesteal then do nothing for it, and overheal survives Devolve. (Code) That the unit keeps its full pre-Devolve HP follows from Devolve running after `Wave_Begin` (Inference).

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
  - **Which card is tested.** The Owner test is on the dragged hand card (`HoverCardView.SelectedCard`, 0x32FB510). The one exception is a Bone Pile dropped on Skeletons, which tests the plot's card. (Code)
  - **Placement must succeed.** `KingdomArea.SetCard` (0x32FCD44) must return true (checked at 0x32FB990). A Jack of Rainbows card that reaches a plot any other way never counts. (Code)
  - **Challenge snapshots.** Challenge and daily-challenge runs restore the counter through `LoadGame` (0x30F06F8), so it can be non-zero before you place anything (single player only). A multiplayer run started from the hub begins at 0. (Code)
  - **Continue and multiplayer.** Continue also restores `IsMultiplayer` from the save (0x30F0094/0x30F00A0). Whether multiplayer runs are actually continued this way is unknown.
- **Ghost Reactors use the viewer's count.**
  - `Wave.Data` is written only at app start, run start and an aborted run start. Only one `GameplayData` is ever allocated, and no per-side GameplayData accessor exists.
  - GameplayData +0x16C has exactly three writers: the hand-placement increment, the player's own save restore, and a setter nothing calls. No reflection, JSON-populate or memcpy path reaches it.
  - The opponent's own count is downloaded in their snapshot but is used only by the enemy-board preview popup.
  - Result: a ghost Reactor fires one ray per Jack of Rainbows card **the viewer** has played this run. If the viewer has played none, ghost Reactors are inert.
  - Confidence: very high for the zero case. Medium-high for "N rays at count N": it rests on code reading, not a live match, and it also needs the ghost's spawn-zone object to be found (see *Spawn-zone lookup* below).
- **Troop cap.** Each ray spawns a random Rainbow troop while the static `Reactor.SpawnedTroops` is below `MaxTroops = 999` (Data).
  - The counter is shared by **every Reactor on both sides**.
  - It goes up per spawn and down through an on-dispose callback, so 999 limits Reactor troops **alive at once**, not the total per battle.
  - Each Reactor's `Wave_Begin` resets it to 0.
- **Troop stats.** `Reactor.ApplyReactorStats` (0x3345E84, the only caller of its kind) builds the troop's `EntityData` from the Reactor's **displayed** StatsSnapshot (virtual display getters) with `disableCaps = true` (0x3345F70), then sets `CurrentHP` to the uncapped max (0x3345FEC). So:
  - **HP:** no HP cap; up to about 1e300.
  - **Speed:** attack delay = 1 / the Reactor's displayed attack speed (`Building.GetAttackSpeed` 0x3329DC8, which includes `TOWERS_ATTACK_SPEED_BOOST`), or 1e8 s if that speed is ≤ 0. There is no type floor, and the snapshot applies no 99.999 tooltip cap (Code).
    - Area speed boosts stop at 99.999 uncapped hits/s through the conversion in §9.2. Policy-wide speed multipliers (the tower attack-speed policy) and Adrenaline are not converted, so the nominal rate can exceed 99.999 (Inference, untested).
    - The practical limits are one attack per entity per frame and the double advance (§9.1).
    - Walk speed is uncapped too.
  - **Still capped:** crit multiplier, crit chance and stack caps.
  - **Powers:** enchantment powers, lifesteal, Reinforce % and first-hit come from the Reactor's combat PlayData (see *Where each stat comes from* below).
  - **Hits:** outgoing hits are still clamped at the receiver.
- **Late spawns.** Troops spawned after any unit has the GoingToCastle job result (`EnemiesStartedGoingToCastle`, set at 0x337C16C) are flagged IgnoredByEnemies and registered display-only (0x3345CB0–0x3345D1C). They are not added to their side's troop list or alive count, so they can't keep a base hidden. They are still added to `Wave.Entities` (`RegisterTroop` 0x338C564), so they do take stalemate ticks. Earlier spawns are full troops: listed, targetable, and counted by bundle size + 1 (`AddTemporaryEntity` 0x330311C). (Code)
- **Ghost Reactor stats.** The ghost's area is rebuilt from the snapshot, and its displayed stats are scaled to the uploader's saved values (`SetAreaStats` ratio boost), so ghost Reactor troops carry the uploader's displayed Reactor HP.
- **Where each stat comes from** (`ApplyReactorStats` 0x3345E84) (Code):
  - **From the Reactor's display snapshot** (taken once per Reactor attack, 0x3345A3C): max HP, attack strength, walk speed, attack speed, crit multiplier and crit chance. Attack delay = `1/speed`, or 1e8 s if speed ≤ 0.
  - **From the Reactor's combat PlayData:** lifesteal, Reinforce %, first-hit multiplier and enchantment powers.
  - **Discarded:** the troop's own `IndividualBoost` (card level boost, War Horns / Summoner), the troop policies (PolicyVariables +0x260–+0x274: troop HP, strength, attack speed, walk speed, crit) and the bundle size. Troop perks and decrees therefore do nothing for Reactor troops.
  - **Tower policies instead,** through the snapshot: `TOWERS_STRENGTH_BOOST` (`Building.GetAttackStrength` 0x3329E2C) and `TOWERS_ATTACK_SPEED_BOOST` (`Building.GetAttackSpeed` 0x3329DC8).
- **Magic Bricks.** Magic Bricks lets the Reactor, and only the Reactor among buildings, take Steel Coat, Carnage and Reinforce (§8.1), so its troops can carry Steel Coats, Carnage stacks and Reinforce. With uncapped HP, one Carnage stack on a Reactor troop already reaches the 1e9 cap. The copied Reinforce's 3× and 50% bounds are relative to the troop's uncapped max HP (Inference).
- **Spawn-zone lookup (Code).** `Reactor.Wave_Begin` clears the cached spawn collider every wave. `Reactor.Attack` then looks up a tagged object: "FrontlineCollider" for a ghost Reactor, "BacklineCollider" for your own (0x3345948). If the object isn't found, or has no `PolygonCollider2D`, Attack returns before any ray (0x334597C / 0x334599C). Each troop spawns at a random point inside that collider (`GetRandomPosition`). Both objects exist and are active in the Gameplay scene (Data); their collider components were not checked.
- **Troop pool.** `Reactor.Wave_Begin` (0x3345524) fills its troop list from the global Jack of Rainbows king deck: troop cards with Owner 2048, the same list for both sides. An empty list makes Attack return (0x33458EC). (Code (names) for the fill)
- **Board timing.** In multiplayer the ghost board is built before the battle's begin event (`RefreshMultiplayerMap` → `LoadAreas` runs before its first await), so ghost Reactors get their troop list. (Code (names) for the order; Code for the call sites)
- **Side.** `Entity.set_Area` (0x335EC28) flags every entity on a multiplayer-enemy plot IsEnemy. Ghost Reactor troops spawn with `isEnemy = this.IsEnemy`, on the ghost's side. So on your device, your own Jack of Rainbows plays power up the opponent's Reactors. (Code)
- **Rays vs troops.** All N rays are drawn (`ThunderEffect.CreateRainbow` with forceSpawn). Only the troop spawn is skipped at the shared 999 cap, so a Reactor can spawn fewer troops than it draws rays. (Code)
- **What the Reactor displays.**
  - **Card text** shows only `RaysPerRainbowCard` ("+1 summoning ray per rainbow card used"), never the count (`PreProcessDescription` 0x334603C). (Code)
  - **Stats and hand-card popups** call `GetProjectiles`, so on your device they show **your** count for every Reactor, ghost Reactors included. (Code)
  - **Enemy-map preview popup** (`MultiplayerRemoteMapAreaVisual`) shows the uploader's recorded `StatsSnapshot.Projectiles`, which the battle never uses. (Code (names))

### 7.2 Warper (Code)
- **Two counters.** The static `CURRENT_MINION_QUANTITY` is for the viewer's side and `MULTIPLAYER_ENEMY_CURRENT_MINION_QUANTITY` for the ghost side, selected by `IsMultiplayerEnemy`.
- **Cap.** Each counter is compared with `WarperSO.maxMinionCap = 999` (Data, +0xA4), incremented per spawn and decremented when a minion dies. So there is a separate 999-alive pool per side, shared by all Warpers on that side.
- **Spawn spacing** is at least `spawnDelaySeconds = 0.1` s per Warper.
- **Minion stats.** `Warper.SpawnEntity` (0x33AD548) adds ratio boosts to the minion's `IndividualBoost` (0x33AE02C–0x33AE0AC). Inputs: the minion's **uncapped** `GetPlayData(true)` (md), the Warper's **capped** combat PlayData (wp), and r = `inheritedStatsRatio` 0.5. HP factor `(md.hp + r·wp.hp)/md.hp`; strength and walk speed likewise. Attack-rate factor `(1/md.delay + r/wp.delay)·md.delay`. Crit-chance factor `1 + r·wp.critChance`.
- **Area boost.** The Warper's area boost is folded in with its HP, damage, attack-delay and walk factors reset to 1 and crit chance reset to 0, so it adds none of those.
- **Policy extras.** Only for the player's and multiplayer ghosts' Warpers (single-player enemy Warpers skip all three; branch 0x33AE178–0x33AE190): War Horns (`WAR_HORNS_BOOST`, Summoner included; 0x33AE1D0); `WARPER_SUMMONS_HP_MULTIPLIER` (+0x318, when ≠ 1); one `Boost(2, 2)` per `MEGAMINION_STACKS` (+0x3F0; 0x33AE314–0x33AE36C; stacking rule not decoded).
- **Cap.** The minion's virtual `Wave_Begin` (0x33AE408) then applies the 1e9 cap. (Code)

### 7.3 Everything else is capped (Code)
- **Spawned through a direct virtual `Wave_Begin`** (capped `GetPlayData(false)`) (Code): Pagoda and Stronghold, from their attacks (0x335E6D0 / 0x335F0CC); Warper minions (0x33AE408); Demon Altar (0x3332E44); death skeletons; `RespawnAsAlly` (Embalming, 0x338B93C); Great Hall champion (0x333CF18); Blood boss imps (0x3276D84; only `SetSpeed` afterwards); Boss Stone towers (`StrongholdTowerEnemy`); `KingdomArea.Spawn21Lvl1Imps`; `FillFormationSpecifier` spawns. Most happen mid-battle.
- **Spawned through `Troop.SpawnInBattle`** (0x3386860), which ends in the same virtual `Wave_Begin`: Splicer, Mangler, Slime, spore eggs, Gigafunghi, Abracadabra, Converter rats (Code).
- **Cemetery revive** (`Cemetery.SetupRevivedSkeleton`) adds an area boost built from two StatsSnapshot ratios (max HP, strength, attack speed, walk speed, crit multiplier), capped at the next `GetPlayData(false)` (Code (names)).
- **Converter** passes `disableCaps = true` in `Converter.<GetSummonedTroopData>g__CreateData` (0x3331F74/0x3331F90), but only to build its display card. Its actual rats spawn through the capped `Troop.SpawnInBattle`. (Its consumer was not traced.)
- **Dragons** (`DragonsDen.SpawnDragon` 0x33366F0) have no EntityData or HP. Boost = `GetWaveBoosts` + `WAR_HORNS_BOOST` + `GetDragonTransferredBoost` (Code (names)). Attack = config AttackStrength × boost, uncapped at source. Tick delay = `max(boost × config AttackDelay, 1/31 s)` (0x3336A98–0x3336AC8; Code). A Dragon is a MonoBehaviour that ticks in `Update` once its delay has passed, so it gets at most one tick per frame (about 30/s at 60 fps at the floor) and the double advance does not apply (Code (names)). Hits go through the target's `Entity.Damage`, so the 1e9 clamp applies.
- **Summoner perk.** `Boost(1 + 0.1 × level)` on six stats, folded into `WAR_HORNS_BOOST`, applied before caps.
- **Default spawn path** (`Troop.SpawnInBattle` 0x3386860) (Code): (1) `IndividualBoost += CardSo.GetLevelBoost(level)` at the spawner's card level (0x338C3BC), plus an optional extra boost (0x338C3FC); spore eggs pass `Spore.GetSporelingTransferredBoost` (Code (names)). (2) `RegisterTroop` (0x338C418) adds `WAR_HORNS_BOOST` (PolicyVariables +0x338, which carries the Summoner perk) for player and multiplayer-ghost troops (0x338C528–0x338C53C). (3) The virtual `Wave_Begin` then caps the unit.
- **Consequence.** War Horns and Summoner boost every `SpawnInBattle` spawn before the cap: Splicer, Mangler, Slime, spore eggs, Gigafunghi, Abracadabra, Converter. Warper minions (player and ghost only) and Dragons get War Horns too; Reactor troops discard it (§7.1). Demon Altar adds its area boost, a PolicyVariables boost and `GetDemonTransferredBoost` (Code (names)). No `SpawnInBattle` caller writes HP or PlayData after the spawn. (Code)
- **Preview numbers are display-only (Code).** Cemetery (0x332CE30), Converter (0x3331570), Demon Altar (0x33336F4), Mangler (0x3340344) and Spore (0x334D514) override `GetMaxHP` to return the summoned troop's preview HP; `GreatHall.GetMaxHP` multiplies by `TROOPS_MAX_HP_BOOST`; Pagoda, Dragons' Den and Stronghold have matching `GetSummoned*Stats` functions. These are called only from the building's display getters and `KingdomArea.TryGetPopupData`. The real summon is built from its own TroopSo, the boosts above and the cap.

---

## 8. Effects and the cap

| Effect | Formula (asset values are Data) | Relation to the 1e9 clamp |
|---|---|---|
| **Carnage** (`Entity.Die` → `Explode`) | Dying unit's **capped** `m_MaxHP × 0.10 × ExplosionPower` (≤ 49). Radius = `clamp(0.9 × CARNAGE_AREA_SIZE_MULTIPLIER × AREA_DAMAGE_SIZE_BOOST, 0, 19)`, independent of stacks. Passes the dying unit's Combustion and Midas powers to victims. | Each victim clamps. At 1e9 HP, 10 stacks reach the cap (9 give 9e8). A Reactor troop reaches it with 1 stack. |
| **Combustion** (`RunCombustion` 0x3363A98) | `0.2 × d_kill × stacks` (≤ 49), where d_kill is the killing hit after clamp, R and Victory multiplier. Radius `(1.0 + 0.1 × (stacks − 1)) × AREA_DAMAGE_SIZE_BOOST`, uncapped: 1.4 at 5 stacks, 5.8 at 49. Hits the dead unit's side. Up to 1,024 colliders. | 5 stacks reach the cap from a 1e9 killing hit; 4 on a Weakspot victim. In a single-player Victory wave, 25 stacks reach the clamp, but each splash goes through `Damage` again and is ×0.2, so victims lose 2e8. |
| **Smite** | On the damaged unit: ray = `0.1 × d × smitePower`. Smite power is not clamped to 49. Per-frame ray cap 9 per side (`playerSmiteRayCap = enemySmiteRayCap = 9`). Fires on stalemate ticks too. | Each ray clamps. 10 stacks reach the cap from a 1e9 hit. |
| **Static** | Flat `9 + 1 × (thunderPower − 29)` above the 29 cap, + `STATIC_ADDITIONAL_RAW_STRENGTH` (default 0) | Tiny |
| **Precision** | +1.0 first-hit multiplier per card, first attack of the wave only. An Hourglass consumes it on its silent first trigger. | Before the clamp |
| **Venom** | Each hit adds the attacker's Venom power (≤ `VenomCap` 999 per application; ×`VENOM_POLICY_MULTIPLIER` if the victim is IsEnemy, `Entity.Venom` 0x3363458) to the victim's received venom, which has **no cap**. Every 1 s (every `POISON_ENEMY_DELAY_MULTIPLIER` s on IsEnemy victims) the victim takes flat damage = received venom (`UpdateEntity` 0x335AE6C–0x335AEEC). (Code) | Each tick clamped |
| **Frost** | Freeze scales the attack delay *after* the type cap, so it always slows. Tick damage = received stacks × `FREEZE_DAMAGE_PER_STACK` (default 0), once per second, only when that policy value is ≥ 1. (Code) | Clamped |
| **Defender** | Retaliates with the value `Troop.Damage` returned | Clamped at the attacker |
| **Walls thorns** | `stacks/2 × raw` incoming | Clamped at the attacker |
| **Spike reflect** (`ENEMY_SPIKE_DAMAGE_PERCENTAGE`) | Would reflect `(p − 1) × raw` | **Never fires.** The default is 1.0, nothing writes it, and the gate needs > 1. |
| **Hourglass** | Same value to every enemy, with `author = null`: no reflection, Defender retaliation, thorns or Combustion author. The target's Smite still fires. If a Freeze, Venom or Thunder proc kills the current enemy, the rest of that pulse is skipped. | Clamped per target |
| **Hound** | `1 + 0.01 × digits(previous wave's TotalDamage)`. TotalDamage is clamped at 2,147,483,646, so the boost is ≤ ×1.10. Hound reads it before `KingdomArea.Wave_Begin` zeroes it. | Before the clamp |
| **Midas** | Gold rolls only | — |
| **Paladin** | `damageBoostToHpRatio = 1.0` | Display; combat HP capped |
| **Fireball** (`Castle.CalculateFireballDamage` 0x3356DF4) | `CastleSO.fireballDamagePerStack` (+0x94, value not read) × `FIREBALL_STACKS`. `CreateFireballAt` (0x3356BF4) ignores its damage argument. Flat; doesn't scale with attack (Code) | Clamped |
| **Dragon breath** (`Dragon.Damage`) | `_damagePerTick` per tick (Code (names)) | Clamped |
| **Exploder** (`ExploderAttack`) | `Explode(CalculateAttackDamage(attack, crit, 1))` with radius `EXPLODER_EXPLODE_RANGE_MULTIPLIER × AREA_DAMAGE_SIZE_BOOST × AttackRange` (Code (names)). `Explode` multiplies by `AREA_DAMAGE_SIZE_BOOST` again and clamps the radius to 19 (Code), so the area boost probably applies twice | Clamped per victim |

**More effect details:**
- **Carnage.** `Explode` (0x335CA74) hits only the dying unit's **enemies** (filter 0x335CE18–0x335CE38), with `author = null` and no crit. It needs damage depth ≤ 8 and the unit not already `ExplodedThisTick` (0x3363850–0x3363868). It uses `m_MaxHP`, not `CurrentHP`, so overheal (Heartvine, banners) doesn't raise Carnage damage. Chains are possible: a Carnage kill passes the dying unit's Combustion to its victims, and victims can explode in turn up to depth 8. One stack per card; `GetBoost` ignores card level. (Code)
- **Combustion: whose stacks.** `stacks` is the Combustion power of whatever dealt the killing hit, passed through `Damage`'s `combustionStacks` argument: the attacker for normal hits and Hourglass pulses, the dying unit for Carnage kills. (Code)
- **Combustion: no chain.** The splash passes 0 stacks and `author = null`, so Combustion never chains. Units it kills can still Carnage-explode with their own power, up to depth 8. The radius uses the dead unit's side's AREA_DAMAGE_SIZE_BOOST. (Code)
- **Combustion: dead stat.** `EntityData.m_CombustionRange` (constructor: `(stacks − 1) × 0.1 + 1`) and `Boost.CombustionRangeBoost` are written but never read. The radius uses only the asset fields, the stack count and `AREA_DAMAGE_SIZE_BOOST`. (Code (names))
- **Smite.** Each damaging hit (d > 0) on a Smite unit fires exactly **one** ray at a random enemy of that unit (`Smite.TriggerSpell` 0x31A8560; target pick 0x31A87C4; no loop). Rays beyond 9 per side in one frame are dropped. A Steel-Coat-blocked hit (d = 0) fires no ray. The ray's damage d is the HP the hit actually removed: after the clamp, R and the Victory multiplier, so ×0.2 in Victory waves and ×(1 + stacks/2) on a Weakspot victim. The smiting unit is the ray's author and is flagged `IsSmiting` during the call (0x31A8828), so the target doesn't Smite back. Needs depth ≤ 8. Stalemate ticks that remove HP also fire it (author null). (Code)
- **Static.** `Static.TriggerSpell` (0x31A93B0) hits `min(thunderPower, 29)` targets (0x31A94B0–0x31A94CC). `STATIC_ADDITIONAL_RAW_STRENGTH` (PV +0x1EC) is added only when the owner is not IsEnemy, read from the global `PolicyVariables.Instance`, not the per-side instance (0x31A9690–0x31A9698). Each chain hit goes through `Damage`, so R, the Victory multiplier and the clamp apply. `Entity.Thunder` (0x3364660) deals nothing to a target already flagged `IsThundered` (+0x65), and it passes the **victim's** own Midas stacks. (Code)
- **Midas.** Gold rolls only when the killed unit is IsEnemy (0x3363080). Each Midas stack passed to the killing `Damage` call rolls `Random.Range(0, 100) < goldChance` (`m_MidasTouch` +0x110) for +1 gold (goldChance not read). Direct attacks and the Hourglass pass the attacker's stacks; Carnage and Combustion splash pass the dying unit's; Static passes the victim's own. So Static and Combustion-splash kills of ordinary enemies roll no gold unless that enemy carries Midas (Inference). (Code)
- **Defender.** In `Defender.Damage` (0x3377E50), if the raw hit is > 0, the attacker is a live opposing unit and depth < 8, the Defender applies its own Freeze, Thunder and Venom procs to the attacker. It then hits the attacker for the value `Troop.Damage` returned (the capped hit, or the HP the Defender had left on a kill), with its own crit roll, Combustion and Midas, and `author = null`. The result is added to the Defender's plot counter (0x3378044 → 0x3378054). Because of the 1-HP floor, a −1 return still deals 1. Authorless hits (stalemate, Hourglass, splash) never trigger it. (Code)
- **Hourglass target.** `SetAttackEntity` (0x333DB2C) picks the nearest enemy regardless of range and keeps it until it is disposed. Range is checked only at attack time and does not reset the schedule, so after a stretch out of range the next pulse is a merged catch-up hit. (Code)
- **Hourglass stun once per combat.** On the first delivered pulse of each combat (`_attacksCount == 0`), every enemy is stunned for `(StunDurationBoost + 1) × HOURGLASS_EXTRA_STUN_DURATION` (`AddImmobilization` 0x333DF18, `GetStunDuration` 0x333E050). (Code)
- **Hourglass Combustion still fires.** The Hourglass passes its own Combustion and Midas powers to every target (0x333DF80–0x333DFAC), so its kills trigger Combustion with the Hourglass's stacks. `author = null` only removes reactions and the achievement credit. (Code)
- **Hourglass early exit.** When an on-hit proc kills a target (0x333DF70), the pulse ends without `AddDamage` and `_attacksCount++`, so none of that pulse's damage reaches the plot counter, and if it was the first pulse the stun applies again on the next one. (Code)
- **Horologist.** `HOURGLASS_ATTACK_SPEED_MULTIPLIER` is applied once, at first placement, as an ordinary speed boost (`ApplyFirstPlacementPolicyModifiers` 0x32FF434–0x32FF570). It goes through the 99.999 conversion and is wasted between 9 and 99.999. (Code)
- **Hound: once per plot.** `WaveBeginOnceEffect` runs once per plot, on its first live entity (0x330C584–0x330C5A0), so a Hound plot gives one damage boost per wave whatever its troop count. Targets: adjacent troop plots, adjacent boost-receiving buildings except a WallMaker (unless it is the castle), and the castle. (Code)
- **Paladin.** `KingdomArea.PreProcessBoost` turns damage boosts into HP boosts at `damageBoostToHpRatio` (1.0): either `HPBoost ×= (maxHP + strength × (dmgBoost − 1) × ratio) / maxHP` (absolute strength gain becomes absolute HP), or `HPBoost ×= 1 + (dmgBoost − 1) × ratio`. Strength that came from converted speed counts too (0x32F04AC–0x32F057C). Display only; combat HP stays capped. (Code (names))

### 8.1 Magic Bricks (enchanting buildings)
- **What it is.** A Rainbow **decree** (`Owner = JackOfRainbow`), not repeatable.
- **What it does.** `MagicBricks.Apply` (0x32AB7F0) sets `MAGIC_BRICKS_ENABLED` and creates **3 distinct random** enchantment cards from `[MidasTouch, Venom, Static, Adrenaline, Freeze, Combustion, Mantra]`.
- **How rare.** Policies have no rarity field. Each decree offer includes one Rainbow decree with probability `PolicyStoreSO.DefaultSpecialChance (0.18) × RAINBOW_CHANCE_MULTIPLIER` (default 1, raised by the Lucky perk), picked uniformly from eligible Rainbow policies. With all 18 eligible, that is about 1% per offer, and that is a floor (see below).
- **Eligibility** comes from each spell's `CanPlace`:

| Enchantment | Buildings |
|---|---|
| Steel Coat, Carnage | Reactor only, with Magic Bricks |
| Combustion, Static, Midas, Adrenaline, Freeze, Precision, Smite (identical code, `Combustion.CanPlace` 0x30AA25C) | Offensive BuildSo except Castle, Cemetery, Spire, Repeater, with Magic Bricks |
| Reinforce | Demon Altar, Cemetery, Converter, Mangler, Reactor, with Magic Bricks |
| Chaos Shields | Wallmaker, Amplifier, Cemetery, Demon Altar **without** Magic Bricks; Reactor with it |
| Mantra | Offensive non-castle buildings that receive boosts, or WallMaker, with Magic Bricks |
| Venom | As Combustion; also a castle with a Warlord placed |

**Rainbow-offer odds.**
- **Formula.** `P(Magic Bricks in an offer) = 0.18 × RAINBOW_CHANCE_MULTIPLIER / n`, where n ≤ 18 is the number of eligible Rainbow decrees. The roll happens only if the pool is non-empty, and the pick replaces one random slot. (Code)
- **What shrinks n:** non-repeatable Rainbow decrees already taken; a decree's `CanBeChoosen` failing; joker runs; "Policy_Relics" removed when GameplayData +0x1B8 ≠ 0. So about 1% is the minimum at default luck, not an average.
- **Lucky** is the only writer of the multiplier: `mult ×= 1 + level × Lucky+0x4C` (`Lucky.Apply` 0x32BFC08). Offer size = max(0, 3 + PolicyVariables+0x1C8) decrees. The Merchant uses the same 0.18 × multiplier; whether it can offer decrees is unknown. (Code)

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
  - The base Troop, Building, Hourglass and Reactor attack methods don't write `m_NextAttack`. Exceptions (Code):
    - **Converter, Doomstower and Trapper** reset it to now only on special branches; their normal attacks still double-advance. Converter: when its Freeze, Venom or Thunder power kills the current enemy (0x33311E4). Doomstower: when its target is null or invalid (0x3335C78). Trapper: on its one-time reposition (0x338830C).
    - **Shaman** deals a fixed 1.0 damage when attacking an enemy and sets `m_NextAttack = now + 1` (0x3385918–0x3385948), so its interval is 1 + d + j.
    - **CastleBase.StartCastleAttack** also writes it (Code (names)). Castle and Warlord base attacks run on a separate scheduler anyway.
    - **Repeater and Spire** (heal rays) never use `AttackCaller`. **Dispenser and Reflector** re-pick their target every update, which breaks same-target merging whenever the target changes.
    - Only Defender, Troop, Boss and Warper override `AttackCaller`. Troop's override (0x3389584) only gates on time and calls the base; the other three add gates, and whether they keep the double advance was not checked.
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

**Damage ceiling, update starvation and backlog bursts:**
- **Ceiling.** From the long-run identity, damage per game second is at most `1/(1.1d)` strength units: 28.2 for troops, 46.4 for buildings, 8.18 for Hourglass/Reactor. That is also the hit rate the game would have without the double advance. (Sim)
- **Troop update starvation.** Troops update in a round-robin of 700 per frame (`EntityUpdatesPerFrame`; buildings update every frame). With N troop entities alive on both sides combined, each troop updates every ceil(N/700) frames. At 60 fps and 3× speed, updating every 5 frames (2,801–3,500 entities) gives 4.0 hits and 24.2 strength units per game second, with counts up to 7. (Code for the budget; Sim for the rates)
- **Capped damage scales with frame rate.** Each executed attack is one Damage call with one 1e9 clamp. Once hits are at the cap, damage per game second per attacker is at most 1e9 × min(effective attack rate, updates per game second), and updates per game second = fps / (ceil(N/700) × game speed). Low frame rates, big armies and high game speed all cut capped damage per game second, while timers, heals and regeneration run on game time. (Inference from Code)
- **Backlog bursts.** The catch-up loop has no cap. The hit text shows the full product; HP loss is clamped once (Code + Sim). Simulated: a 1 s stun at 1/31 gives one hit with count 29 (worth one hit against the cap); a 1.2 s Hourglass gap gives 9; a 3 s gap on a 1/51 tower gives 139. Backlog builds up during stuns or Orchard roots, while the target is alive but out of range, while CanAttack/AttackBlocked/Alert block, after the dispose callback clears the target, and while the other side has no live units (0x335AF3C/0x335AF8C). It does not build while `EntitiesCanAct` is false (clamp at 0x335AF44–0x335AF70).
- **Stuns delay damage more than they remove it.** A stunned unit's next attack on the same target merges the stunned time, so below the cap stuns cost it little damage, and an Hourglass stun makes the enemies' next hits bigger. Procs (Freeze, Venom, Thunder, stuns) happen once per executed attack and Smite once per Damage call, so merging loses procs. (Inference)
- **Resets** (Code). The −5 value set by `Wave_Begin` (0x3364940) protects each wave's first attack from backlog; `m_LastAttackEntity` is never reset between waves. When a target becomes invalid, `AttackAvailable` (0x33628F4–0x3362924) sets the −5 sentinel after the time check, so it never makes an attack early; it only discards lag. Combat start schedules the first attack at now + U[0, d/5) (`OnCombatOnChange` 0x3364C8C).
- **Frame time.** The project's Time setting "Maximum Allowed Timestep" (`Time.maximumDeltaTime`) is **1.0 s**, not Unity's 0.333 s default, and the code never changes it (Data). So one slow frame can advance up to about a second of real time (times game speed; how Unity combines the two was not checked). A count of 2 for a 1/9 attacker needs a frame gap above d + j, about 0.11–0.13 game seconds.

**Base attacks use a separate scheduler** (Code). `CastleBase.Wave_Begin` and `WarlordManager.Wave_Begin` register through `PlayerBase.SetupAttack` (0x331244C). The first attack fires immediately (next-attack time −1 → 0, 0x3311CB8–0x3311CC4). `PlayerBase.Update` (0x3311784) checks `time ≥ next` (0x3311D28), sets `next = now + delay` (0x3311E38–0x3311E58) and fires once (0x3311E9C): at most one fire per frame, a single advance, no catch-up merge (`StartCastleAttack` passes count 1, 0x33589C8). It fires only while Running, CombatOn and EntitiesCanAct are set and opposing troops are alive (0x33119D8–0x3311A38). The ghost base always auto-attacks (0x3311A3C–0x3311A84). So the double advance and catch-up don't apply to base attacks (Inference: no other castle attack path was seen).

**Other speed modifiers:**
- **Manipulative.** `Entity.GetWaveBoosts` (0x33657B4–0x33658A8) multiplies attack speed by `0.95^MANIPULATIVE_STACKS` (PV +0x3F4), read from the **opposing** side's PolicyVariables. It applies to the viewer's units and to ghost units; single-player enemies get neither this nor area boosts (0x33658B8–0x3365924). It slows **before** the type cap, so a unit whose uncapped speed is at least cap / 0.95^n is unaffected. At 99.999 uncapped, up to 13 stacks do nothing to a building, 22 to a troop and 46 to an Hourglass (Inference). It is never converted to damage, and it lowers the h the conversion uses. (Code)
- **Freeze stacks.** `CalculateNextAttack` (0x336183C) weights the per-stack Freeze term by `Clamp(d − 1, 0, receivedFreeze)` (0x3361974–0x33619C0), which is 0 whenever the attack delay d ≤ 1 s. Units attacking more than once per second get only the first-freeze slow (`d × firstFreezeAttackDelayMultiplier × FREEZE_EFFECT_MULTIPLIER`), however many stacks they carry. The code uses `d − 1` where `receivedFreeze − 1` was probably intended. (Code)
- **Adrenaline.** Each tick (`UpdateEntity` 0x335AA08–0x335AB68) multiplies the current, already-clamped attack speed by `1 + perStack × stacks` through the clamped setter. It compounds up to the type cap, is never converted, and pulls the next attack forward to at most now + d + jitter. While combat is off, `UpdateEntity` keeps `m_NextAttack ≥ now` (0x335AF44–0x335AF70), so no backlog carries into a battle. (Code)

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
- **h** is the uncapped rate from `GetPlayData(true)` of the area's first alive entity (`GetEntityData` 0x32F1940): current area boost, individual boosts, policy speed multipliers and Manipulative, but not Adrenaline. Each `AddBoost` is converted once, when applied, against h at that moment. (Code)
- **Additive, not multiplicative.** The result is `s + (m − k)`, not `s × m`. A tower at 60 uncapped hits/s (above its 51 cap) has k = 1.67, so a ×2 speed card gives ×1.33 damage and no real speed. At h ≥ 99.999, a card with ×2 damage and ×2 speed gives ×3 damage, not ×4. (Code; the examples are arithmetic)
- **Paths that skip the conversion:** spell restore from a snapshot (`RestoreRemainingSpellBoost` → `ApplyProcessedBoost`), save load (`GameplayManager.SetAreaStats`, which rebuilds area boosts as ratios to the saved display stats), and ghost-board rebuilds (§10.3). (Code (names))
- **Reading a popup.** An Hourglass showing 75 hits/s attacks at 9/s nominal (~4.1/s effective), and none of that speed converts, because 75 < 99.999. (Code)
- **The Hourglass proposal** would need a per-type threshold. Lowering the global `TooltipHitsPerSecondCap` to 9 would make troops and towers trade real speed between 9 and 31/51 for damage, and would change the UI clamp. Speed applied earlier would not convert retroactively. (Inference)

---

## 10. Stalemate and battle end

### 10.1 Stalemate: `StalemateManager` (Update 0x30A0548, Damage 0x30A084C)
- **Start.** `_combatActivatedSeconds + (IsMultiplayer ? 180 : 300) ≤ Time.time`. Time.time is scaled game time; game speed sets `timeScale` to 1/2/3.
- **Clock.** `GameplayData.EnableCombat(true)` (0x327CE44) is called only from the StartCombat coroutine (0x325D430). It fires `OnCombatOnChange`, and `StalemateManager.OnCombatOnChance` (0x30A09D0) stores `_combatActivatedSeconds = Time.time`. `_lastDamageTime` is written only by the stalemate's own ticks and only spaces them 1 s apart. Recent damage never delays the stalemate. (Code)
- **Tick timing.** The first tick lands on the first frame past the threshold; each later tick on the first frame at or after the previous tick + 1 s. (Code)
- **Real time.** `Game.UpdateSpeed` (0x3296B54) sets `Time.timeScale` from WaveOptions Normal/Fast/SuperFast (1/2/3). At 3× the stalemate starts after 60 s (multiplayer) or 100 s (single player) of real time. (Code)
- **Ticks.** Every `StalemateTickDelay = 1` s, each troop in `Wave.Entities` takes `Damage(CurrentHP × 0.02)` through the normal pipeline:
  - clamped to 1e9, × R, minimum 1, Steel Coat absorbs (one stack per tick);
  - triggers Smite.
- **Per-tick loss** = `SteelCoat ≥ 1 ? 0 (one stack used) : max(min(0.02 × CurrentHP, 1e9) × R, 1) × WaveDamageMultiplier`. (Code)
  - Weakspot: a weakspotted troop loses 2% × (1 + stacks/2) per tick, 3% with one stack. Exposed bases at ×4 lose 8%.
  - Single-player Victory waves: ticks remove 0.4% of current HP with a 0.2 HP floor. A 1e9-HP unit needs about 4,440 ticks (~74 min of game time) instead of ~882 (time is Inference).
  - Each tick that removes HP fires the victim's Smite (author null, depth ≤ 8). A kill runs the normal death path. Defender retaliation and Walls thorns need an author (0x3377E50, 0x33AA0E0), so ticks never trigger them.
- **Exemptions.** Buildings derive from Entity, not Troop, so they are never on the list. Some troops are on the list but immune: `Ghost.Damage` (0x337C6BC) returns −1 and `Sporeling.Damage` (0x3387640) returns 0, so Ghost-class troops and Sporelings take no stalemate damage (and no damage through `Damage` at all). Troops flagged `InvisibleForEnemies` leave `Entity.Damage` before any damage (0x3362D14). Sporelings are flagged IgnoredByEnemies in `Awake` (0x338755C) and never count toward a side's alive total; whether Ghost-class and invisible troops count was not determined. Exposed base targets do take ticks. (Code)
- **Stop.** On a tick-eligible frame where `AlliesAlive < 1` or `EnemiesAlive == 0`, `OnDisableStalemate` (0x30A06F4) resets the start time to −1 (`Update` returns while it is negative, 0x30A05EC). Only the next combat start re-arms it (`OnCombatOnChance(true)` 0x30A09E4), so the stalemate stays off for the rest of that battle. In multiplayer a wiped side gets its base target at once and its alive count returns to 1 (`ExposeTarget` 0x3312744–0x33127D4), so ticks keep hitting the exposed base target. (Code)
- **Healing.** In multiplayer, regular healing stops while the stalemate is active: `Heal_Internal` and lifesteal (`CalculateLifeStealNewHP`) check `IsHealingBlocked` (0x30A025C = `IsMultiplayer && StalemateActive`), which covers Reinforce, Heartvine and other grass, Shaman, Spire and Repeater heals. Warlord banners still add HP. In single player healing is never blocked, so heals and lifesteal can out-heal the tick (Inference). The both-bases-exposed ×4 state does not set `StalemateActive`, so it does not block healing either. (Code)

Time to die from stalemate alone (game time, no healing or coats):

| Combat HP | Time |
|---|---|
| ≤ 1e9 | ~882 s ≈ 14.7 min (geometric to ~50 HP, then 1 per tick) |
| 5e10 | ~1,420 s |
| 1e12 | ~40 min |
| 1e15 | ~11.6 days |
| 1e20 | ~3,000 years |
| > 9.67e24 | never (ticks round away) |

A multiplayer battle between capped units therefore ends within about 17.7 min of game time, about 5.9 min at 3×.

Single player, with nothing healing: about 19.7 min of game time (300 + ~882 s). Each Steel Coat stack absorbs one tick (up to 99 more). Warlord banners keep overhealing during the multiplayer stalemate, and the immune troop classes above can stretch the 17.7 min figure. (Code for the mechanisms; times are Inference)

### 10.2 Ending a battle (Code)
- **Single player.** No base target is created. When an enemy troop's job requests castle damage, `Troop.ApplyJobResult` calls `PlayerBase.ReceivedLethalDamage` directly (0x337C3D4), so the first enemy troop to reach the castle loses the battle. In multiplayer the same event only exposes the victim's base target; the attacker's IsEnemy flag picks which base. (Code)
- **Only one result per battle.** `ReceivedLethalDamage` returns at once if the battle is no longer `Running` (0x3312D58–0x3312D80), and the first base death clears `Running` through `CompleteWave` (0x324AEFC). If both base targets die in the same frame, the first one processed decides. (Code for the guard; the same-frame case is Inference)
- **Base exposure.** A base target (Troop, `DEFAULT_MAX_HP 500` × area boost, capped) is created by `ExposeTarget` in multiplayer when:
  - a side has no counted troops, including at combat start, checked in `Wave.DiedEntity` and StartCombat; or
  - an enemy troop's job requests castle damage.
- **Battle end.** `PlayerBaseTarget.OnDeath` → `PlayerBase.ReceivedLethalDamage` (0x3312CC8):
  - **Ghost base dies:** status Won, and the opponent's locally tracked `currentHP` drops by 1.
  - **Viewer's base dies:** status Lost, then the `ReceivedDamage` coroutine (0x3313D60) picks one of four outcomes (Code):
    - **Gauntlet:** multiplayer, the current or last wave is a Victory wave (Type 5), and `Session.GauntletActive` (0x3313FD4). No life is lost; end-wave UI runs only if gauntlet enemies remain.
    - **Instant game over** (`SetLife(0)`, 0x33142C0): the last wave is a Victory wave. In single player also on an EndlessVictory wave (Type 9) when `EndlessCycle % 3 == 1`.
    - **−1 life** (`ModifyLifeBy(−1)`, 0x331434C): not multiplayer, or `forceDamage` is set (only Quit passes it), or `MaxReachedWave > ADDITIONAL_MULTIPLAYER_MULLIGAN_YEARS + 3` (PV +0x150; the Vigilant perk adds to it at 0x3392364–0x3392370; base presumably 0, so the mulligan covers years ≤ 3, Inference).
    - **Mulligan** otherwise: only a life-shield animation plays (0x3314410–0x3314488).
  - **Opponents get no mulligan.** When a ghost base dies, the opponent's tracked `currentHP` drops unconditionally, `max(0, hp − 1)` (0x3312E2C–0x3312E3C), even in years when the viewer's own loss would be free. (Code)
- **Lives** (`PlayerLife.GetMaxHealthPoints` 0x323F320): multiplayer `MultiplayerPlayerMaxLives` (5); single player the run's `GameplayData.PlayerMaxLives` (+0xA0); the asset's 3 only when no GameplayData exists. (Code)
- **No timeout, no draw.**
  - `WaveStatus` has only Not_Started, Won and Lost.
  - `GameplayData.MaxGameTime` is a session limit, not a battle timer. `Wave.GameFinishedByMaxTime` (0x3249FC4) checks it in real (unscaled) time, only while no battle is running and the player is in the placing view. When it fires, `Wave.FixedUpdate` (0x3249CB4) resets it to −1 and forces a Quit (`OnReallyQuitBtn`). It defaults to −1 (0x327BBB8) and is set only by the console command `Command_SetMaxTime` (0x31331F4), or restored from a save that holds it (0x30F0664). (Code)
- **Forfeit** (shown in multiplayer too). It sets status Lost, calls `CompleteWave`, then `ReceivedDamage(false)`, the same cost as a lost battle. One corner case differs: multiplayer, final Victory wave, exactly 1 life left. **Quit** abandons the run.
  - **Forfeit button.** `GameplayUI_PauseMenu.Show` (0x32A5648; test at 0x32A5F9C) shows it whenever a battle is `Running` and no tutorial is playing, with no multiplayer test. The opponent loses no life. Forfeit always sets `PlayerLife.IsAboutToRecieveDamage`; `Wave.EndWave` returns early when HP == 1 and that flag is set (0x324FEAC–0x324FEBC). Without the gauntlet both routes still end in game over; with the gauntlet active, forfeit costs no life (Inference). (Code)
  - **Quit** (`OnReallyQuitBtn` 0x32A7548): during a battle it sets lives to 1, marks the wave Lost and calls `ReceivedDamage(forceDamage: true)` (0x32A7894), so the last life is always taken (except the gauntlet branch, Inference). Outside a battle it sets lives to 0 and calls GameOver. In multiplayer the run is then reported through `AbandonRun`, not `SubmitRun` (0x3455AC4/0x3455B0C), so no finishing position is sent. (Code)
- **Simulation locality.**
  - Every multiplayer battle is simulated only on the viewer's device; opponents are recorded board snapshots.
  - Opponent lives are tracked locally.
  - `SubmitMultiplayerRun` is called once per run (from `OnCompleteGame` / `GameOver`) with the final position. No per-battle network call was found.
  - **Final position** (`CalculateFinalPosition` 0x3450168, computed on the client): normally 1 + the number of other opponents whose locally tracked lives are above 0; in the gauntlet, the number of gauntlet opponents lost to + 1; 1 if session data is missing. (Code)
  - **Submission** (0x3455308 → `SubmitRun` 0x3456160): year reached, final position, the viewer's own board snapshots, king id, gameVersion and final-wave troops killed. Casual runs, and runs with `DisableMultiplayerSubmitRun` (asset value 0), are marked invalid and call neither SubmitRun nor AbandonRun (0x3455634–0x3455728). (Code + Data)
  - **Matchmaking.** `StartGame` (0x34544D4) calls the matchmaking-*test* endpoint (0x3454564) with gameVersion, `usePercentileFilter = true` and isCasual; the non-test endpoint is called only by a tester and a console command. Opponent lives (`MultiplayerRunData.currentHP`) are never serialized. (Code)
- **Endless battles.** These need a side whose units the other can't remove: Reactor troops, Heartvine-healed units, or units under a fast Warlord banner stream (Inference).
  - Banners are not heal-blocked, and the stalemate removes at most 1e9 per tick per unit. With a Warlord at the 1e9 HP cap, a 9-bundle gains up to 4.5e9 per banner: about 1e9/s at the base 4.5 s delay, more with Warlord speed boosts (no floor but one banner per frame, §6.1).
  - Ghost-class troops, Sporelings and invisible troops take no stalemate damage. Single-player healing is never blocked.
  - With an unkillable ghost Reactor troop, the likely result is a loss for the viewer: the ghost's base stays hidden, the viewer's troops die, and the viewer's base gets exposed.
  - In a true stall the client offers no exit except **Forfeit** (status Lost, `CompleteWave`, `ReceivedDamage(false)`; costs what losing costs) or **Quit** (abandons the run). There is no timeout and no draw. (Code (names) for the exits; the stall outcome is Inference)

### 10.3 How ghost boards are built
- **Rebuild** (`Wave.RefreshMultiplayerMap`): fetch the opponent's board snapshot and clear the enemy areas; re-place every card by name, level and spells (`LoadAreas` 0x3257EA8 → `SetAreaCard` 0x3258354), with no card-type filter, so Reactors and Treants are rebuilt; set troop quantities, then run `ApplyAreaStats` (0x32586A0). (Code)
- **Stats** (`SetAreaStats` 0x3258A3C): reads the first alive entity's local display stats through the uncapped getters, each gated by its Show flag, and multiplies a ratio boost into the area boost: HP, damage, attack speed, walk speed and crit multiplier as saved ÷ local; crit chance as saved − local + 1. SecondaryAttackSpeedBoost and StunDurationBoost are copied straight over. The saved values are the uploader's display stats (`StatsSnapshot.TryCaptureSnapshot` 0x30F716C). An area with no alive entity throws (0x3258E04); the effect on the rest of the rebuild was not traced. (Code) That this makes the ghost display equal the uploader's assumes the display getters scale linearly with the area boost (Inference).
- **Policies.** Ghost units read the opponent snapshot's PolicyVariables (`GetInstance(true)` 0x32ABF3C). Ghost troops get their owner's troop policy multipliers, re-clamped by `set_maxHP` (`Troop.GetPlayData` 0x3387BC0); single-player enemies get none (0x3387BE4–0x3387BF8). (Code)
- **Caps still apply.** `Entity.GetPlayData` passes flags bit 11 as isEnemy (0x3365058), selecting EnemyHPCap or HPCap; both are 1e9. The ratio boost goes straight through `Boost.AddBoost`, so the speed conversion never runs on this path. (Code)

### 10.4 Single-player battles that never end
*Status: traced in the Android 1.1.1 code; steps 1–4 were re-checked in the Steam 1.0.5 Mac build (Unity Mono) and found to match. The core stall (steps 1, 2, 5 and 6) was then **confirmed in a live game** with a logging mod on Steam 1.0.5 (see "Live capture" below). The Thief/Elf branch (steps 3–4) has not been seen in a log yet. Steps are labelled Code, Data, Inference or Log. It was worked out from a player's stalls against Greed Rebellion (King of Greed), King of Nature and Jack of Chaos, using a maxed Reactor build (displayed Move Speed 1E+300).*

**How a single-player battle ends (Code).**
- **Win:** the enemies-alive counter reaches 0 (`Wave.FixedUpdate` 0x3249E28), then the wave completes 0.9 s later.
- **Loss:** only after the player's counted allies reach 0. Enemies then switch to "go to castle" (0x33A3618–0x33A3664), and the first one to arrive costs a life (0x337C3D4, §10.2).
- The enemy bar shows `enemies alive | total enemies` (0x3177EDC).

**What the counter counts (Code).** This partly answers open question 12.
- At wave start it counts every wave troop except Sporelings (0x325B27C), whatever its flags. Mid-battle enemy spawns add to it.
- It goes down only in `Wave.DiedEntity` (0x3253CFC), when a counted enemy actually dies.
- That decrement is skipped if the dying unit has the "ignored by enemies" or "invisible" flag (0x3253C9C–0x3253CA4).
- A unit removed without dying is never subtracted.
- So a counted enemy that can't be killed, or that gains one of those flags before it dies, makes the wave unwinnable by kills.
- No path in the Greed, Nature or Chaos rosters sets those flags on enemy troops. Whether Converter, Pagoda or Warper can set them on enemy troops is Not traced.

**The chain.**
1. **Reactor troops overflow their own position.**
   - **Code:** Reactor troops copy the Reactor's displayed stats with caps off (§7.1), so a displayed Move Speed of 1E+300 gives troops a walk speed of 1e300.
   - **Code:** `TroopMovementJob` works in 32-bit floats (conversion at 0x33A34D4). 1e300 becomes +Inf there, and the next step produces NaN coordinates.
   - **Inference:** a troop at a NaN position is invisible, fails every range check, so it never attacks, and never dies (≈1e300 HP).
   - **Code:** Reactor troops spawned before any unit has started for the castle count as allies alive (0x33034CC–0x33034FC).
   - **Code:** a finite but huge speed is handled correctly, because the overshoot branch snaps the troop to its target. Only a speed above the 32-bit float maximum (≈3.4e38) breaks.
2. **The nearest-target search never picks them (Code).** It compares distances with a strict `<`, and a NaN distance never compares as nearer.
3. **Enemies can follow them into NaN.** Two routes:
   - **Log + Code (any enemy):** the nearest search (`GetNearestHelper_Search`, strict `<`) can't select a unit that is already NaN, but an enemy can pick a Reactor troop in its first frames while it is still finite, and keep it as `m_AttackEntity`. A target is dropped only on death or dispose. When the target goes NaN, the enemy moving toward it goes NaN too. Seen in the second live capture below (Ballistas).
   - **Code (Thief and Elf):**
     - These two pick a random target (`GetRandomEnemy` → picker 0x336E8C0). The picker checks only flags (`(flags & 0xFFE00001) == 1`: alive, not ignored, not invisible, not disposed), not position.
     - Thief's jump is skipped for a NaN distance (`Thief.UpdateEntity` 0x3387A3C).
     - **Inference:** the Thief then walks toward the NaN point, the same movement step makes its own position NaN, and it can never return to a real position. This was emulated from the disassembly, not run in game.
4. **Result (Inference).** The enemy is invisible, never attacks, never reaches the castle, still counts on the bar, and nothing that aims by distance can hit it.
   - **Data:** all three stalled opponents field such a unit. Greed: Thief, Mercenary. Nature: Elf, Boar, Sporeling. Jack of Chaos: Soldier, Wizard, Bomber, Mercenary, **Elf**, Raptor, Defender, Ballista, Warper.
5. **The player's army stands still.**
   - **Code:** in single player an ally with no target doesn't walk (0x33A3618–0x33A3708).
   - **Code:** `Leech.SetAttackEntity` (0x337DA10) uses the standard nearest-enemy search with a range priority. Leech's "steal" is a wave-start plot effect (`WaveBeginOnceEffect`: StealPercentagePerLevel × level, capped at 100%, with CastleMinimumHP/Damage floors, added as flat boosts). It runs before `KingdomArea.Wave_Begin`, so the stolen HP is still capped at 1e9 in combat. The exact arithmetic is Not traced.
   - **Inference:** the army kills everything it can reach, then stops. Any visible remaining enemies idle too, because they march only when the player's counted allies reach 0, and vanished Reactor troops keep that count at 1 or more.
6. **Only the stalemate ends it (Code, §10.1).** Every troop on the battle list, vanished ones included, loses 2% of current HP per tick (at least 1, at most 1e9). A normal enemy dies about 882 s after ticks start, so about 20 game-minutes after combat starts, unless it heals.
7. **Why alt-tabbing "fixes" it (Data + Inference).** Run In Background is on, and focus handlers only save and refresh notification settings. So the battle keeps running while the window is in the background, and the stalemate finishes the hidden enemy. Checked in the Android data only; desktop builds use the same flag.

**Live capture (Log, Steam 1.0.5 Mac, logging mod).** Year 162, King of Greed vs King of Nomads. Three Mercenary plots, one Reactor (217 Rainbow cards, 999 troops, displayed walk speed 1e300) and the Palace castle, with Auto Attack off and no clicking.
- 0–25 s: normal fighting; enemies fell from 999 to 392 and the Mercenaries all died.
- By about 9 s every Reactor troop had a NaN position.
- From 25.7 s: 999 allies, all Reactor troops, all at NaN positions with HP 1e300, alive, without the ignored/invisible flags, so counted (`AlliesAlive = 999`). 392 enemies (Archer 229, Soldier 102, Mob 61) at finite positions with HP 1e9, all targetable and counted, and **all idle with no target**. The castle-march flag stayed false.
- 26–200 s: zero hits and zero kills. Kills resumed at about 220 s, probably from the castle (not confirmed).
- **Stalemate (Log).** `stalemate_start` came at 300.1 game seconds, and earlier castle clicks didn't delay it. Ticks then arrived about once per game second. Enemies lost 2% of current HP per tick (1e9 down to about 1.94e5 by 748 s, with 343 still alive). All 999 Reactor troops recorded no HP change on every tick: 2% × 1e300 is clamped to 1e9 in `Entity.Damage`, and 1e300 − 1e9 rounds back to 1e300 in a double. That matches §10.1's ~880 ticks for a 1e9-HP unit. The battle was ended by hand before that.
- So no Thief or Elf is needed. When every counted ally is a NaN Reactor troop, **visible, ordinary enemies stand idle**: their nearest search never picks a NaN unit (step 2), and they don't march because allies are still counted (step 5). Steps 3–4 are a second way to reach the same state, with enemies hidden as well.

**The castle can break the first kind of stall, not the second (Code, from the Steam build).** The Palace fires an area blast at the nearest or a random enemy, with no range limit. Castles fire on their own only with **Auto Attack** on (or the Mothership's forced auto-attack); otherwise only while the player holds the attack button. That ends a stall of idle enemies at finite positions, which is probably why most such fights still end. It can't end a stall where the remaining enemies are themselves NaN: Stronghold towers use `GetNearestEnemy`, which skips NaN units, and the Palace's blast would land at a NaN point and hit nothing. Then only stalemate ticks finish it.

**Second live capture (Log).** Year 165, King of Greed vs King of Stone; the player's castle was a Stronghold after Randomify. At 457 s, during the stalemate, 140 Ballista enemies were alive, **all at NaN positions**, each holding a NaN Reactor troop as its attack target. All 999 allies were NaN Reactor troops. No castle can reach these enemies; only stalemate ticks (2% of current HP, at least 1 per hit) can.

**Display-only spawns (Log + Code).** If no allies are alive when the Reactor fires (`EnemiesStartedGoingToCastle` already set), its troops spawn display-only: `IgnoredByEnemies` and not counted. Enemies then walk straight to the castle. In the log this lost two battles about 2.5 s in, after the player removed the plot troops that had been alive at the first Reactor volley.

**Still open (Log).** In earlier fights up to 888 enemies per battle also got NaN positions and were still killed. How they died is not yet known; a later logger version records each kill's source.

**Related facts (Code).**
- **Rays don't mean troops.** `Reactor.Attack` draws its rays before the 999-alive check (0x3345B04). The shared counter goes down only when a Reactor troop is removed, which vanished troops never are. So after 999 spawns the rays are decoration for the rest of the battle.
- **Spawn point.** Troops spawn at a random point in the backline area, where the rays end, and stay visible there until they acquire a target.
- **"+N" on the bar (Steam 1.0.5 code).** The enemy bar shows `EnemiesAlive | TotalEnemies`. The total gets a "+" in front when it equals the wave's MaxUnits cap. So "6 | +999" means 6 enemies are still counted in a wave capped at 999. It has nothing to do with Reactor troops. (Late Reactor spawns do register as display-only allies, 0x3345D1C, but that isn't what this number shows.)
- **Not the cause:**
  - Greed Rebellion is a normal wave from the player's own king's deck (`Wave.ChooseEnemies` 0x324DE9C). Single-player enemies get difficulty scaling only, with policy powers at 0 (0x32445AC).
  - Reactor troops always take the Reactor's side (0x3345B3C).
  - The Greed, Nature and Chaos decks contain no King of Rainbows units.
  - Boss +Inf hits (Boss_Greed, Joker, Chaos66, Chaos99) occur only in years 33, 66 and 99.
- **Blinking.** `Troop.Blink` has one caller, `Entity.Damage`, when a Steel Coat absorbs a hit (shown as 0). Ordinary hits and stalemate ticks show only a number (unless Hide battle damage is on) and blood (if Blood is on). So a unit that isn't blinking just isn't spending coats.
- **Not traced:** whether towers that pick random targets (Doomstower, Trebuchet, Scout Tower, Dispenser, Reflector) can land a hit on a vanished enemy. They can pick one, but their shots travel toward a NaN point.

**Workaround (Inference from the above).** Keep the Reactor's displayed Move Speed well below ≈1E+38. Turn Auto Attack on so the castle keeps firing; this helps only while the remaining enemies are at real positions. Keep some plot troops alive at the first Reactor volley, so its troops aren't display-only. A battle that is already stuck can be left running at 3× in the background, or forfeited, which costs a life.

---

## 11. What on-screen numbers are

| UI | Meaning |
|---|---|
| Popup Health / Damage | Uncapped display getters. They saturate at 1e300, except troop HP **and** troop Damage, whose final policy multiply is unsanitized (`Troop.GetMaxHP` 0x338B340, `Troop.GetAttackStrength` 0x338B390): they can exceed 1e300 or become infinite. Infinite Damage shows the localized "Infinity" term; Health has no such substitution (`set_Attack` 0x32EAF4C vs `set_Health` 0x32EACAC). (Code) |
| Popup attack speed | Uncapped display value. Shows "99.999 (MAX)" when the value is ≥ 99.999, > 99.99, or formats as "100" (`GetDisplayedAttackSpeed` 0x32EB364). This is the tooltip cap, not the combat cap: a troop showing 60/s still attacks at most 31/s nominal (~14 effective, §9.1). (Code) |
| Grouped troops' popup | One troop's stats |
| Floating damage numbers | `max(raw × R, 1)`: pre-clamp, includes Weakspot/×4, excludes the Victory multiplier, 0 on a Steel Coat block. Red = hits on the player's own units (a crit adds "!" but stays red). White = hits on enemies; orange with "!" = a crit on an enemy. Purple = venom ticks; light blue = frost ticks; rainbow = first-hit (Precision) hits from non-enemy attackers (0x3358BD4–0x3358C04); gray "0" at 1.5× size = blocked by Steel Coat. Crits are drawn at 1.1× size (`HitEffect.Request` 0x3268490). Colour = `custom ?? (target IsEnemy ? Allies : Enemies)` (`CreateHitEffect` 0x3363F58). Scientific notation from 1e7. |
| Per-plot "damage dealt" (`KingdomArea.AddDamage`) | Sum of `Damage` return values (capped × R × multiplier, or the target's remaining HP on a kill), clamped to [0, 2,147,483,646]. Exceptions: castle hits add raw; Raptor adds raw strength; Treant grass adds its healing. `Troop.Attack` adds the return value without checking it is > 0, so a −1 return (Ghost-class or invisible target) lowers the counter by 1 (0x3385E18–0x3385E28). Spire and Repeater add their heal amount, Boar adds `damage − damage/x`, Orbiter adds 0. Visible ceiling "2.15E+9"; resets at every wave start. (Code) |
| HP bars (bosses, bases, walls) | Combat CurrentHP / combat max HP. Walls update their bar **before** applying the hit, so a wall's bar always shows the state before the latest hit. (Code) |
| Hit number vs popup Damage | The number is `raw × R`, where raw = combat attack × (first-hit + catch-up count − 1) × crit factor (`m_CritMultiplier × CRITICAL_MULTIPLIER`). Combat attack includes the bundle size k, while the popup shows one troop. R adds Weakspot (×1.5 per stack) or ×4 on an exposed base. So a hit number can be many times the popup's Damage. (Code for each factor) |
| Popup when no unit on the plot is alive | Values from the wave-start `StatsSnapshot`, captured with the same uncapped getters (`TryGetPopupData` 0x32F6610) (Code) |
| Popup crit multiplier | `clamp(critMult, 0.001, 999) × CRITICAL_MULTIPLIER`, the combat formula (Code) |
| Reactor popup HP / Damage | Exactly its troops' combat HP and attack. `Reactor.ShowHP`/`ShowAttack` return true (0x33461C0/0x33461C8), and troops are built from this snapshot with caps disabled (Code) |

**The "1e7 Hourglass, 1e8 hit text" report.** A building popup's Damage includes TOWERS_STRENGTH_BOOST, as combat does, but excludes first-hit, the catch-up count, crit and the target's R. A hit about 10× the popup can come from a crit (text ends in "!"), Weakspot R, or a merged count of about 10 (plain text; about 1.1–1.2 s of retained schedule, plausible because the Hourglass keeps its nearest target even out of range). Which one applied in that run can't be told from the code. (Code + Inference)

**Floating numbers: more detail.**
- **Setting.** Numbers appear only while the Damage Indicators option is on (gameplay settings byte +0x1E). (Code)
- **Special values.** A raw +Infinity hit prints the localized "Infinity" term (`PopUp_Infinity`); NaN prints nothing (`HitEffect.Request` 0x3268490). (Code)
- **No number at all** for hits on Buildings, Sporelings, Ghost-class units and `CastleBase`, because their overrides never call the base method. (Code)
- **Precision.** From 1e7 up the format is `0.##E+0` (`Global.GetScientificNotation` 0x327E708): 3 significant digits, so differences under about 0.5% don't show. (Code)
- **Heal numbers.** Heals and Reinforce ticks also produce numbers. `Heal_Internal` text shows the heal after Revitalize but before the clamp to max, and Reinforce text shows `pct × max × r` before its 3× / 50% limits (0x335ACC8), so heal numbers can exceed the HP restored. (Code)

*Note:* about 15 building classes override `GetMaxHP`/`GetAttackStrength` (Pagoda, Stronghold, Mangler, Cemetery, DemonsAltar, GreatHall, DragonsDen, Spore, CastleBase, PlayerBaseTarget, Converter, …). Only Converter was checked, and it is uncapped.

---

## 12. Mobile vs Steam
- **No platform branches** in combat, damage, stalemate or multiplayer code paths.
- **Version string.** `MultiplayerManager.GetGameVersion` (0x343FC30) returns `WaveOptions.m_MultiplayerVersion` (`"1.0.5"`), not `Application.version` (1.1.1). It is used for matchmaking, run submission and the season card pool. Whether Steam sends the same string, and how the server partitions players, is server-side and unknown.
- **Frame-rate dependence.** Battles run on the viewer's device with its code and constants, so frame rate and game speed change hit counts for fast attackers (§9.1).
- **One observed difference.** The Smite ray cap is 9 per frame in this build, versus 5 in the Steam-based fan reference.
- **Version fallback.** `GetGameVersion` falls back to `Application.version`, minus any leading product name, only when `m_MultiplayerVersion` is empty. It has no platform test. `SetMultiplayerVersion` has no callers, and the `gameVersion` in each opponent's run data is never read on the client, so any version filtering happens server-side. (Code; Code (names) for the absence)
- **Ghost Reactors use the viewer's Rainbow count** on every platform (§7.1), a real asymmetry: a Steam ghost's Reactor is only as strong as the mobile viewer's own Jack of Rainbows play.
- The mobile-only fixes in the 1.1.1 patch notes (Orbiters, Lab Rat) don't touch combat caps (Community).

---

## 13. Settings data: `WaveOptionsSo`

Asset `WaveOptions` (referenced by the live battle scene's `Core.Wave` component and by the `Resources` fallback; an unused `WaveOptions_DEMO` holds older values (StalemateStart 90, StalemateStartMultiplayer 180, TickDelay 1, StalemateDamagePercentage 0.1), and no scene references it).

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
| EntityUpdatesPerFrame | 0x48 | 700 |
| Normal / Fast / SuperFast speed | 0x50 / 0x54 / 0x58 | 1 / 2 / 3 |
| DisableMultiplayer / DisableMultiplayerSubmitRun | — | 0 / 0 |
| EnableMultiplayerDecreePool / AutoUnlockMultiplayer | — | 1 / 0 |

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

**Where the stack caps are enforced.** `set_steelCoatPower` (0x3262300) clamps to `SteelCoatCap` (99) and `set_explosionPower` (0x3262278) to `ExplosionCap` (49), through `SafeMath.Clamp(long, max)` (0x329D1AC): negative → 0, else `min(v, min(max, 1e16))`. The Combustion, Venom, Midas and Adrenaline setters (0x32621F0–0x3262498) also always clamp to their WaveOptions caps, even with `disableCaps`. Freeze, Thunder and Smite powers are clamped only to 1e16. (Code)

**More asset values and constants:**
- Stacks per card: Carnage, Combustion, Smite and Static, 1 each. GlobalEntitySettings DefaultExplosionRange 0.9 (the Carnage base radius). PolicyStoreSO DefaultChaosChance 0.33. 18 of the 160 decrees are Rainbow (Owner 2048). (Data)
- Owners (all MaxLevel 3): Carnage, King of Blood; Combustion and Static, King of Spells; Smite and Precision, Jack of Rainbows. Perks: Ruthless, King of Spells; Summoner, King of Blood. Weakspot is All_Kings and repeatable without limit; Magic Bricks is Jack of Rainbows and not repeatable; Reactor and Gacha cards are Jack of Rainbows. (Data)
- WarperSO Min/MaxBaseSpawningRate 1/1, PerLevelSpawning 0. EntSO "Ent": MaxHP 400, CritMult 2.0, CritChance 0 (so Treant shots and grass heals crit only with crit-chance boosts, Inference). Warlord troop MaxHP 11, AttackStrength 5; WarlordSO attackRadius 2.0. BoarSO riderBoostPerHp 0.01, riderSpeedMultiplier 4.0; RaptorSO transferredStatsRatio 1.0. Policy_Heartvine: Owner 128, Repeatable 0, RepeatableTimes 3. Revitalize: Owner 128, Repeatable 1, RepeatableTimes −1. (Data)
- PolicyVariables defaults (constructor 0x32AEDAC): 1.0 for the TROOPS_* and TOWERS_* boosts, CRITICAL_MULTIPLIER, AREA_DAMAGE_SIZE_BOOST, CARNAGE_AREA_SIZE_MULTIPLIER, RAINBOW_CHANCE_MULTIPLIER, ENEMY_SPIKE_DAMAGE_PERCENTAGE, HOURGLASS_ATTACK_SPEED_MULTIPLIER, ALL_STATS_MULTIPLIER_PER_WAVE, WARPER_SUMMONS_HP; 1 for ARCHER_TARGET_COUNT_MULTIPLIER and SPIRE_RAY_COUNT_MULTIPLIER; 0 for WEAKSPOT_STACKS, CASTLE_INSTAKILL_CHANCE, the CRITICAL_CHANCE boosts, STATIC_ADDITIONAL_RAW_STRENGTH, FREEZE_DAMAGE_PER_STACK, MAGIC_BRICKS_ENABLED, HEARTVINE_ENABLED. (Code)
- Constants: 0.001 floor for max HP, walk speed and strength; 1e8 attack-delay ceiling (and the Reactor-troop delay when speed ≤ 0); 0.2 Victory-wave multiplier; 1e16 power-stack ceiling. No 1e9 literal is used anywhere in game code; the caps come only from the WaveOptions asset. (Code)
- Project settings (Data): Time "Maximum Allowed Timestep" 1.0 s; fixed timestep 1/60 s; Player "Run In Background" on, "Visible In Background" on (the Android build's project settings; the Steam build may differ).

---

## 14. Ruled out

- **"HPCap is only read by debug code."** Wrong: the `EntityData` constructor reads it by raw offset (lifted code didn't name the access). The only other readers of HPCap, EnemyHPCap and StrengthCap are three debug "super unit" console commands (0x314D59C, 0x314DA38, 0x3139124).
- **Units other than Reactor troops skipping the HP cap.** Converter's `disableCaps` appears to be display-only (its consumer was not traced; §7.3), and every other spawner goes through capped setup.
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
- **"Stalemate starts after N seconds without damage."** The clock starts at combat start.
- **"Stalemate deals 2% of max HP."** It is 2% of current HP.
- **"Stalemate can kill any unit."** Ticks are clamped at 1e9, and Ghost-class, Sporeling and invisible troops are immune.
- **"Ghost boards skip some building types."** Every placed card is rebuilt.
- **"Multiplayer battles are resolved on the server."** The client simulates them and submits once per run.
- **Ruthless compounding on Continue.** Perks are applied only on a fresh start; Continue restores PolicyVariables.
- **One Hound boost per Hound troop.** It is one per Hound plot per wave.
- **Clustering as a big nerf.** It loses stats only above 1e9/k per troop, or past 4,999 troops.
- **Retargeting beating the steady attack rate.** The −5 reset never makes an attack early.
- **Converter, Doomstower and Trapper advancing once per attack.** That happens only on special branches.
- **Magic Bricks at exactly 1% per offer.** That is the floor.

## Community claims: verdicts

| Claim | Verdict | See |
|---|---|---|
| Damage is capped at about 1e9 per hit | **True: exactly 1,000,000,000**, applied by the receiving unit. Weakspot (×1.5 per stack) and base exposure (×4) apply after it; +Infinity skips it. | §4 |
| Around 1e25 HP, 1e9 hits stop registering | **Arithmetic true** (2^83 ≈ 9.67e24), but it only applies to Reactor troops and Heartvine-overhealed units; everything else is capped at 1e9 HP. | §5.3 |
| A boosted Reactor spawns troops above the HP cap; other buildings may too | **True for Reactor** (caps off, displayed stats). **False for every other building.** | §7 |
| Cards show E100+ while battle values are capped | **True.** Display and combat use different functions. | §5.1, §11 |
| Buildings can only be enchanted through a rare effect | **Mostly true.** It is a rare Rainbow decree (Magic Bricks) with a per-enchantment building list, and Chaos Shields goes on four buildings without it. | §8.1 |
| Hourglass should convert speed to damage from 9 | A proposal. The code converts only past 99.999. | §9.2 |
| Attack caps 9/31/51 per second; tooltip 99.999 | **True as caps.** Effective rates are about 45% of them (double advance). | §9.1 |
| Speed converts to damage only past 99.999 | **True.** | §9.2 |
| Precision ceiling 1e9; Frost bearer cap 1e16 | **True.** Precision adds +1 first-hit multiplier per card before the normal clamp; 1e16 is the generic stack-counter ceiling. | §4.4, §8 |
| Carnage 10% of max HP per stack, up to 49 | **True** (0.10 in the asset). Max HP is capped, so 10 stacks reach 1e9. | §8 |
| No spawn formulas exist | **Now found.** | §7 |
| An overflow patch existed | The code still has an overflow guard: NaN or Infinity → 1e300, values above 1e300 → 1e300. | §4.4 |
| HP is stored as a double | **True.** | §5.3 |
| Reactor troops skip the HP clamp | **True.** | §7.1 |
| Reactor damage is capped | **Per hit: true** (clamped at the target). **Attack rate: not capped.** | §7.1 |
| Warlord banners give at most 5e8 HP | **True per single troop.** A 9-troop bundle gets 4.5e9 per banner, and current HP keeps stacking with each banner. | §6.1 |
| Banners give 100% of the Warlord's damage regardless of display | **Half true.** The banner uses the Warlord's combat attack stat, which has no cap; it makes no difference, because every hit is clamped at the target. | §6.1 |
| Weakspot applies after the cap (1.5e9 with one stack) | **True.** Triggered by Freeze, Venom or an Orchard root, once per unit per wave. | §4.2 |
| Carnage: 10 stacks reach the ceiling at capped HP | **True.** | §8 |
| Steel Coat caps at 99, one protection each | **True.** Each coat absorbs one hit of any size, including instakills and stalemate ticks. | §4.1 |
| Carnage and Combustion cap at 49 stacks | **True.** | §13 |
| Combustion reaches the ceiling at 5 stacks; more stacks add radius | **True** for 1e9 killing hits (0.2 per stack; radius +0.1 per extra stack). | §8 |
| 81 + ceil((Population − 81)/ClusterSize), bundles of 4 from 300 and 9 from 1,800 | **False.** Thresholds are 100/450 and there is no fixed block of 81. | §5.2 |
| Stalemate starts after a stretch with no damage | **False.** It counts from combat start (300 s single player, 180 s multiplayer, game time). | §10.1 |

## 15. Open questions

1. **Double advance in play.** Does it show up? A 10 s Hourglass pulse count settles it.
2. **Steam code.** Exact Steam 1.0.5 code; details may differ, such as the Smite ray cap. The Windows build is also IL2CPP and could be analysed the same way.
3. **iOS.** Parity with Android is assumed, not checked (the build is encrypted).
4. **Server matchmaking.** Partitioning by `gameVersion` isn't visible client-side.
5. **Ruthless with a Treant.** Can Ruthless (King of Spells) and a Treant with Heartvine (King of Nature) coexist in one run? Separately, can a Treant's attack reach the ~1e300 range where Revitalize overflows heals to +Inf without Ruthless (§6.2)?
6. **Revitalize on ghosts.** Ghost entities carry IsEnemy (`Entity.set_Area`). Open: whether `Heal_Internal`'s non-enemy test reads that flag, which decides whether ghost Heartvine heals get Revitalize doubling.
7. **Reinforce values.** The per-stack Reinforce percentage and `Reinforce.effectTickDelaySeconds`; the formula is in §6.1.
8. **Level-up drops.** Whether dropping a Jack of Rainbows card onto an existing building to level it increments the ray counter. A drop counts only if `KingdomArea.SetCard` (0x32FCD44) returns true; whether it does when the drop levels up an existing building is unchecked.
9. **Base-attack slot.** Whether Warlord or castle wins the shared base-attack slot when both are present.
10. **Ghost spawn zone.** Does "FrontlineCollider" carry a `PolygonCollider2D` in multiplayer? If not, ghost Reactors never fire, whatever the count.
11. **Jack of Rainbows cards in multiplayer.** Can kings other than Jack of Rainbows obtain them? This decides how often the viewer's count is non-zero.
12. **Alive counts.** Partly answered in §10.4: the enemy counter includes every wave troop except Sporelings, whatever its flags, and skips the decrement for units that die flagged as ignored or invisible. Still open: whether Converter, Pagoda or Warper ever set those flags on enemy troops, and whether the ally count behaves the same way.
26. **Reactor speed overflow in play.** The core stall and enemies following Reactor troops into NaN are both confirmed in live logs (§10.4). Still to see in a log: the Thief/Elf random-pick route, how enemies at NaN positions were still killed in some fights, and the stall clearing once the Reactor's displayed Move Speed stays below ≈1E+38.
13. **Mid-battle re-caps.** Only `Entity.Wave_Begin` stores a fresh `GetPlayData`. Does any mid-battle path (Boar/Raptor `Mount`, `RespawnAsAlly`, `ApplyDevolve`, or an unresolved troop vtable +0x468 call in `Reactor.Attack` at 0x3345CAC) re-cap a Reactor troop or wipe overheal?
14. **AttackCaller overrides.** Do the Defender, Boss and Warper overrides keep the double advance?
15. **Hourglass list.** It walks its enemy list by index with the count read once (0x333DEB0). Do kills during a pulse skip enemies or throw?
16. **Catch-up hang.** For uncapped-delay units (Reactor troops), the catch-up loop runs (now − base)/d times per frame, so a tiny enough d would hang it. Theoretical while Reactor display speed stays near 99.999.
17. **Kill timing.** After a kill, which comes first: the attacker seeing the dead target (lag dropped) or the dispose callback (old schedule kept, so a merge is possible)?
18. **Opponent lives.** What are an opponent's starting tracked lives, what happens at 0, and what does the server do with the submitted position?
19. **Wat's multiplier.** The value of `PalaceSO+0x84`.
20. **Card level.** The Carnage, Combustion, Static, Smite and Precision `GetBoost` methods ignore card level. `SpellSo.First` applies a non-tome spell `3 × PolicyVariables+0x254 + 1` times (field not identified). How level changes the number of applications is untraced.
21. **Allies masks.** Which entity kinds the grass heal mask and the banner mask include (for example, whether banners buff buildings or base targets).
22. **Boost stacking.** `Boost.AddBoost` multiplies `AttackDelayBoost`; the rule for HP and damage fields was not decoded (War Horns, Summoner, Megaminion, transferred boosts).
23. **First-placement multipliers.** Do HP decrees read at first placement reach cards placed before the pick?
24. **Unchecked +0x58 stores.** Two possible uncapped `CurrentHP` writers (`Spells/Singularity.Apply`, `KingdomArea.ApplyProcessedBoost`) were flagged but not checked; +0x58 is also `EntityData.m_AttackStrength`.
25. **Challenge runs and perks.** Do snapshot-started runs skip perks unless they are baked into the snapshot? Can a multiplayer run be continued from the main menu?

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
