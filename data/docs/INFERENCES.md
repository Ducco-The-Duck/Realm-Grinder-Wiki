# Inferences and open questions

Everything on the wiki pages that comes from the game's **code** (as opposed to its text) rests on
interpretations of obfuscated names. This file lists what was inferred, how, and how sure we are,
so it can be checked against the real game. Update it when something is confirmed or corrected.

Confidence: **high** = confirmed by the game's own UI text or consistent in several places;
**medium** = consistent but only one line of evidence; **low** = a guess worth checking in-game.

## Status

The open items and the resolved ones are in `data/docs/STATUS.md`.

## Corrected so far

| Was | Now | How it was caught |
|---|---|---|
| "Bloodline" for the prestige-faction field | "Prestige faction" / "No prestige faction" | User (plays the game) |
| Spell counter = "time active" | Number of **casts** | Game UI: "Cast This Era: %0, Total: %1" |
| `§#!!§.§!-§()` = "clicking reward" | **Number of assistants** (before multipliers) | User, from the 4.3.x patch notes; confirmed in code: Titan Sized Walls ("based on assistants owned") calls the wrapper `§&c§.§!-§()`, which calls it |
| "Neutral Order path" | "Order alignment" (a second alignment axis: Order/Chaos/Balance) | Contradiction with "Evil alignment" on the same artifact |
| "Make N excavations" | "N excavations" (the Excavation Reset wording was dropped) | Code: the counter `§1!5§` is zeroed by both kinds of Excavation Reset |

## Notation

- `Math.pow(Math.log(x), n)` is `(ln x)^n` (the log is taken once and the result raised to n), **not** an
  iterated log. Formulas are written `\left(\ln(...)\right)^{n}` and never `\ln^{n}`.
- Large round constants are written as powers of ten (10^6, 5 × 10^7, ...).
- Some formulas keep the game's literal factors (e.g. `66·T / 6.6×10^7`), even where they simplify.

## Stat arrays (`§8G§.§5!V§`, `§=y§`, `§@w§`)

| Item | Meaning | Confidence | Evidence |
|---|---|---|---|
| `§5!V§[i]` | stat `i` **this Era** | medium | Abdication code folds `5!V` into `=y` and zeroes it |
| `§=y§[i]` | stat `i` for earlier Eras of this Reincarnation | medium | same; "Max depth in this Reincarnation" uses `max(5!V, =y)` |
| `§@w§[i]` | stat `i` for previous Reincarnations (so 5!V + =y + @w = all-time, never reset, not even by Ascension) | **high** | code: only a full wipe zeroes it; user (patch notes and play): time-as-faction requirements span the whole playthrough |
| index 4 | Clicks | high | stats panel / trophy text |
| Green Fingers Discount value D = 30 P + r c a (1 + 0.01 t^0.8) (shown as D = P + A (1 + 0.01 t^0.8)) | P = the per-tick production of all buildings (`§#!!§.§[W§(-1)`, 30 ticks make a second), A = r c a = what the assistants earn by clicking: r = the assistants' click strength (`§#!!§.§]c§()`, 0.05 at first, raised by assistant upgrades), c = the click value (`§#!!§.§7D§(true)`), a = assistants (`§&c§.§!-§()`), t = stat 1 summed over the arrays (time in this Reincarnation, in seconds); the Discount gives a random 1 to 1500 times D (the game's own "Next Discount: D to 1500 D") | high for the structure, medium for the unit of A and for what P includes | confirmed by the user's test in game: the time term multiplies only the assistants' part (one assistant adds 0.05 x (1 + 0.01 t^0.8)); the buildings' part showed 2.72 for one farm shown as 2 coins/s, which is unexplained |
| index 1 | Playtime (seconds, this Era) | **confirmed by the user** (the t of the Mercenary Tribute's price, 2026-11-12) | `=y[29] = 5!V[1]` at Abdication, "Playtime: %0" |
| index 15 / 40 | Spells Cast / Spells Cast (Max) | high | stats panel |
| index 24 | Royal Exchanges made | high | stats panel |
| index 35 | Excavations made | high | stats panel |
| index 135 | Excavation Resets (Free) | high | stats panel |
| index 104 | Excavation Resets (regular) | medium | incremented in the excavation code; no panel label |
| index 98 | Excavation depth | medium | "Max Excavation Depth" trophy |
| `§<!'§` (static) | Rubies: the price of a regular Excavation Reset (1 + floor(depth / 3000)) is taken from it, and the reset event reports it as the hard currency spent | medium | `§#X§` in `§8G§`; the Excavation upgrade text promises free Rubies at certain depths |
| Free Excavation Reset needs the coins but does not spend them | the code tests `coins >= price` and never subtracts it; counted in stat 135 (this Era plus earlier Eras of the Reincarnation) | high | `§#X§` in `§8G§`, price in the Excavation Reset class |
| index 3 / 61 | Evil time spent / Mercenary time spent | medium | trophy text |
| index 96 | Assistants (Max) | high | stats panel |
| index 3 | Time spent with Evil alignment (s) | medium | trophy text; Arachnid Figurine ("Embrace Evil") |
| index 50 + faction | Time spent as that faction (s): 52 Angel, 54 Undead, 55 Demon, 61 Mercenary | medium | 61 from trophy text; artifact themes match the rest |
| index 49 | Times you affiliated with the Mercenaries | medium | "No Recruiting" trophy: "without ever affiliating with the Mercenaries" checks it is 0 |
| index 101 | Elven Luck streak (clicks in a row that triggered it); `=y[101]` = best this Reincarnation | medium | +1 in the Elven Luck click branch, zeroed on a click without it |
| `=y[39]` | Longest earlier Era in this Reincarnation (s) | medium | upgrades "based on your longest Era in this Reincarnation" use `max(playtime, =y[39])` |
| index 133 | Maximum Mana reached (max with `=y`) | medium | Encompass / Dimension Door texts |
| indices 90-95, 154 | Research points bought per branch (Spellcraft, Craftsmanship, Divine, Economics, Alchemy, Warfare; 154 Forbidden) | medium | the repeatable research-point upgrade adds 1 to `90 + branch`; branch names table |

## Game-state fields (`§8G§.…`)

| Field | Meaning | Confidence | Evidence |
|---|---|---|---|
| `§-!^§` | current faction (0 Fairy … 11 Mercenary, 12 Dragon, 13 Archon) | high | `XFaction` tags, unlock texts |
| `§#3§` | **prestige faction** (-1 = none; 9 Dwarf, 10 Drow, 12 Dragon) | medium | artifact themes and unlock texts agree, except the "Drow Union" upgrade checks `== 2` (unexplained) |
| `§,!Y§` | alignment: 1 Good, 2 Evil, 3 Neutral | high | alignment-name table |
| `§9!m§` | second axis: 4 Order, 5 Chaos, 6 Balance | high | alignment-name table `[Neutral, Good, Evil, Neutral, Order, Chaos, Balance]` |
| `§8!H§` | Reincarnation count | high | "Reincarnation %0" label |
| `§,P§` | Ascension count | medium | "Requires ascension %0 to increase further." |
| `§1!5§` | Excavations **since the last Excavation Reset** (compared with the artifact threshold) | high | zeroed by regular and free Excavation Resets; "Max Excavation Depth" trophy tracks it |
| `§8G§.§8t§` | Trophies unlocked (counts trophies, not feats; capped by `§4!Y§`) | medium | incremented where a trophy unlocks; the Hall of Legends production is multiplied by it |
| `§8t§` | Trophies unlocked (not feats, quests or artifacts) | high | +1 in the trophy-unlock code |
| `§"!0§` | Gems | high | "No Recruiting" trophy ("Reach 1 Novg Gems") compares it with 1e90 |
| `§["&§` | Consecutive days logged in (UTC server days) | high | +1 when today = last day + 1, else reset to 1; user: patch notes say "consecutive days logged in" |
| `§1!#§[f]` | Lineage level of faction `f` | medium | Genealogist / Chemistry "total amount of Lineage levels" sum it |
| spell `§?j§`/`§<q§`/`§<!G§` | Spell activity time (s): this Era / earlier Eras / previous Reincarnations | high | UI "Active Time This Era / This Reincarnation" |
| spell `§`r§` | Tier the spell is currently **active** at, stored from 0 (shown as +1); raised on cast, reset to 0 when it ends | medium | setter/mutators in the spell class. The highest tier you can reach is the number of owned tier upgrades for that spell (up to 4, so displayed tier 5) plus +1 from a few upgrades (e.g. Absolute Hierarchy for Dragon's Breath); the spell panel's "Highest Tier Unlocked: x/5" counts only the standard series. Dragon Soul needs stored 4 = the standard top tier |
| upgrade `§?!6§` | Upgrade obtained at some point (challenge rewards persist) | medium | Veteran Figurine checks it on "Dracomet Vault" (icon `DragonChallenge6`); user: challenges grant permanent bonuses and Dracomet Vault should be a challenge |
| trophy "Research Mercenary Trophy" | Hidden flag: Mercenary researches unlocked | medium | gates Mercenary researches (Chemistry, Flanking, ...) |
| `§7d§(id)` / `§<P§(id)` | upgrade/trophy `id` owned/purchased | medium | used as "has X" in conditions; difference between the two not established |

## Helpers used by artifact find-chance formulas

| Helper | Described as | Confidence | Check in-game? |
|---|---|---|---|
| `§&c§.§1",§()` | **Research points spent** (sum of purchased researches' cost) | **high** | User + patch notes; research Tinkering (C150) "based on Research points" calls it |
| `§#!!§.§,d§()` | Offline production bonus (multiplier or %?) | medium | units unclear |
| `§#!!§.§@!?§()` | **Royal Exchange bonus** (% per exchange) | **high** | User-confirmed; research Offering (E300) text "based on Royal Exchange Bonus" calls it |
| `§#!!§.§!-§()` | **Number of assistants** (counts purchased building production upgrades of tier ≤ 2; floor'd) | **high** | User + patch notes; Titan Sized Walls goes through its wrapper `§&c§.§!-§(multipliers, raw)` |
| `§#!!§.§57§()` | Mana regeneration **per tick**; the game always uses `§57§() * 30` for the per-second (m/s) value | **high** | Every call site multiplies by 30 (e.g. `* 30 >= 300`); user's patch notes give ln(1+x)^3/1e6 with x = mana regen, which equals First Iron Fragment's `ln(1 + §57§()*30)^3/1e6` |
| `§&c§.§0#§(-1,true)` | Total buildings owned | medium | text: "Total Buildings" |
| `§&c§.§@![§(true,false,true)` | Faction Coins found this Era | medium | text: "Faction Coins" |
| `§&c§.§]!s§(2,false,false,true)` | Total casts of Evil spells this Reincarnation, before bonus multipliers | medium | parameter meanings read from code, not UI |
| `spell.§2-§` | Casts of that spell this Era | **high** | UI "Cast This Era: %0" |
| `§&c§.§9!P§(spell, allTime, eraOnly, raw)` | Casts of a spell | high | same fields as the UI cast counter |
| `§&c§.§7i§(spell, allTime, eraOnly, raw)` | Activity time of a spell (s) | high | same fields as "Active Time" UI |
| `§&c§.§1!;§(spell)` | Spell duration (s), set at cast | medium | "based on its duration" upgrades |
| `§&c§.§?&§(true)` | Sum of the (displayed) tiers of active spells | medium | "Autoclick based on active spells" |
| `§&c§.§"" §(false,false,true)` | Activity time of your most used spell this Reincarnation (some spells excluded) | medium | Plagued Buildings / Mercenary Spirit texts |
| `§#!!§.§0F§()` | Faction Coin find chance (%) | high | "Current Chance to find Faction Coins: %0%." |
| `§#!!§.§2!&§()` | Maximum Mana | high | base 1000 plus upgrade bonuses |
| `§#!!§.§@"0§()` (`§&c§.§!-§(false,true)`) | Base Assistants | high | UI "Base Assistants: %0" |
| `§#!!§.§^!&§()` | Factions you bought an upgrade from as a Mercenary | high | Harlequin trophy text, same function |
| `§&c§.§&!<§(branch, true)` | Research points bought in a branch, all Reincarnations | medium | see stat indices 90-95 |
| `§&c§.§3"&§` | Mana produced (stat 16) | high | stats panel "Mana Produced" |
| `§&c§.§>!h§` | Clicks (stat 4) | high | stats panel |
| `§&c§.§`!=§()` | Total Lineage level | medium | Genealogist text |
| `§@W§.§'!b§()` | Combo Strike's current production bonus (%) | medium | Combo Strike tooltip "Current: %1%" |
| `Brainwave.§"!P§()` | Brainwave headstart (s): 600 per tier + bonuses | medium | tooltip "Increase headstart time based on spell tier", "Headstart: %0" |
| `§&c§.§"!B§(i, false, true)` | Stat `i` of this Era (with i = 1: time spent in this Era, seconds); the other parameters' meanings are guessed from the call sites | medium (stat 1 itself confirmed by the user) | Temporal Flux uses `§"!B§(1,false,true)` as "time spent in this Era" (text and the Era-time stat 1) |
| `§2<§` (class) | the Tax Collection spell (`ids = ["s:TaxCollection"]`) | **high** | id string; its upgrades (Share Benefits `§=!i§`, Reap Interests, Appraisal Vantage `§;!j§`, the game calls it "Secret Exchange" internally) are named by their texts |
| `§2<§.§,!G§(30)` | Tax Collection's seconds worth for a base of 30 seconds: the base plus every additive bonus, then the multipliers | medium | the Appraisal Vantage formula multiplies it with assistants and find chance; read from the function body, not the UI |
| `§;!j§.§,!G§()` | Appraisal Vantage: Faction Coins per cast = assistants (`§&c§.§!-§()`) × Tax Collection worth (`§2<§.§,!G§(30)`) × find chance^1.25 | medium | agrees with the 4.3.11 patch-notes line (x * y * z^1.25) |
| `§9!n§` (class) | the Temporal Flux spell | **high** | class sets its name to "Temporal Flux"; helpers: `§&s§()` = (time this Era)^0.825 (the production bonus before the penalty), `§"!&§()` Mana Regeneration bonus (%), `§?!<§()` Maximum Mana bonus (%), `§,!G§()` = 10 × tier (bonus to the mana produced count) |
| `§6!z§` (upgrade) | Archon Union: "Temporal Flux also increases Maximum Mana" (the Maximum Mana line of the tooltip is shown only with it) | **high** | its own description text and the condition in `§9!n§.§7#§()` |
| `§^"-§` (challenge reward) | An Untimely Death: Temporal Flux also increases Offline production and gains 1 tier | **high** | its own text; `§8!6§` adds `§^"-§.§,!G§()` to Temporal Flux's tiers |
| `§#!!§.§8!6§(spellId)` | Number of tiers a spell currently has available, including extra tiers from rewards | medium | used as the "unlocked tiers" input of the Ascension penalty function |
| `§#!!§.§!l§(mult, spellId, ...)` | The Ascension penalty applied to a spell effect multiplier: exponent 0.1/A with no tier, else (0.5/A)·0.5^(w·(A−T)); the fifth parameter is not used | medium | read from the function body; matches the patch-notes penalty formulas |
| `§8G§.§#N§(spellId)` | The spell object of that id (so `.§`r§` is its active tier) | medium | used wherever a spell's tier is read |
| `§8G§.§%Z§(building)` | Buildings of that type owned, counting bonuses that make them count as more (Dwarf Challenge 5, Underground Foundations, ...); with `true`, the raw owned count | **high** | user: such "counts as more" bonuses apply to count-based artifacts unless stated otherwise |

**Name collisions:** the obfuscator reuses member names in different classes, so `§#!!§.§!-§` and
`§&c§.§!-§` are different functions (the second wraps the first). Always key helpers by class + name.

## Mechanics

| Claim | Confidence | Evidence |
|---|---|---|
| On every excavation, each not-yet-found artifact whose requirements are met rolls its own chance; chance ≥ 100 means found on the next excavation | high | `§&b§()` loop in the excavation code; matches Flame of Bondelnar/Horn of the Kings at 0.5% (user-confirmed) |
| Chance values are percentages | high | compared with a 0–100 random roll |
| 903 trophies = registry entries with none of the four special flags | high | matches the in-game count |
| Trophy categories 0–4 = Allegiances, Misc, Magic, Buildings, Secret | high | counts match user's numbers exactly (45/170/62/566/60) |
| Quest vs Lore artifact = lore flag false/true | high | counts 25/81 match |

## Code vs. patch-notes doc (4.3.11) constant factors (background for the artifact checks)

The game's own artifact tooltip prints "Chance: X%" using exactly the same getter the wiki transcribes
(`§5",§`, shown as a percent), and the in-game changelog lists no change to these artifacts in
4.3.12-4.3.14. So the code is what the game applies, but the user's patch-notes doc differs:

| Artifact | Code (4.3.14) | Doc (user) | Ratio |
|---|---|---|---|
| Second Crystal Fragment | 4 · (ln(1+F))³ / 5×10⁷ | (ln(1+x))³ / 5×10⁷, x = Faction Coins found this Era | 4× |
| Third Crystal Fragment | 66 · T / 66×10⁶ (= T / 10⁶) | x / 66×10⁶, x = Evil spells cast this Reincarnation | 66× |
| Second Stone Fragment | 2 · B / 10⁷ | x / 10⁷, x = buildings built | 2× |

The wiki shows the code's version. These artifacts need Ascension 2 and Reincarnation 125+, so the user
cannot check the in-game "Chance:" readout yet. The in-game changelog (4.3.14 back to 3.0.0) never mentions
these fragments (only Wall Fragment), so it does not explain the difference. If someone can, compare the tooltip percent to both.
First Iron Fragment agrees exactly with the doc.

**Logs changed in 4.3.1.** The in-game changelog for 4.3.1 says "Fixed logs in ... spark of life, primal leaf,
dwarven anvil, eye of the dragon, excavated mirage, factory, battlefield and mana loom artifacts". A 4.3.0 doc
gives Spark of Life as (log10(1+x))^2 / 60,000; the current code is 2*(0.5*ln(1+F))^2 / 120,000 = (ln(1+F))^2 / 240,000
(about 1.33x the old value). Docs older than 4.3.1 will disagree with the code for these eight artifacts; the code is current.

## Researches (page: research.html)

Source of truth is the game's own text where possible: the requirement text is the research's requirement
method evaluated with the research marked as owned (so it prints the target instead of "Progress: x/y");
descriptions are the game's description text with the "(+x%)" current-value readouts removed.

| Claim | Confidence | Evidence |
|---|---|---|
| Research number (`§%w§`) = research points of that branch you must have bought; branch icon + `Research<number>` sprite is how the game draws the cell | high | `§ !3§` compares the branch's research points with `%w`; the research grid sets its texture to "Research" + `%w` |
| Grid order = ascending research number (ties by the game's index `§"!U§`) | user-stated | the user's description of the in-game grid |
| `§^!C§` = faction the research needs (current faction or prestige faction) | high | `§ !3§` |
| Researches with number >= 5000 need Reincarnation 180 and the "Forgotten Relic" artifact | high | `§+!a§`; 3.7.0 changelog ("Forgotten Relic ... unlocks the 5000 research points cap") |
| "Cannot be bought in Ascension 3 / 4 or higher" for numbers below 405 / 5000 | medium | `§9!%§` returns false for those; Mercenary-only exceptions in some overrides are not shown |
| Stat 2 = Good time, 36 = Chaos time, 48 = Order time, 14 = Balance time, 45 = offline time, 97 = time with at least one spell active, 155 = Combo Strike counter max, 156 = Grand Balance targets max | medium | alignment-time helper maps alignment to these indices; research texts name the quantities |
| `§&c§.§&!y§(least, ...)` etc. | medium | description text of Mercy / Compassion |
| Research code = branch letter + research number (S, C, D, E, A, W; F for Forbidden is an assumption) | high / low for F | user's examples A200, C150, E300, S1 |
| Displayed percentages are reduced by Ascension: shown = ((1 + v/100)^(0.1^(A - a + 1)) - 1) * 100 from Ascension a on (a = 1 unless the text says otherwise; some use 2, 4 or 5) | **high** | `§&c§.§6!T§` calls `§#!!§.§#%§`; matches the user's S1 reading (29% at Ascension 1 with 5757 mana: v = 1.2*5757^0.8 = 1223%, 13.2^0.1 = 1.295) |
| Highest Ascension is 4 (the Ascend rule has one Reincarnation threshold for each of Ascension 0-3); the research page reads it from the code | high | `§8G§` Ascend function; user's guess agrees |
| A research is unavailable from Ascension 3 (number < 405) / 4 (number < 5000) on | medium | `§9!%§` of the research base class; user could not confirm yet |
| Description and requirement text change with the Ascension for 18 researches (e.g. Channeling S10: "by 160% per Heaven's Gate" at Ascension 0, "based on Heaven's Gates owned" from 1); the page evaluates the game's text at every Ascension | high | engine evaluation with the Ascension field set |
| Research page shows the base formula plus an "A" mark per power of the Ascension penalty (k = Ascension - start + 1); descriptions use the Ascension-0 wording because the "by 160% per Gate" -> "based on Gates" rewordings are the penalty showing through; Estates (E3300) is the only research whose meaning changes (Ascension 3: all Unique Buildings that match your alignments) | high | engine evaluation of the description at every Ascension |
| Only Dwarf (9), Drow (10) and Dragon (12) are prestige factions among those researches use (Archon 13 appears once in the code as a prestige value but no research needs it); every other faction research needs you to play as that faction. Condition: `faction == X or prestige faction == X`; the third affiliation does not count | high | code; user |
| Research cell colour = fill of the game's `<Faction>Trim` texture (Fairy pink, Angel light blue, ...) | high | `§99§.§5t§` per-faction textures, used by the research cell class |
| A research has two faction fields: the **home faction** (`§-!^§` of the research: the faction you must be playing to buy it; also the cell colour) and the **unlock faction** (`§^!C§`: the faction you must be playing/have as prestige to unlock it). They differ for 22 researches, e.g. Chain Lightning S300: unlock as Faceless (cast Brainwave 8 times), buy as Titan | **high** | user (S300), engine test, cell class uses `-!^` for the texture |
| Unlocking is checked live (`§-6§` = ` !3` of the research); the first moment it is true the game sets the persistent unlocked flag `§?!6§` (saved as `§3!c§`, cleared only by a full wipe), after which the unlock faction no longer matters. The unlock check has no Mercenary clause, so a Mercenary cannot unlock a research whose unlock faction is another faction | high from the code, not tested in game | `§4!S§` unlock loop in `§8G§`; `§&!_§` unlocked getter |
| Mercenaries are not subject to the home-faction lock; about 47 researches add their own condition (the faction's unique-building upgrade or spell); Bloodspring (A400) is blocked for them | high for the buy side | `§9!%§` overrides evaluated in the engine; the unlock side for Mercenaries is not decoded |
| Mercenary override of availability (`§9!%§` in about 75 researches) lets a Mercenary buy a faction-specific research when a related spell/upgrade is available, without the Ascension cut-off | medium | code only; not shown beyond "Mercenaries may be an exception" |
| Fusion (A105) = 0.7 * (ln(1 + F))^3, F = Faction Coins found this Era; Gargantuaness (C1500) = 0.75 * t^0.75, t = Neutral time this Reincarnation; Toxicity (A10875) = 1.3 * t^0.7, t = time as the faction opposite to your current one this Reincarnation; Backfire (W13500) = 0.75 * x^0.75 for six x values | **high** | code getters; user's old wiki / patch-notes formulas agree (A105 gave 41.9% at 1.66e7 coins at Ascension 1, user reads 41%) |
| `§#!!§.§2!P§ / 2` and `§#!!§. !O§ / 2` in those formulas are non-zero only while the game simulates offline progress (set and cleared in the offline-time function); omitted | medium | code |
| Manipulation (S3200) has no formula: "multiplicatively increase mana regen by 12% per active spell" | high | description text, user |
| `§;=§` (class, made 16 times) | Mercenary Upgrade k (name "Mercenary Upgrade %0", its tier is floor((k + 3) / 4)); k 13 to 16 need the Mercenary Duel; k 13 before the Duel is the Mercenary Alignment Upgrade (Good with the Round Table, Evil with the Dark Covenant) | high | names, getters |
| `§;=§.§6e§(target, coin)` and the contract classes' `§6e§` | the Faction Coins of one coin type that a bought upgrade costs through a Mercenary Upgrade or a contract (`§+!Q§` = the slot k, `§["-§` = the target's place in its faction); the same amount of each coin the faction uses | medium | read from the function, run in the engine; matches the user's Ascension 1 test (only slots 4, 8, 12 buy Dragon upgrades; from Ascension 2 any slot does) |
| `§8G§.§<P§(id)` | the item with that id is owned or found: the Dragon Tamer trophy (`§[r§`), the Obsidian Crown artifact | medium | its uses |
| `§&c§.§0!C§(faction, true)` | the number of bought upgrades of that faction | medium | the Mercenary Union Contract's Research budget is 400 times it |
| Research budget lines of the Mercenary contracts (from Ascension 3) | First Contract +500 and Fourth Contract +1000 in each branch; Magic and Sorcery Contracts min(5000, 1000 + 5 T^0.5) with T the activity time of the selected spell (`§&c§.§7i§`); Union Contract 400 x the upgrades bought from the picked faction | medium | read from the classes; the meaning of T is inferred; not checked in game |
| Round Table `§8"5§` | the tier cap of Share Benefits minus 1: 35 before Ascension 3, 98 from it (the text adds 1: 36 and 99) | high | the text's own computation |

## Not decoded yet

Nothing blocking. Ten research formulas were once undecoded and are now all done except Manipulation, which has none by design.
