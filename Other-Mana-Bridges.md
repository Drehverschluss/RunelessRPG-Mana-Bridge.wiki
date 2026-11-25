# Other mana bridges

There are other mods that connect Iron's or Ars mana with other mana systems. If one of them and this bridge both redirect the same mana, two mods pull at the same pool and the numbers become wrong (in my tests, for example, spells were cast without any cost). So the bridge **detects** them and turns its own adapter for that mod off while another bridge connects its mana. Only the affected adapter turns off, never the whole mod, and the game always starts. With Ars 'n Spells the bridge can also work in a **chain**.

## Known bridges

I checked these five with their jars. Ars 'n Spells, Ars Mana Bridge, Mana Unifier and Unified Mana also ran in my tests; Mana Transform could not be tested in game (it needs Dragon Survival), only its jar was read. The bridge reads their own switches by reflection; if a switch cannot be read, the bridge counts as active (the safe side).

| Mod | Mod ID | Switch the bridge reads | Iron's adapter | Ars adapter |
|---|---|---|---|---|
| [Ars 'n Spells](https://www.curseforge.com/minecraft/mc-mods/ars-n-spells) | `ars_n_spells` | `enable_mana_unification` and `mana_unification_mode` in `ars_n_spells-server.toml` | see the chain below | see the chain below |
| Ars Mana Bridge | `arsmanabridge` | none (it has no switch) | off while it is installed | off while it is installed |
| Mana Transform | `mana_transform` | its `ENABLED` option | off while it is enabled | – |
| Mana Unifier | `manaunifier` | none (it has no switch) | off while it is installed | off while it is installed |
| Unified Mana | `unifiedmana` | `integrations.irons_spellbooks_enabled` and `integrations.ars_nouveau_enabled` in its common config | off while its Iron's integration is on | off while its Ars integration is on |

What happens when an adapter turns off:

- One warning in the log: "Adapter … is turned off because … is active".
- Operators get a chat message at login (`notifyConflictsInChat`, default `true`).
- That mod keeps its own mana, as without this bridge. If it should lead (`manaSystem`), RunelessRPG leads instead, with a warning that names the reason.
- `/runelessrpg_bridge status` lists the bridge, for example "Ars Mana Bridge 1.0.0 (arsmanabridge): active; the Iron's Spells 'n Spellbooks adapter is off; the Ars Nouveau adapter is off".

The bridges are looked at again at server start, at every login, after every reload of the bridge's config and, while one of them is installed, once per second. A change of another bridge's switch (also with a command such as Ars 'n Spells' `/ans mode set`) counts within a second, without a restart or relog.

## The chain with Ars 'n Spells

Ars 'n Spells connects Ars and Iron's itself and has many other functions (Ars spells in Iron's spell books and the other way round, rituals, affinities). Its mana unification is on by default, in the mode `iss_primary`. With `chainWithArsNSpells = true` (default) the bridge works together with it:

| `mana_unification_mode` of Ars 'n Spells | Iron's adapter | Ars adapter | `manaSystem` may be |
|---|---|---|---|
| `iss_primary` (its default: Iron's is its one pool, Ars reads it) | on | off | `runelessrpg` or `irons_spellbooks` |
| `ars_primary` (Ars is its one pool, Iron's reads it) | off | on | `runelessrpg` or `ars_nouveau` |
| `hybrid` | off | off | `runelessrpg` |
| `separate`, `disabled`, or the unification off | on | on | all three |

In a chain only one adapter runs: it connects its mod with the leading pool, and Ars 'n Spells connects that mod with the other one. In my tests every spell paid exactly once and right in both chains (Ars projectile + Harm 5, Iron's Fireball 12, RPG Series Fireball 4 RunelessRPG mana), nothing was converted twice, the max mana with gear of both mods was right and a relog kept the mana. If `manaSystem` names the mod whose adapter is off in the chain, RunelessRPG leads with a warning ("in the chain with Ars 'n' Spells only the … adapter runs").

**Limits of a chain:** Ars 'n Spells pays the spells of the mods it connects itself, so these spells skip `runelessrpg:mana_cost` and the debt rules. Spell Mana Leech only goes through the bridge for the mod whose adapter runs; spells of the mod whose adapter is off give none:

| Chain | Paid by Ars 'n Spells (without Mana Cost and debt) | No Spell Mana Leech through the bridge |
|---|---|---|
| `iss_primary` | Ars spells | Ars spells |
| `ars_primary` | Iron's spells and Ars spells | Iron's spells |

Measured in my tests (one Husk, `spell_mana_leech` 0.5, Ars touch + Harm and Iron's Shockwave): on `ars_primary` Ars spells gave Spell Mana Leech and Iron's spells did not, with RunelessRPG and with Ars leading; on `iss_primary` it was the other way round; on `separate` both gave it.

Further limits: on `ars_primary` Iron's own regeneration keeps running (the Iron's adapter is off, and Ars 'n Spells does not stop it), so the pool regenerates 2 % of Iron's max mana per second on top of the leading mod's regeneration (0.4 RunelessRPG mana per second with the base values). In my tests this also made Ars 'n Spells cancel some Iron's casts, because the mana changed while it took the payment; casting again worked. On `iss_primary` the reserve of Ars familiars does not count, and Ars' own bar takes its max from Iron's attribute, so with RunelessRPG's own max mana bonuses it can look overfilled while RunelessRPG leads. In the chain the full pool and the costs are still right; only these displays and functions are missing.

**Recommendation:** if every function of the bridge should work for both mods (Mana Cost, debt, Spell Mana Leech, familiars), set Ars 'n Spells to `separate`. Then both adapters run, Ars 'n Spells keeps all its other functions, and its cross functions (for example an Iron's spell as an Ars glyph) pay right from the shared pool, as my tests showed.

`chainWithArsNSpells = false` turns the chain off: then any active mana unification of Ars 'n Spells turns both adapters off.

## Options

| Option (`[general]`) | Effect |
|---|---|
| `chainWithArsNSpells` | The chain with Ars 'n Spells (see above) |
| `conflictingMods` | More mod IDs of bridges that are not known. While one of them is installed, every adapter except RunelessRPG's turns off |
| `ignoreConflicts` | Keep the adapters on anyway. Only for packs that solve it otherwise; with two active bridges the numbers are wrong |
| `notifyConflictsInChat` | The chat message for operators |

## Never two bridges at the same time

Use one bridge for each mod's mana, not two (the chain above is the one exception, because there each bridge connects other pools). If another bridge is turned on while Iron's or Ars leads, the value that mod reports already comes from the other bridge; when RunelessRPG takes over again it takes that value (in one of my tests with Unified Mana a player had 1 instead of 54 Iron's mana). Turn the mana function of the other bridge off before you rely on this one.

## Second safety for unknown bridges

At startup the bridge also looks for mixins of other mods on the classes its adapters change (Iron's: `MagicData`, `MagicManager`, `AbstractSpell`, `ManaBarOverlay` and others; Ars: `ManaCap`, `ManaCapEvents`, `LivingCaster`, `SpellResolver`, `GuiManaHUD` and others). If it finds some, it writes **one warning** to the log, for example "`<mod name>` (`<mod id>`) also changes classes the ars_nouveau adapter hooks: [LivingCaster, ManaCap]". It does not turn anything off, because harmless addons change these classes too. If such a mod is a mana bridge, add its mod ID to `conflictingMods`. The known bridges and mods listed in `conflictingMods` get no such warning, because they have their own line in the log and in `/runelessrpg_bridge status`. The server writes the warning when it starts, a client when it joins a world (then the server config with `conflictingMods` is known).
