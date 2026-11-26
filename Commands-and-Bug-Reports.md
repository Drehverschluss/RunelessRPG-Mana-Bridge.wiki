# Commands and bug reports

## `/runelessrpg_bridge status`

Shows everything a bug report needs in one place. The output is in your game language; a click at the end copies the same output as **English text** to the clipboard.

| Command | Who | Shows |
|---|---|---|
| `/runelessrpg_bridge status` | every player, no rights needed | The status with your own mana |
| `/runelessrpg_bridge status <player>` | operators (permission level 2) and the server console | The status with that player's mana. Other players get "You need operator rights (permission level 2) to see the status of another player." |
| `/runelessrpg_bridge status` in the console | server console | The status without player values |

The answer is shown also on servers with the gamerule `sendCommandFeedback` set to `false`. It is kept short so that it fits into the chat (at most 20 lines with chat scale 2/3, also with all three mods, a chain with another bridge and a familiar). With the default chat size the first lines can scroll out of view; scroll up, or use the copy click, which always contains everything.

![Status output, RunelessRPG leads, all three mods, overcharge 0.2](https://raw.githubusercontent.com/Drehverschluss/RunelessRPG-Mana-Bridge/main/docs/images/0.2.0/06-status-command.png)

### What the lines mean

| Line | Meaning |
|---|---|
| Versions | NeoForge, this mod, RunelessRPG, Spell Engine, Iron's Spells 'n Spellbooks, Iron's Lib and Ars Nouveau, as far as installed |
| Leading pool | The mod that leads the pool and the value of `manaSystem`. If the configured mod cannot lead, the reason follows ("cannot be used: disabled in the config") |
| Adapters | Every known mana mod: **leads the pool**, **connected, follows** (with the factor and whether it is automatic), **installed, off** (with the reason: disabled in the config, self test failed, another bridge is active, in the chain with Ars 'n Spells only the other adapter runs) or **not installed**. RunelessRPG "follows; its own bonuses go to the leading pool" while another mod leads |
| Other mana bridges | Every known bridge that is installed, with what it means for each adapter: "its mana function is off", "the … adapter is off", "chained with the … adapter, which stays on"; plus `conflictingMods` entries and mixins of other unknown mods on the same classes (warning only) |
| Config | `manaSystem` and `foreignSpellsUseDebt`; `applyManaCost`, `applyOvercharge` (since 0.2.0) and the `bridge…` switches that are off ("all on" if none); then every other option that differs from its default |
| Player | Name and game mode; mana, max mana and debt in RunelessRPG mana; the regeneration while RunelessRPG leads; since 0.2.0 the player's overcharge with the cost factor and the damage bonus, for example "overcharge 0.2 (cost x1.2, bonus x1.1)", also at 0 (see [[Overcharge]]) |
| In the units of the other mods | The same values in the units of every connected mod |
| Bridge bonus | What the bridge gives the leading pool from the other mods' gear and Ars progress, in the leading mod's units, only the parts that are not neutral ("none" if nothing); "reserved (e.g. by Ars familiars) 15 % of the max mana" while an Ars familiar is out and Ars follows |
| Client has the bridge | Whether this player's client has the bridge. "No" is fine for the pool and the costs; only the bar choice and the converted numbers are missing |

### Example (copied text)

RunelessRPG leads, all three mods are installed, the player wears an Iron's Pyromancer robe (+125 Iron's max mana = +25) and Ars boots with Mana Boost III (+75 Ars max mana = +15), an Ars familiar is out (15 % reserved: (20 + 40) × 0.85 = 51) and the player has overcharge 0.2:

```text
===== RunelessRPG Mana Bridge status =====
Versions: NeoForge 21.1.265, Mana Bridge 0.2.0, RunelessRPG 0.4.1, Spell Engine 1.10.9, Iron's Spells 'n Spellbooks 1.21.1-3.16.4, Iron's Lib 1.21.1-2.4.0, Ars Nouveau 5.13.5
Leading pool: RunelessRPG (manaSystem = "runelessrpg")
Adapters:
 - RunelessRPG: leads the pool (its own mana storage)
 - Iron's Spells 'n Spellbooks: connected, follows (factor 0.2, automatic)
 - Ars Nouveau: connected, follows (factor 0.2, automatic)
Other mana bridges: none found
Config: manaSystem = "runelessrpg", foreignSpellsUseDebt = true; applyManaCost, applyOvercharge and bridge switches: all on; other options at their defaults
Player Dev (survival): 31.625 / 51 RunelessRPG mana, debt 0, regeneration 0.5 per second, overcharge 0.2 (cost x1.2, bonus x1.1)
 - In the units of the other mods: Iron's Spells 'n Spellbooks 158.125 / 255, debt 0; Ars Nouveau 158.125 / 255, debt 0
 - Bridge bonus (in RunelessRPG mana): max mana +40; reserved (e.g. by Ars familiars) 15 % of the max mana
 - Client has the bridge: yes
```

### Example with a chain

Ars leads, Ars 'n Spells is installed with `mana_unification_mode = "ars_primary"`, the same gear and familiar. Ars 'n Spells puts the Iron's robe into Ars' max mana itself, and Ars takes the familiar's reserve off its own max, so the bridge gives no bonus here: (100 + 75 + 125) × 0.85 = 255, rounded down by Ars to 254.

![Status with a chain](https://raw.githubusercontent.com/Drehverschluss/RunelessRPG-Mana-Bridge/main/docs/images/wiki/status-chain.png)

```text
===== RunelessRPG Mana Bridge status =====
Versions: NeoForge 21.1.265, Mana Bridge 0.2.0, RunelessRPG 0.4.1, Spell Engine 1.10.9, Iron's Spells 'n Spellbooks 1.21.1-3.16.4, Iron's Lib 1.21.1-2.4.0, Ars Nouveau 5.13.5
Leading pool: Ars Nouveau (manaSystem = "ars_nouveau")
Adapters:
 - RunelessRPG: follows; its own bonuses go to the leading pool
 - Iron's Spells 'n Spellbooks: installed, off (another bridge is active: Ars 'n' Spells; in the chain with Ars 'n' Spells only the Ars Nouveau adapter runs)
 - Ars Nouveau: connected, leads the pool (factor 0.2, automatic)
Other mana bridges:
 - Ars 'n' Spells 3.4.2 (ars_n_spells): active; the Iron's Spells 'n Spellbooks adapter is off; chained with the Ars Nouveau adapter, which stays on
Config: manaSystem = "ars_nouveau", foreignSpellsUseDebt = true; applyManaCost, applyOvercharge and bridge switches: all on; other options at their defaults
Player Dev (survival): 33.25 / 50.8 RunelessRPG mana, debt 0, overcharge 0 (cost x1, bonus x1)
 - In the units of the other mods: Ars Nouveau 166.25 / 254, debt 0
 - Bridge bonus (in Ars Nouveau mana): none
 - Client has the bridge: yes
```

## `/runelessrpg_bridge manaSystem`

**(since 0.2.0)** Shows or changes the leading pool (`manaSystem`, see [[Modes]]) while the game runs.

| Command | Who | Does |
|---|---|---|
| `/runelessrpg_bridge manaSystem` | every player and the server console | Shows the leading pool, the possible values and the values that are not possible right now, with the reason. For a player who may change it, the values are green and a click puts the command into the chat line |
| `/runelessrpg_bridge manaSystem <id>` | operators (permission level 2), the server console and the owner of a singleplayer or LAN world (also without cheats) | Sets `manaSystem`, turns `askForManaSystem` off, saves the server config and switches the pool at once, without losing mana or debt |

![The command without an id, as an operator](https://raw.githubusercontent.com/Drehverschluss/RunelessRPG-Mana-Bridge/main/docs/images/0.2.0/17-command-mana-system.png)

- Tab completion offers only the values that can lead right now, and only to a player who may change the value.
- Answers: "Ars Nouveau now leads the shared mana pool (was RunelessRPG)." or "RunelessRPG keeps leading the shared mana pool."
- An unknown ID: "Unknown mana system "botania". Possible values: …". A value that cannot lead right now: ""ars_nouveau" cannot lead right now: mod not installed" (or "another bridge is active: …").
- Without the rights: "You need operator rights (permission level 2) to change the mana system."
- The answers also show with the gamerule `sendCommandFeedback` set to `false`, and in English on clients without the bridge.

## Reporting a bug

1. Run `/runelessrpg_bridge status` in chat, as the player who has the problem.
2. Click **[Copy as text for a bug report]** at the end of the output.
3. Open a [new issue](https://github.com/Drehverschluss/RunelessRPG-Mana-Bridge/issues/new/choose) and choose **Bug report**. Paste the status into its field and fill in what happened, what you expected and how to get there.
4. If you have one, upload `logs/latest.log` to [mclo.gs](https://mclo.gs) and paste the link.

If the server does not start, there is no status; then the log is the most important part. Please also name other magic and mana mods in your pack (Iron's and Ars addons, other mana bridges, with Ars 'n Spells its `mana_unification_mode`), and the client options you changed (`manaDisplay`, `displayUnit`).

Ideas, for example another mana mod the bridge should connect, are welcome as a **Feature request** on the same page.
