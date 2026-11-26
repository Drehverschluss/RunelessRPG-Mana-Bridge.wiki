# Iron's Spells 'n Spellbooks

What the bridge changes for each part of Iron's Spells 'n Spellbooks (tested with `1.21.1-3.16.4`). "Follows" means RunelessRPG or Ars leads the pool, "leads" means `manaSystem = "irons_spellbooks"` (see [[Modes]]). Only real players are affected; Iron's mobs and bosses keep their own mana in every mode.

| Part | Iron's follows (default) | Iron's leads |
|---|---|---|
| **Mana pool** | Iron's reads and writes the shared pool in Iron's units (RunelessRPG mana ÷ 0.2; while Ars leads, 1 Iron's mana = 1 Ars mana) | Iron's own mana is the pool |
| **Spell costs** | Iron's cost × Mana Cost × factor, paid from the shared pool (Fireball 60 → 12 RunelessRPG mana, or 60 Ars mana while Ars leads) | Iron's cost × Mana Cost, paid from Iron's mana (Fireball 60) |
| **Mana Cost** | `runelessrpg:mana_cost` with its lower limit and Spell Infinity applies (`applyManaCost`) | Same |
| **Overcharge** (since 0.2.0) | `runelessrpg:overcharge` raises the cost after the lower limit and the damage and healing of Iron's spells (`applyOvercharge`): Fireball 60 → 72 Iron's mana and × 1.1 damage at overcharge 0.2, see [[Overcharge]] | Same |
| **Not enough mana** | The spell is not cast, Iron's message in the action bar, RunelessRPG's bar flashes red, and Ars' bar too if Ars is connected (`forwardInsufficientFlash`) | Same |
| **Debt** | Iron's spells follow the debt rules of Spell Engine spells (`foreignSpellsUseDebt`): with `FULL_COST` and without Borrowed Power they need the full cost, with `DEBT`, `DEBT_LIMIT` or Borrowed Power they may go below 0 | Same, through RunelessRPG's debt account |
| **Channeled spells** (Electrocute, Ray of Frost …) | Pay the full cost every half second, as in Iron's. The channel goes on while the pool could pay two more ticks (Iron's own look-ahead) and ends otherwise | Same |
| **Mana potion** (`irons_spellbooks:instant_mana`) | Adds 25 × level + 5 % × level of the shared max (in Iron's units) to the pool | Iron's own |
| **Gluttony** | Food adds to the shared pool | Iron's own |
| **`/mana` command** | `get`, `set` and `add` show and change the shared pool in Iron's units | Iron's own |
| **Regeneration** | Iron's own is off (`disableOwnRegen`); the leading pool regenerates | Iron's own: 2 % of the max mana per second |
| **Respawn** | Iron's rule (`manaSpawnPercent`) is skipped (`ignoreOwnRespawnRule`); the leading mod decides (RunelessRPG fills the pool, Ars keeps the mana of the moment of death) | Iron's `manaSpawnPercent` (default 0 = empty) |
| **Login, dimension change** | Nothing changes, the pool belongs to the leading mod | Iron's own |
| **Gear** | Every bonus on `irons_spellbooks:max_mana` and `irons_spellbooks:mana_regen` counts for the pool (see below) | Iron's own; the gear of RunelessRPG and Ars and Ars' progress count on top |
| **Scrolls** | Free, as in Iron's (scrolls never cost mana), and without the overcharge bonus | Same |
| **Spell weapons** (Iron's swords) | Cost mana only if Iron's `swordsConsumeMana` is on, as in Iron's | Same |
| **Creative mode** | RunelessRPG decides: free with `creativeFreeCasting = true` (default) | Same |
| **Recasts** (spells with several casts) | Only the first cast costs mana, as in Iron's | Same |
| **Spell Mana Leech** | Direct hits of Iron's spells give mana (see [Spell Mana Leech](Spell-Mana-Leech)) | Same |
| **Displays** | Costs and max mana in the display unit (see [[Display]]) | Same |
| **Iron's mobs** | Unchanged | Unchanged |

## Which gear counts

While Iron's follows, every modifier on Iron's two mana attributes counts, wherever it comes from:

| Source | Attribute and value in Iron's 3.16.4 | Counts for the pool as (factor 0.2) |
|---|---|---|
| School robes (Pyromancer, Cryomancer …), Netherite Battlemage | `max_mana` +125 per piece | +25 max mana |
| Wandering Magician armor / Pumpkin armor | `max_mana` +25 / +75 per piece | +5 / +15 |
| Tarnished Crown, Paladin and Infernal Sorcerer armor, Boots of Speed | `max_mana` +150 | +30 |
| Mana Ring / Silver Ring (Curios) | `max_mana` +100 / +25 | +20 / +5 |
| Spell books in the Curios spellbook slot | `max_mana` +50 (Gold) up to +200 | +10 up to +40 |
| Mana upgrade orb | `max_mana` +50 per orb | +10 |
| Staves | `mana_regen` +25 % | regeneration × 1.25 |
| Amethyst Resonance Charm (Curios) | `mana_regen` +15 % | regeneration × 1.15 |
| Effects, `/attribute … modifier add` | any | converted the same way |

Flat values are converted with the factor, percent values stay percent. Taking a piece off lowers the max at once; RunelessRPG then limits the mana to the new max, as with any other gear.

While Ars leads, the same values go onto Ars' attributes 1 : 1 (+50 Iron's max mana → +50 Ars max mana, +15 % `mana_regen` → Ars' regeneration × 1.15). While Iron's leads, the same gear works directly on Iron's mana, and the gear of RunelessRPG and Ars counts on top (+25 RunelessRPG max mana → +125 Iron's max mana, Mana Boost III → +75).

## Mana potion example

Iron's Mana potion level I adds 25 + 5 % of the max mana, in Iron's mana. With RunelessRPG leading and a shared max of 20 RunelessRPG mana (= 100 Iron's mana), a player at 5 RunelessRPG mana gets 25 + 5 = 30 Iron's mana = 6 RunelessRPG mana and ends at 11. If the player is in debt, the potion pays the debt first.

## Overcharge

**(since 0.2.0)** `runelessrpg:overcharge` works on Iron's spells with the same rules as on Spell Engine spells: the cost goes up after the lower limit of Mana Cost (Fireball 60 → 72 Iron's mana = 14.4 RunelessRPG mana at overcharge 0.2), and the damage and healing go up by overcharge × RunelessRPG's `overchargeDamageFactor` (× 1.1 with the default 0.5), after Iron's own spell power and before school resistance. Projectiles and cones keep the value of the moment they were fired, zones and summons the value they were made with; scrolls get neither the surcharge nor the bonus. The tooltip of the active spell shows "Overcharge: +10% damage" below the cost. Switch: `irons_spellbooks.applyOvercharge`. Details and the table for every form: [[Overcharge]].

## Other bridges and updates of Iron's

If another bridge connects Iron's mana itself (Ars Mana Bridge, Mana Transform, Mana Unifier, Unified Mana with its Iron's integration on, Ars 'n Spells with its mana unification on), the Iron's adapter turns off and Iron's keeps its own mana. The exceptions are Ars 'n Spells on `iss_primary` (a chain: the Iron's adapter stays on and Ars 'n Spells keeps Ars ↔ Iron's) and on `separate` (both adapters stay on). On `ars_primary` the Iron's adapter is off, and since 0.2.0 Iron's own regeneration is still turned off there (`disableOwnRegen`), so it does not flow into the pool through Ars 'n Spells. See [Other mana bridges](Other-Mana-Bridges).

At every start a self test checks that every hook found its place in Iron's. If an update of Iron's changes these places, only the Iron's adapter turns off, with one warning in the log, and Iron's works as without the bridge. `/runelessrpg_bridge status` then shows "off (self test failed: …)".
