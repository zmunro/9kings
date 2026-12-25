# 9 Kings: the hidden combat caps

**The short version:** the stats on your screen have no cap, but the numbers the fight actually uses do. A tower showing 1e40 damage hits no harder than one at 1e9 (1 billion). A unit showing 1e90 HP dies like one with 1e9.

*Datamined from the game's code (Android v1.1.1, official Play Store version), December 2026. iPhone couldn't be checked but should be the same. The main caps (1e9, 99, 49, 9/31/51, 99.999) match the [Steam 1.0.5 fan reference](https://quantfieldnotes.github.io/9-kings-quick-reference/). A separate reviewer re-checked each point and tried to prove it wrong. Formulas and evidence: [technical write-up](combat-caps-technical.md).*

---

## The caps

- **Damage: at most 1e9 per hit.**
  - It's applied when the hit lands, so it covers every attacker and almost every effect (exceptions below).
  - Crits, Precision and the like make a hit bigger *before* the cap, so past 1e9 they add nothing.
- **HP: at most 1e9 in a fight** (exceptions below).
  - At the start of each wave, every unit's fight HP is set to its on-screen HP, capped at 1e9.
  - Anything above that does nothing. That's why units showing 1e21 to 1e91 HP die to a single 1e9 hit.
- **Big plots fight in bundles.**
  - Plots with 100 to 449 troops fight in bundles of 4; plots with 450+ fight in bundles of 9. Boar and Raptor are never bundled.
  - At the start of each battle, leftovers that don't fill a bundle fight as single troops (for example, 299 troops = 74 bundles of 4 + 3 singles). Troops added mid-wave can form one smaller bundle until the wave ends.
  - Each bundle shares **one** HP pool: its troops' HP added up, capped at 1e9. The popup still shows one troop's stats.
  - A plot sends at most 4,999 troops into a fight.
  - *A Discord formula with bundles from 300 and 1,800 and a fixed 81 singles doesn't match the code. The only 81 in troop code is the old Mecha merge. Details: [technical write-up §5.2](combat-caps-technical.md#52-troop-grouping-clusters).*

## Exceptions to the damage cap

| Effect | What it does |
|---|---|
| **Weakspot** | Multiplies *after* the cap: 1 stack = 1.5e9 per hit, 2 stacks = 2e9, and so on. It's applied the first time each wave a target gets Freeze, Venom or an Orchard root. |
| **Base Stalemate** | If both bases get exposed before the normal stalemate starts, they take ×4 (4e9 per hit). |
| **Instakills** | Ruthless castle shots (5% chance per perk level) ignore the cap and kill any HP. Bosses are usually immune. |
| **Steel Coat** | Not an exception, a block: each coat stops one hit of *any* size, including instakills and stalemate ticks. Max 99. |

*(A base is "exposed", meaning attackable, when its side has no troops left or an enemy reaches its castle.)*

Everything else is capped per hit: Carnage, Combustion, Smite, Static, Venom, Frost, reflects and the 2%-per-second stalemate ticks.

**Enchantment numbers:**
- **Carnage:** 10% of the dying unit's fight HP per stack. At 1e9 HP, 10 stacks reach the cap. Max 49 stacks.
- **Combustion:** 20% of the killing hit (after the cap) per stack. With 1e9 killing hits, 5 stacks reach the cap and more only widen the blast. Max 49.
- **Smite:** 10% of the damage its unit takes, per stack. From a 1e9 hit, 10 stacks reach the cap.
- **Static:** 9 flat damage, +1 per stack above 29. Tiny.

## Units that *can* go above 1e9 HP

- **Reactor troops.** They copy the Reactor's on-screen stats with no caps, so their HP can be enormous and their attack speed isn't capped. Their hits are still capped at 1e9.
- **Heartvine** (Treant decree). Treant attacks heal allies for the Treant's full on-screen attack, past max HP, with **no limit**. Each Revitalize pick doubles the heal on your own units. A ghost's Treant does this for the ghost's units too.
- **Smaller overheal:**
  - Warlord banners: up to +5e8 HP per troop per banner (4.5e9 for a 9-troop bundle), stacking with each banner.
  - Reinforce: up to 3× max HP.
  - Wallmakers: each adds its HP (up to 1e9) to the walls, so walls can go past 1e9.
- **All overheal resets** at the next wave.
- **Every other summon is capped at 1e9:** Warper, Pagoda, Stronghold, Demon Altar, skeletons, Great Hall, Converter and the rest.

A unit with 1e15+ HP can't realistically be killed by 1e9 hits. Above about 1e25, a 1e9 hit doesn't lower its HP at all: the number is too big for the game to register the change.

## Reactor in multiplayer

- **Rays per attack = the number of Jack of Rainbows cards *you've* played this run.**
  - Placing a Reactor or a Gacha card counts too.
  - The count lasts the whole run, including after Continue.
- **The ghost's Reactor uses *your* count, not theirs.**
  - If you've played zero, ghost Reactors do nothing in your battle.
  - The ray number in their preview popup is *their* count, not what you'll face.
- **Troop limits:**
  - Reactors: 999 troops alive at once, shared by *both* sides.
  - Warpers: a separate 999 per side.
- **What this usually means.** Once you've played Rainbow cards, ghost Reactor troops spawn with the ghost's own on-screen Reactor HP, which can be far past 1e9, so normal hits may never kill them. While they're alive, the ghost's base mostly can't be exposed. The likely result: your troops die and you lose a life.

*The 0-card case is near certain. One ray per card is from the code but hasn't been seen in a live match yet.*

## Attack speed

- **The caps:** Hourglass and Reactor 9/s, troops 31/s, buildings 51/s.
- **You really get less than half that.** A timing quirk makes each attack use up the time of two, so you get about **4.1** Hourglass pulses, **14** troop hits and **23** building hits per second. That also means an Hourglass needs about 24 s to strip 99 Steel Coats.
  - *Not yet confirmed in play. To test: count Hourglass pulses for 10 s at 1× speed. About 41 means this is right; about 82 means it isn't.*
- **Extra speed only turns into damage past 99.999.**
  - Speed between the real cap (9, 31 or 51) and 99.999 does nothing. The one exception: it still speeds up Reactor troops.
  - Adrenaline and decree-wide speed boosts never turn into damage.
- **Discord idea (not in the game):** let Hourglass turn speed into damage from 9 instead of 99.999. It would help early and mid game, but not once Hourglass hits already reach 1e9.
- **Low frame rate + 3× speed = fewer hits for fast attackers.** A unit can attack only once per frame, so extra attacks get bundled into one bigger hit, and that hit is still capped at 1e9.

## Stalemates and how battles end

- **Starts after** 180 s of game time in multiplayer (300 s in single player), so sooner in real time at 2× or 3×.
- **Every second, each troop loses 2% of its current HP**, capped at 1e9 like any hit.
  - Buildings are immune, and Steel Coat blocks ticks. The clock counts from the start of combat, not from the last hit.
  - In multiplayer, healing stops (except Warlord banners).
- **How long it takes.** A unit at or under the 1e9 cap, with no healing or coats, dies about 15 min after the stalemate starts (about 5 min at 3×). So a stuck fight between normal units ends within about 18 min of game time (about 6 min at 3×).
- **No timeout and no draw.**
  - A battle ends only when a base dies, or when you forfeit (counts as a loss) or quit (abandons the run).
  - It can only go on forever if one side has units the other can't remove: Reactor troops, Heartvine-healed units, or troops fed by a fast stream of Warlord banners.
  - Some troops never take stalemate damage at all: Ghost-class troops, Sporelings and invisible troops.
  - In single player, healing never stops during a stalemate, so strong healing can outlast it.
- **Lives:**
  - 5 in multiplayer.
  - Early on (about the first 3 years, longer with the Vigilant perk), a lost battle costs no life.
  - Losing the final Victory wave ends the run whatever lives you have left.

## Single-player battles that never end

*Traced in the game code (Android and the Steam Mac version), and the main part was confirmed in a live game with a logging mod. Details are in [§10.4 of the technical write-up](combat-caps-technical.md#104-single-player-battles-that-never-end).*

**The symptom.** You're using maxed Reactors. Enemies stop fighting and just stand there, or the enemy bar shows a few left that you can't see. Your troops stand around mid-field too, and the fight only ends with the stalemate, or when you switch away from the game and come back.

**What's probably happening:**
- **A Reactor Move Speed of 1E+300 is too big for the game's movement maths.** Reactor troops copy the Reactor's stats with no caps. At that speed the movement code overflows, and the troops glitch: they disappear, never attack and never die. They still count as part of your army.
- **Enemies can't target glitched troops.** Units go for the nearest target, and a glitched troop never counts as near. Once your only living troops are glitched Reactor troops, the enemies have nothing to attack and just stand there. A logged fight showed exactly this: 392 enemies standing idle next to 999 glitched Reactor troops, with no hits for nearly 3 minutes.
- **Enemies can catch the glitch too.** An enemy that picks a Reactor troop as its target in the first moments, before the troop glitches, keeps chasing it and glitches as well. A second logged fight ended with 140 enemy Ballistas all glitched like this. Thieves and Elves pick targets at random, so they may catch it even more easily. Glitched enemies still count on the enemy bar, but nothing can find or hit them, not even your castle.
- **Your army isn't broken.** In single player, troops with nothing to target just stand still. They've killed everything they can reach.
- **The enemy never attacks your castle either,** because enemies only march once all your counted troops are gone, and the glitched Reactor troops never go.
- **Only the stalemate ends it.** It starts at 5 minutes and kills the hidden enemies about 15 minutes after that (game time). The game keeps running when its window is in the background, which is why switching away often finds the battle over.

**What to do:**
- **Turn Auto Attack on.** Your castle's attack has unlimited range, so it keeps hitting enemies your troops won't. With Auto Attack off, the castle only fires while you hold the button. It only helps while the enemies you can see are still there; if the remaining enemies have glitched, only the stalemate ends the fight.
- **Keep your Reactor's Move Speed well below 1E+38.** Huge but normal-sized speeds work fine; only the overflow breaks things. Look for walk-speed boosts reaching your Reactor's plot.
- **Keep some plot troops alive at the start of each fight.** If no troops of yours are alive when the Reactor first fires, its troops spawn as decoration only: enemies ignore them and walk straight to your castle. A logged run lost two battles this way.
- **If a fight is already stuck,** hold the castle attack, or leave it at 3× (it can run in the background) or forfeit, which costs a life.
- **Leave "Slow down battle when out of troops" off.** It locks the game to 1× once any unit heads for a castle, which slows these fights down.

**Also worth knowing:**
- Reactor rays keep firing even when the 999-troop limit is full and nothing spawns. Glitched troops never leave, so after 999 spawns the rays are just decoration.
- Units only flash when a Steel Coat blocks a hit. Units that don't flash during a stalemate are still taking damage.
- Greed Rebellion is just a wave of your own king's units. It doesn't copy your army.
- A "+" on the enemy bar's total (for example "6 | +999") means the wave hit its 999-unit cap. The first number is how many enemies are still counted.

## What the numbers on screen mean

| On screen | What it really is |
|---|---|
| Popup Health / Damage | Your full stats, no cap (tops out around 1e300). Not what the fight uses. |
| Popup attack speed | "99.999 (MAX)" is display only, not the real rate |
| Floating damage numbers | The hit *before* the cap: a 1e12 hit shows 1e12 but removes 1e9. Red = damage to your units. |
| "Damage dealt" per plot | About the real HP removed. Can't count past about 2.15e9. |

## Mobile vs Steam

- **No phone-only combat rules.**
- **Your phone plays out the whole battle.** The ghost is a saved copy of the other player's board, rebuilt and played out on your phone with your phone's rules.
- **Android joins multiplayer as version 1.0.5** (iPhone assumed the same), the same version the Steam fan reference covers. So mobile and Steam probably share one player pool, but that's decided on the server and can't be checked.
- **One possible difference:** Smite fires up to 9 rays per frame on mobile, versus 5 in the Steam fan reference.

## Enchanting buildings: Magic Bricks

- **Magic Bricks** is a rare Rainbow decree: roughly 1% per decree offer.
- **What it does.** It gives 3 random enchantment cards and lets you enchant some buildings. Each enchantment has its own list: for example, Steel Coat and Carnage can then go on the Reactor, but no other building.
- **Without it:** Chaos Shields already works on Wallmaker, Amplifier, Cemetery and Demon Altar.

## The Discord claims, checked

All true:
- 1e9 per hit;
- Weakspot after the cap (1.5e9 with one stack);
- Carnage tops out at 10 stacks and Combustion at 5 (both with capped hits; stack limit 49);
- Steel Coat max 99;
- banners give 5e8 HP per troop.

Two footnotes:
- A 9-troop bundle gets up to 4.5e9 per banner.
- "100% of the Warlord's damage regardless of display" is half true: banners use the Warlord's *uncapped* attack. It makes no difference, because hits are capped anyway.
