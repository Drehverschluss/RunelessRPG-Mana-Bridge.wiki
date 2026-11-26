# Ars Nouveau

What the bridge changes for each part of Ars Nouveau (tested with `5.13.5`). "Follows" means RunelessRPG or Iron's leads the pool, "leads" means `manaSystem = "ars_nouveau"` (see [[Modes]]). Only real players are affected; turrets, runes, familiars as casters and fake players keep their own mana in every mode.

![Ars leads: Ars' bar with an Ars spell book in the hand](https://raw.githubusercontent.com/Drehverschluss/RunelessRPG-Mana-Bridge/main/docs/images/0.1.0/08-ars-leads.png)

## Every part at a glance

| Part | Ars follows (default) | Ars leads |
|---|---|---|
| **Mana pool** | Ars reads and writes the shared pool in Ars units (RunelessRPG mana ÷ 0.2; while Iron's leads, 1 Ars mana = 1 Iron's mana) | Ars' own mana is the pool |
| **Spell costs** | Ars' cost after its own discounts and cost events, × Mana Cost × factor, paid from the shared pool (projectile + Harm: 25 Ars mana → 5 RunelessRPG mana) | Ars' cost after its own discounts and cost events, × Mana Cost, paid from Ars' mana (25) |
| **Mana Cost** | `runelessrpg:mana_cost` with its lower limit and Spell Infinity applies (`applyManaCost`): 0.8 → 20 Ars mana, 0.3 → the lower limit 0.5 → 12.5 | Same |
| **Overcharge** (since 0.2.0) | `runelessrpg:overcharge` raises the cost after the lower limit and the damage and healing of Ars spells (`applyOvercharge`): projectile + Harm 25 → 30 Ars mana and × 1.1 damage at overcharge 0.2, see [[Overcharge]] | Same |
| **Discounts** | Rings of Discount, the Caster Tome's half cost, the Enchanter's Mirror and Gauntlet and familiars that lower costs still count; they come first | Same |
| **Not enough mana** | The spell is not cast, Ars' message "Not enough Mana.", RunelessRPG's bar flashes and Ars' bar flashes red | Same |
| **Debt** | Ars spells follow the debt rules of Spell Engine spells (`foreignSpellsUseDebt`): with `FULL_COST` and without Borrowed Power they need the full cost, with `DEBT`, `DEBT_LIMIT` or Borrowed Power they may go below 0 | Same, through RunelessRPG's debt account; Ars' mana stays at 0 until the debt is paid, and Ars' own regeneration pays it back |
| **Creative mode** | RunelessRPG decides: free with `creativeFreeCasting = true` (default) | Same |
| **Caster Tome** | Ars' own rule "a tome may cast from a full pool" checks the shared pool (without Mana Cost or debt); the payment goes through the bridge with Mana Cost and is limited to the max | Same |
| **Bows and crossbows** | Spell bows and crossbows check and pay through the same place as spell books | Same |
| **Ring of Jumping, Repairing perk, Void Jar** | Take 30 Ars mana per jump and 20 per repair, give 5 per destroyed item, from and to the shared pool | Ars' own |
| **Mana Regeneration potion** | +10 Ars mana per second per level counts as a regeneration bonus (+2 RunelessRPG mana per second) | Ars' own |
| **Regeneration** | Ars' own is off (`disableOwnRegen`); the leading pool regenerates | Ars' own: 5 per second plus glyphs, spell book tier and gear |
| **Progress** (learned glyphs, spell book tier) | Counts for the leading pool (`bridgeProgression`, see below) | Ars' own |
| **Familiars** | Their reserve is taken from the shared max mana (`applyFamiliarReserve`, see below) | Ars' own |
| **Death, respawn, login, dimension change** | Ars writes no mana there; the leading pool decides | Ars' own rules (see below) |
| **Turrets and runes** | Unchanged: turrets pay with source, runes cast on their own | Unchanged |
| **Spell Mana Leech** | Direct hits of Ars spells give mana (see [Spell Mana Leech](Spell-Mana-Leech)) | Same |
| **Displays** | Max mana and regeneration on gear, Rings of Discount and the cost bar of the spell book in the display unit (see [[Display]]) | Same |

## Gear and progress: the bridge

While Ars follows, the bridge reads Ars' two attributes (`ars_nouveau:ars_nouveau.perk.max_mana` and `ars_nouveau:ars_nouveau.perk.mana_regen`) every server tick and gives every bonus above Ars' base to the leading pool, converted with the factor. Ars' own base value (100 max mana, 5 per second) does not count; the leading mod brings its own.

- **Gear**: Mana Boost (+25 per level) and Mana Regen enchantments, armor tiers, perks, curios and effects (the Mana Regeneration potion, Hex), switches `bridgeMaxMana`, `bridgeManaRegen` and `bridgePercentBonuses`. Flat values are converted, percent values stay percent.
- **Changes of Ars addons** to Ars' max mana or regeneration (in Ars' `MaxManaCalcEvent` and `ManaRegenCalcEvent`) count as flat bonuses.
- **Progress**: learned glyphs × `glyphmax` (15) + spell book tier × `tierMax` (50) for max mana, glyphs × `glyphRegen` (0.33) + tier × `tierRegen` (1) for regeneration, read from Ars' own server config. Switch `bridgeProgression`; it is independent of the three gear switches.

Measured in my tests (RunelessRPG's own regeneration set to 0, so the regeneration column shows only the bonus):

| Ars has | RunelessRPG leads: max mana / regeneration | Iron's leads: Iron's max mana / bonus per second |
|---|---|---|
| nothing | 20 / 0 | 100 / 0 |
| Mana Boost III (+75 Ars max mana) | 35 / 0 | 175 / 0 |
| + Mana Regen II (+4 Ars mana per second) | 35 / 0.8 | 175 / 4 |
| + Mana Regeneration potion (+10 per second) | 35 / 2.8 | 175 / 14 |
| + 50 glyphs and spell book tier 3 | 215 / 6.7 | 1075 / 33.5 |
| + 10 % of Ars' total, then + 10 % of Ars' base | 236.5, then 260.15 | 1182.5, then 1300.75 |
| + a familiar (reserve 15 %) | 221.13 (= 260.15 × 0.85) | 1105.64 |

### Why the progress counts

An Ars player with 50 glyphs and spell book tier 3 has about 1000 Ars mana and 24.5 Ars mana per second in Ars' own game. Without the progress, the shared pool would be 20 RunelessRPG mana (= 100 Ars mana) and 0.5 per second, a tenth. With it, the pool is 200 RunelessRPG mana (= 1000 Ars mana) and 4.4 per second (= 22 Ars mana per second), close to Ars' own numbers. The price: whoever learns Ars glyphs also has more mana for Spell Engine and Iron's spells. Packs that do not want that set `bridgeProgression = false`; then the progress has no effect while Ars follows.

## Familiars

An Ars familiar reserves a share of the max mana (15 % for every familiar of Ars itself; with several familiars only the first one counts).

- **Ars follows**: the bridge takes the same share off the whole shared max as its own modifier (`runelessrpg_bridge:bridge_max_reserve`, × 0.85). You see it on the leading mod's bar (RunelessRPG 20 → 17), and Ars' bar draws its dark reserve part as usual. Switch `applyFamiliarReserve`.
- **Ars leads**: Ars takes the reserve off its own max and rounds down to a whole number: 100 × 0.85 = 84 Ars mana, so the familiar takes 16 instead of 15 mana at a max of 100.
- In a chain with Ars 'n Spells on `iss_primary` the reserve does not count (Ars 'n Spells does not pass it on), see [Other mana bridges](Other-Mana-Bridges).

![An Ars familiar reserves part of the pool](https://raw.githubusercontent.com/Drehverschluss/RunelessRPG-Mana-Bridge/main/docs/images/0.1.0/13-familiar-reserve.png)

## While Ars leads

`manaSystem = "ars_nouveau"`: Ars' own mana is the pool, and Ars works as without the bridge: its regeneration (5 per second, glyphs, spell book tier, gear), its progress, its gear and its familiars. The other mods follow:

- **Spell Engine spells** cost five times their RunelessRPG cost in Ars mana: RPG Series Fireball 20, Fire Meteor 50, Frost Blizzard 140.
- **Iron's spells** pay 1 : 1 (Iron's Fireball 60 Ars mana).
- **Gear of the other mods** becomes modifiers of the same operation on Ars' attributes:

| Bonus | Ars gets (measured) |
|---|---|
| RunelessRPG +25 max mana | +125 max mana (100 → 225) |
| RunelessRPG +0.25 mana per second | +1.25 Ars mana per second, through Ars' own regeneration |
| +10 % max mana of the base / of the total | 100 → 110 / 100 → 110; with the +25 above: (100 + 125) × 1.1 = 247.5 → 247 |
| +20 % regeneration | 5 → 6 per second |
| Iron's chestplate +50 max mana, + Mana Ring +100, + Iron's +10 % of the base | 150, 250, 275 |
| Iron's `mana_regen` +15 % | 5 → 5.75 per second |

The flat regeneration goes onto Ars' regeneration attribute too, so Ars' regeneration pays it, and while you are in debt it pays the debt back as well. RunelessRPG's `baseMaxMana` and `baseManaRegen` have no effect on the pool while Ars leads (`baseMaxMana` still sets the automatic factor).

### Ars' rules for death, respawn and relog

While Ars leads, Ars' own rules apply, as they do without this bridge:

- **Death**: Ars keeps the mana a player had at the moment of death. RunelessRPG clears the debt account on death, so whoever dies in debt starts at 0.
- **Relog and respawn**: Ars computes the max before your gear counts again. If Ars' first regeneration step comes before that, it cuts the mana down to that max, and mana above the max without gear is lost. Whether that happens depends on the tick in which you log in or respawn: in my repeated tests a full pool of 175 with Mana Boost III was sometimes 100 after a relog and sometimes stayed. I checked that Ars does the same without the bridge.
- **Dimension change**: nothing changes.

While RunelessRPG or Iron's leads, these rules do not apply to the shared pool.

## Overcharge

**(since 0.2.0)** `runelessrpg:overcharge` works on Ars spells with the same rules as on Spell Engine spells: the cost goes up after the lower limit of Mana Cost (projectile + Harm 25 → 30 Ars mana at overcharge 0.2), and the damage and healing go up by overcharge × RunelessRPG's `overchargeDamageFactor` (× 1.1 with the default 0.5). The bridge marks the paid spell itself, so projectiles, Burst and Delay use the value at the hit; Linger, Wall, Orbit, runes laid with a paid spell and summons keep the value they were made with. Turrets, runes from Runic Chalk, familiars and spells that Ars 'n Spells pays get neither the surcharge nor the bonus. Every Ars casting item shows "Overcharge: +10% damage" for its selected spell. Switch: `ars_nouveau.applyOvercharge`. Details and the table for every form: [[Overcharge]].

## Addons of Ars

Addons are not tested one by one; Ars Elemental 0.7.6.6 was checked for start, spells, max mana and regeneration in both directions.

| What an addon does | Ars follows | Ars leads |
|---|---|---|
| Its spells and glyphs run through Ars' spell resolver | They pay from the shared pool with Mana Cost and the debt rules | Same |
| It reads or changes mana through Ars' mana capability (`getCurrentMana`, `addMana`, `removeMana`, `setMana`) | Goes through the switch: it sees and changes the shared pool in Ars units | Ars' mana is the pool itself |
| It changes Ars' max mana or regeneration in `MaxManaCalcEvent` or `ManaRegenCalcEvent` | Counts as a flat bonus for the leading pool | Ars' own |
| It reads Ars' max mana attribute | Ars' own attribute value without the gear of the other mods | The real max of the pool, with the bonuses of the other mods |

So with many Ars addons, or if Ars is the main magic of your pack, let Ars lead. If something does not work with an addon, please report it with the output of `/runelessrpg_bridge status`.

## Other bridges and updates of Ars

If another bridge connects Ars' mana itself (Ars Mana Bridge, Mana Unifier, Unified Mana with its Ars integration on, Ars 'n Spells with its mana unification on), the Ars adapter turns off and Ars keeps its own mana, except in the chain with Ars 'n Spells on `ars_primary` and on `separate`. Note that Ars 'n Spells pays Ars spells itself in every mode of its mana unification, also on `separate`: then Ars spells skip Mana Cost, the debt rules and overcharge of the bridge. For all functions set `enable_mana_unification = false` in `ars_n_spells-server.toml`. See [Other mana bridges](Other-Mana-Bridges).

At every start a self test checks that every hook found its place in Ars (6 mixins on the server, 10 on the client). If an update of Ars changes these places, only the Ars adapter turns off, with one warning in the log, and Ars works as without the bridge. `/runelessrpg_bridge status` then shows "off (self test failed: …)".
