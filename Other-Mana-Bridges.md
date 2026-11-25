# Other mana bridges

There are other mods that connect Iron's mana with other mana systems. If one of them and this bridge both redirect Iron's mana, two mods pull at the same pool and the numbers become wrong (in my tests, for example, spells were cast without any cost). So the bridge **detects** them and turns its own Iron's adapter off while another bridge connects Iron's mana. Only the affected adapter turns off, never the whole mod, and the game always starts.

## Known bridges

I checked these four with their jars. The bridge reads their own switch by reflection; if the switch cannot be read, the bridge counts as active (the safe side).

| Mod | Mod ID | Switch the bridge reads | The Iron's adapter is off while … |
|---|---|---|---|
| Ars 'n Spells | `ars_n_spells` | `ENABLE_MANA_UNIFICATION` and `MANA_UNIFICATION_MODE` in its server config | its mana unification is on and its mode is not `separate` or `disabled` |
| Ars Mana Bridge | `arsmanabridge` | none (it has no switch) | it is installed |
| Mana Transform | `mana_transform` | its `ENABLED` option | it is enabled |
| Unified Mana | `unifiedmana` | `IRON_SPELLS_ENABLED` (`integrations.irons_spellbooks_enabled` in its common config) | its Iron's integration is on |

What happens then:

- One warning in the log: "Adapter irons_spellbooks is turned off because … is active".
- Operators get a chat message at login (`notifyConflictsInChat`, default `true`).
- Iron's keeps its own mana, as without this bridge. If `manaSystem = "irons_spellbooks"`, RunelessRPG leads instead.
- `/runelessrpg_bridge status` lists the bridge as "active; the Iron's Spells 'n Spellbooks adapter is off".

The bridges are looked at again at server start, at every login and after every reload of the bridge's config. If you change the switch of another bridge, the change counts at the next login of a player or the next reload.

## Options

| Option (`[general]`) | Effect |
|---|---|
| `conflictingMods` | More mod IDs of bridges that are not known. While one of them is installed, every adapter except RunelessRPG's turns off |
| `ignoreConflicts` | Keep the adapters on anyway. Only for packs that solve it otherwise; with two active bridges the numbers are wrong |
| `notifyConflictsInChat` | The chat message for operators |

## Never two bridges at the same time

Use one bridge for Iron's mana, not two. If another bridge is turned on while Iron's leads, the value Iron's reports already comes from the other bridge; when RunelessRPG takes over again it takes that value (in one of my tests with Unified Mana a player had 1 instead of 54 Iron's mana). Turn the mana function of the other bridge off before you rely on this one.

Ars 'n Spells has many other functions besides its mana unification. With its mode on `separate` or `disabled` (or the unification off), both mods run side by side and the Iron's adapter stays on.

## Second safety for unknown bridges

At startup the bridge also looks for mixins of other mods on the classes its Iron's adapter changes (`MagicData`, `MagicManager`, `AbstractSpell`, `ManaBarOverlay` and others). If it finds some, it writes **one warning** to the log, for example "Unified Mana (unifiedmana) also changes classes the irons_spellbooks adapter hooks: [AbstractSpell, MagicData, MagicManager]". It does not turn anything off, because harmless addons change these classes too. If such a mod is a mana bridge, add its mod ID to `conflictingMods`. `/runelessrpg_bridge status` lists these findings as well.
