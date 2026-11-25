# Configuration

| File | Side | Content |
|---|---|---|
| `config/runelessrpg_bridge-server.toml` | server (in singleplayer the integrated server) | Leading pool, debt rule, other bridges, one section per adapter |
| `config/runelessrpg_bridge-client.toml` | every client | Bar and display unit |

Both can also be changed in game: mod list → RunelessRPG Mana Bridge → Config. The server options can only be edited there in singleplayer (NeoForge does not allow it while connected to a server); on a server, edit the file.

![Config screen while connected to a server](https://raw.githubusercontent.com/Drehverschluss/RunelessRPG-Mana-Bridge/main/docs/images/wiki/config-screen-top.png)

**Every option works at runtime.** NeoForge reloads a changed file on its own; the bridge then looks at the leader, the adapters and the other bridges again on the server thread and sends the new values to the clients. A change of `manaSystem` moves every online player's mana and debt into the new pool (see [Modes](Modes#switching-modes)).

## Server: `[general]`

| Option | Default | Values | Effect |
|---|---|---|---|
| `manaSystem` | `"runelessrpg"` | `"runelessrpg"`, `"irons_spellbooks"` | Mod ID of the mod that leads the shared pool. If it cannot lead (not installed, adapter off, self test failed, another bridge active, unknown ID), RunelessRPG leads with one warning in the log. See [[Modes]] |
| `foreignSpellsUseDebt` | `true` | | Spells of other mods (Iron's) may go into mana debt like Spell Engine spells (RunelessRPG's `DEBT` and `DEBT_LIMIT` modes, Borrowed Power). Off: they always need the full mana |
| `conflictingMods` | `[]` | list of mod IDs | More mod IDs of bridges that touch the same mana pools. While one of them is installed, every adapter except RunelessRPG's turns off. The known bridges are detected anyway, see [Other mana bridges](Other-Mana-Bridges) |
| `ignoreConflicts` | `false` | | Keep all adapters on even if another bridge is active. Only for packs that solve it in another way: two bridges at the same pool give wrong numbers |
| `notifyConflictsInChat` | `true` | | Tell operators in chat at login which adapter is off because of another bridge |

## Server: `[runelessrpg]`

RunelessRPG's own bonuses while **another mod leads** the pool (they have no effect while RunelessRPG leads).

| Option | Default | Effect |
|---|---|---|
| `bridgeMaxMana` | `true` | Modifiers on `runelessrpg:max_mana` (gear, enchantments, affixes) count for the leading pool. Flat values are converted into its unit (+25 → +125 Iron's mana with the factor 0.2) |
| `bridgeManaRegen` | `true` | Modifiers on `runelessrpg:mana_regen` count: flat values are paid into the pool besides its own regeneration (+0.25 per second → +1.25 Iron's mana per second), percent values multiply its regeneration |
| `bridgePercentBonuses` | `true` | Percent modifiers on `runelessrpg:max_mana` (of the base value or of the total) count as the same percent on the leading pool. Off: only flat max mana counts |

## Server: `[irons_spellbooks]`

The section exists also while Iron's is not installed, so its values stay when Iron's is removed and added again. It only has an effect while Iron's is installed.

| Option | Default | Values | Effect |
|---|---|---|---|
| `enabled` | `true` | | Connect Iron's to the shared pool. Off: Iron's keeps its own mana as without the bridge; if Iron's leads, RunelessRPG leads instead |
| `manaFactor` | `-1.0` | −1 … 1000 | 1 Iron's mana = this much RunelessRPG mana. −1 = automatic: RunelessRPG base max mana ÷ Iron's base max mana (20 ÷ 100 = 0.2 with the defaults), so it follows changed base values. Every value of 0 or less means automatic |
| `applyManaCost` | `true` | | `runelessrpg:mana_cost` (with its lower limit and Spell Infinity) applies to Iron's spells, in both modes |
| `bridgeMaxMana` | `true` | | Max mana bonuses of Iron's (modifiers on `irons_spellbooks:max_mana` above the base: gear, rings, upgrade orbs, effects) count for the leading pool while Iron's does not lead; flat values converted with the factor (+50 → +10) |
| `bridgeManaRegen` | `true` | | Iron's `mana_regen` above 1.0 counts as a percent bonus on the leading pool's regeneration while Iron's does not lead (+15 % → × 1.15) |
| `bridgePercentBonuses` | `true` | | Percent modifiers on `irons_spellbooks:max_mana` count as the same percent on the leading pool. Off: only flat max mana counts. (Iron's `mana_regen` is always a percent and depends only on `bridgeManaRegen`) |
| `disableOwnRegen` | `true` | | While Iron's does not lead: Iron's own regeneration is off for players; the leading pool regenerates |
| `ignoreOwnRespawnRule` | `true` | | While Iron's does not lead: Iron's does not set the mana after a respawn (its `manaSpawnPercent`); the leading pool decides |
| `spellManaLeech` | `true` | | `runelessrpg:spell_mana_leech` also works on direct hits of Iron's spells, see [Spell Mana Leech](Spell-Mana-Leech) |

Turning a `bridge…` switch off lowers the max mana at once; RunelessRPG then limits the mana to the new max, as with taking off gear.

## Client: `[display]`

| Option | Default | Values | Effect |
|---|---|---|---|
| `manaDisplay` | `"auto"` | `"auto"`, `"all"`, `"runelessrpg"`, `"irons_spellbooks"` | Which mana bar is shown: the leading mod's, all, or the bar of that mod. If that mod's adapter is off, the leading mod's bar is shown |
| `showRunelessBarOnDebt` | `true` | | Also show RunelessRPG's bar while you are in mana debt (other bars cannot show debt) |
| `displayUnit` | `AUTO` | `AUTO`, `LEADER`, `RUNELESS` | Unit for all displayed mana amounts: the leading mod's or of the one other bar you show (`AUTO`), always the leading mod's (`LEADER`), always RunelessRPG mana (`RUNELESS`) |
| `convertForeignTooltips` | `true` | | Convert mana amounts in tooltips of other mods (Iron's spell costs, spell wheel, Inscription Table, max mana on gear) to the display unit |
| `showForeignBarWithSpellWeapons` | `true` | | Iron's bar in its "Contextual" mode also shows while you hold a casting item of another mod (a Spell Engine spell weapon) |

Details and pictures: [[Display]].

## What the server sends to the clients

NeoForge sends the server config to a client only once, at login. So the bridge sends its own small payload at login, after every config reload and whenever the leader or an adapter changes: the leading pool, `foreignSpellsUseDebt` and for every adapter whether it is connected, its configured `manaFactor` and `applyManaCost`. The client uses them for its own check before a cast and for the displays. The channel is optional: clients without the bridge get nothing and can still join.

## Options of other mods that matter

| Mod, file | Option | Why |
|---|---|---|
| RunelessRPG, `runelessrpg-server.toml` | `baseMaxMana`, `baseManaRegen` | Base pool while RunelessRPG leads; `baseMaxMana` also sets the automatic factor. No effect on the pool while Iron's leads |
| RunelessRPG, `runelessrpg-server.toml` | `manaMode`, `maxDebtPercent`, `creativeFreeCasting`, `minManaCostPercent` | Debt mode, lower limit of Mana Cost and creative casting, also for Iron's spells |
| Iron's, `irons_spellbooks-server.toml` `[Misc]` | `manaSpawnPercent`, `manaRegenMultiplier` | Mana after a respawn and regeneration speed while Iron's leads |
| Iron's, `irons_spellbooks-client.toml` | `manaBarDisplay` and the bar position | Iron's own bar (Never / Always / Contextual, anchor and offset) |
| Iron's, spell config | `mana_multiplier` per spell | Iron's own spell costs; the bridge converts whatever Iron's computes |
