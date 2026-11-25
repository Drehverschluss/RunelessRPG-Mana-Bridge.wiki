# Modes

`manaSystem` in `config/runelessrpg_bridge-server.toml` decides which mod leads the shared pool. The leading mod keeps its base mana, regeneration, respawn rule and gear; the other one follows (see [How it works](How-It-Works)).

| | RunelessRPG leads (default) | Iron's leads |
|---|---|---|
| `manaSystem` | `"runelessrpg"` | `"irons_spellbooks"` |
| Base max mana | RunelessRPG `baseMaxMana`: 20 | Iron's `max_mana` base value: 100 |
| Regeneration | RunelessRPG: 0.5 per second plus `runelessrpg:mana_regen` bonuses; Iron's `mana_regen` counts as a percent bonus | Iron's: 2 % of the max mana per second (`mana_regen` × `manaRegenMultiplier`); RunelessRPG's flat regeneration bonuses are paid in besides it, its percent bonuses multiply it |
| After a respawn | full (RunelessRPG) | Iron's `manaSpawnPercent` (default `0.0` = empty) |
| Iron's own regeneration and respawn rule | off for players (`disableOwnRegen`, `ignoreOwnRespawnRule`) | on, Iron's works as without the bridge |
| Gear of the other mod | Iron's max mana and regeneration bonuses count (converted) | RunelessRPG's max mana and regeneration bonuses count (converted) |
| Costs of Spell Engine spells | in RunelessRPG mana (Fireball 4) | in Iron's mana (Fireball 20) |
| Costs of Iron's spells | Iron's cost × Mana Cost × 0.2 (Fireball 12) | Iron's cost × Mana Cost (Fireball 60) |
| Debt | RunelessRPG's own negative mana | RunelessRPG's debt account; Iron's mana stays at 0 until the debt is paid |
| Bar by default (`manaDisplay = "auto"`) | RunelessRPG's | Iron's |

## Which mode fits my pack?

- **RunelessRPG leads** (default) fits packs where Spell Engine and the RPG Series are the main magic and Iron's spells are an extra. The pool is small (20 mana), regenerates at a fixed rate and is full after a respawn.
- **Iron's leads** fits packs where Iron's is the main magic, and especially **packs with many Iron's addons or with other mods that read or change Iron's mana themselves**. Then Iron's own mana *is* the pool, and every mod that looks at Iron's mana or at the attribute `irons_spellbooks:max_mana` sees the real numbers.

### Iron's addons in both modes

I checked in the code what applies to addons. Addons are not tested one by one.

| What an addon does | RunelessRPG leads | Iron's leads |
|---|---|---|
| Its spells extend Iron's `AbstractSpell` | The cost check (`canBeCastedBy`) and the payment (`SpellOnCastEvent` in `castSpell`) are hooked in the base class, so addon spells pay from the shared pool with Mana Cost and the debt rules, unless an addon replaces these methods or takes mana in its own way | Same |
| It reads or changes mana through Iron's `MagicData` (`getMana`, `setMana`, `addMana`) | Goes through the switch: it sees and changes the shared pool in Iron's units; `ChangeManaEvent` still fires | `MagicData` is the pool itself |
| It reads the attribute `irons_spellbooks:max_mana` | **Iron's own value** (100 plus Iron's gear), not the shared max: RunelessRPG's gear and base are missing there. Effects of an addon that use "percent of max mana" can be off. The bridge only redirects Iron's own places (bar, Mana potion, regeneration) | The real max of the pool, RunelessRPG's gear included (bridge modifiers on the attribute) |
| It listens to `ChangeManaEvent`, `SpellPreCastEvent`, `SpellOnCastEvent` | Fired as before; `SpellOnCastEvent` reports the cost before the bridge sets it to 0 (the bridge listens last and pays through RunelessRPG) | Same |

So with many addons, Iron's should lead. If something does not work with an addon, please report it with the output of `/runelessrpg_bridge status`.

## Template: RunelessRPG leads (default)

`config/runelessrpg_bridge-server.toml`:

```toml
[general]
manaSystem = "runelessrpg"
```

Nothing else is needed. RunelessRPG's `baseMaxMana` and `baseManaRegen` set the pool; Iron's gear counts through the bridge.

## Template: Iron's is the main magic

`config/runelessrpg_bridge-server.toml`:

```toml
[general]
manaSystem = "irons_spellbooks"
```

`config/irons_spellbooks-server.toml` (Iron's own config): Iron's empties the mana after a respawn by default. To start full after a respawn, as with RunelessRPG:

```toml
[Misc]
manaSpawnPercent = 1.0
```

`manaSpawnPercent` is a share of Iron's max mana at the moment of the respawn (before gear is applied again), as Iron's does it without the bridge. Iron's regeneration speed is Iron's `manaRegenMultiplier` in the same section.

While Iron's leads:

- RunelessRPG's `baseMaxMana` and `baseManaRegen` have no effect on the pool. `baseMaxMana` still sets the automatic factor (`baseMaxMana = 10` → factor 0.1, so Spell Engine spells cost ten times their RunelessRPG cost in Iron's mana).
- Spell Engine spells cost five times their RunelessRPG cost in Iron's mana: Fireball 20, Fire Meteor 50, Frost Blizzard 140. RunelessRPG's spell tooltip shows these numbers.
- RunelessRPG's potions and mana orbs still give a percent of the max mana, now of Iron's max.
- RunelessRPG's enchantments, affixes and gear with `runelessrpg:max_mana` or `runelessrpg:mana_regen` count for Iron's mana (+25 → +125 Iron's max mana).

## Regeneration in the two modes

| | RunelessRPG leads | Iron's leads |
|---|---|---|
| Base | 0.5 RunelessRPG mana per second | 2 % of Iron's max mana per second (with 100 max: 2 Iron's mana = 0.4 RunelessRPG mana) |
| Flat bonuses (`runelessrpg:mana_regen` + value) | added to RunelessRPG's regeneration | paid into Iron's pool, converted (+0.25 → +1.25 Iron's mana per second) |
| Percent bonuses of RunelessRPG | multiply RunelessRPG's regeneration | multiply Iron's regeneration |
| Iron's `mana_regen` bonuses (staves, Amethyst Resonance Charm, +25 % / +15 %) | multiply RunelessRPG's regeneration | Iron's own |

Iron's regeneration grows with the max mana, RunelessRPG's does not. A player with a lot of Iron's max mana fills up more slowly while RunelessRPG leads than in Iron's own game; if that does not fit, let Iron's lead.

## Debt

Iron's mana cannot go below 0. RunelessRPG keeps the debt in its own **debt account** (in RunelessRPG mana), so `DEBT`, `DEBT_LIMIT` and Borrowed Power work in both modes:

- If the pool is not enough, Iron's mana goes to 0 and the rest goes onto the account.
- Everything that comes into the pool afterwards pays the debt first: Iron's regeneration, Iron's Mana potion, RunelessRPG's potions and orbs. Iron's mana stays at 0 until the debt is paid.
- Borrowed Power's backlash follows the account. Death clears it, logout keeps it.
- Iron's bar shows 0 during the debt; RunelessRPG's bar appears with the minus (see [[Display]]).

Whether Iron's spells may go into debt at all is `foreignSpellsUseDebt` (default `true`): then they follow the same rules as Spell Engine spells.

## Switching modes

- **At runtime** (change the config while the server runs): every online player keeps their mana and debt. RunelessRPG moves the current value into the new pool (at most its max; a minus goes onto the debt account). Clients get the new leader at once.
- **While the server is stopped**: only online players are moved. After a restart with a different `manaSystem`, every player starts with the value the new pool last had (for Iron's the last saved Iron's mana). Debt in RunelessRPG's own pool stays there until RunelessRPG leads again. If you change the mode on a running world, do it while the server runs.
- If Iron's cannot lead (adapter off, self test failed, another bridge active), RunelessRPG leads with one warning in the log, and `/runelessrpg_bridge status` shows the reason.
