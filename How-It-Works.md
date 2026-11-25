# How it works

## The leading pool

Every player has exactly **one** mana pool. One mod holds the number, the **leading** mod; it is chosen with `manaSystem` in the server config (see [[Modes]]):

- `"runelessrpg"` (default): RunelessRPG's own mana is the pool.
- `"irons_spellbooks"`: Iron's own mana (`MagicData`) is the pool. RunelessRPG reads and writes it through its API for other mana systems.

The leading mod keeps everything of its own: base max mana, regeneration, the rule for the mana after a respawn and its own gear. If the chosen mod cannot lead (not installed, its adapter is off, another bridge is active), RunelessRPG leads and the log says why.

## The switch

The other mod **follows**. A small set of mixins redirects its mana:

- Reading its mana gives the shared pool in its own units, writing sends the difference to the pool (Iron's `ChangeManaEvent` still fires, so Iron's addons that listen to it keep working).
- Its own regeneration and its respawn rule are off for players (switchable, see [[Configuration]]).
- Its max mana, where it limits or scales the mana (bar, Mana potion, regeneration), is the shared max in its units.
- Its spells pay through RunelessRPG, with RunelessRPG's Mana Cost and debt rules. This also applies while Iron's leads.

Only real players are affected. Iron's mobs and bosses, fake players and other entities keep their own mana.

## The factor

Inside, everything is counted in **RunelessRPG mana**. Every other mod has a factor: **1 mana of that mod = factor RunelessRPG mana**.

The factor is set automatically from the base values of both mods: RunelessRPG's base max mana divided by the other mod's base max mana. With the defaults that is 20 ÷ 100 = **0.2**. If a pack changes a base value, the factor follows, so both base pools stay the same size (RunelessRPG's `baseMaxMana = 10` gives a factor of 0.1). A fixed factor can be set with `irons_spellbooks.manaFactor`.

| Amount | Iron's mana | RunelessRPG mana (factor 0.2) |
|---|---|---|
| Base pool | 100 | 20 |
| Iron's Firebolt | 10 | 2 |
| Iron's Fireball | 60 | 12 |
| Iron's Electrocute (channeled) | 6 per second | 1.2 per second |
| RPG Series Fireball | 20 | 4 |
| RPG Series Fire Meteor | 50 | 10 |
| RPG Series Frost Blizzard | 140 | 28 |

## A mode change only changes the regeneration

Every attribute counts in the units of **its own mod**: RunelessRPG's attributes in RunelessRPG mana, Iron's attributes in Iron's mana. Gear and costs are converted into the leading pool with the same factor. So the same gear and the same spells give the same share of the pool in both modes; only the number on the bar is five times larger while Iron's leads.

Example with gear from both mods: a piece of gear with +50 Iron's max mana, RunelessRPG's Manafused V (+15), +10 % Iron's max mana of the base value and +10 % RunelessRPG max mana of the total (measured in my tests):

| | RunelessRPG leads | Iron's leads | Iron's leads, in RunelessRPG mana |
|---|---|---|---|
| Max mana without gear | 20 | 100 | 20 |
| Max mana with the gear | (20 + 10 + 15) × 1.1 × 1.1 = **54.45** | (100 + 50 + 75) × 1.1 × 1.1 = **272.25** | **54.45** |
| RPG Series Fireball | 4 | 20 | 4 |
| Fire Meteor / Frost Blizzard | 10 / 28 | 50 / 140 | 10 / 28 |
| Iron's Fireball | 12 | 60 | 12 |
| Left after one Fireball cast from 20 RunelessRPG mana = 100 Iron's mana (RPG Series / Iron's) | 16 / 8 | 80 / 40 | 16 / 8 |

What is different on purpose is the **regeneration**: each mod brings its own rule (RunelessRPG 0.5 per second, Iron's 2 % of the max mana per second). That is the reason to let one mod or the other lead. See [[Modes]].

## The bridge for gear

Bonuses on max mana and regeneration of the following mod count for the leading pool. The bridge reads them every server tick for every player (all sources end as modifiers on the attribute, so armor, Curios slots, spell books, upgrade orbs, effects and `/attribute` all count) and gives them to the leading mod as modifiers of the same operation (ids `runelessrpg_bridge:bridge_*`, not saved). Modifiers of the bridge itself are left out when reading, so nothing counts twice.

- **Flat values are converted** with the factors: +125 Iron's max mana → +25 RunelessRPG max mana; +25 RunelessRPG max mana → +125 Iron's max mana.
- **Percent values stay percent**: +10 % of the base value stays +10 % of the leading mod's base value, +10 % of the total stays +10 % of its total.
- **Regeneration**: Iron's `mana_regen` is a factor on Iron's regeneration (1.0 = 100 %), so it becomes a percent bonus on RunelessRPG's regeneration (+15 % → × 1.15). While Iron's leads, RunelessRPG's flat regeneration bonuses (+0.25 per second → +1.25 Iron's mana per second) are paid into the pool besides Iron's own regeneration, and its percent bonuses multiply Iron's regeneration.
- RunelessRPG's base values (`baseMaxMana`, `baseManaRegen`) do not count while Iron's leads; Iron's base values do not count while RunelessRPG leads.

Which bonuses cross over is set with the `bridge…` switches in [[Configuration]].

## Rounding

Iron's counts mana as a decimal on the server but sends whole numbers to the client, and its costs are whole numbers. So numbers can differ by up to one Iron's mana, that is **0.2 RunelessRPG mana**, from what you would compute. Two examples: a client checks a cast with the whole number (the server decides), and while Iron's leads, Iron's own regeneration cuts the mana to the whole max (272.25 → 272 Iron's mana = 54.4 instead of 54.45 RunelessRPG mana). Displayed amounts are rounded to two decimals.
