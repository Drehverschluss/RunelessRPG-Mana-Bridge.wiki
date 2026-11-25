# Commands and bug reports

## `/runelessrpg_bridge status`

Shows everything a bug report needs in one place. The output is in your game language; a click at the end copies the same output as **English text** to the clipboard.

| Command | Who | Shows |
|---|---|---|
| `/runelessrpg_bridge status` | every player, no rights needed | The status with your own mana |
| `/runelessrpg_bridge status <player>` | operators (permission level 2) and the server console | The status with that player's mana. Other players get "You need operator rights (permission level 2) to see the status of another player." |
| `/runelessrpg_bridge status` in the console | server console | The status without player values |

The answer is shown also on servers with the gamerule `sendCommandFeedback` set to `false`.

![Status output](https://raw.githubusercontent.com/Drehverschluss/RunelessRPG-Mana-Bridge/main/docs/images/0.1.0/06-status-command.png)

### What the lines mean

| Line | Meaning |
|---|---|
| Versions | Minecraft, NeoForge, this mod, RunelessRPG, Spell Engine, Iron's Spells 'n Spellbooks, Iron's Lib and Ars Nouveau, as far as installed |
| Leading pool | The mod that leads the pool and the value of `manaSystem`. If the configured mod cannot lead, the reason follows ("cannot be used: disabled in the config") |
| Adapters | Every known mana mod: **leads the pool**, **connected, follows the leading pool** (with the factor and whether it is automatic), **installed, off** (with the reason: disabled in the config, self test failed, another bridge is active) or **not installed**. Ars Nouveau shows "installed, but this version has no adapter for it" |
| Other mana bridges | Known bridges that are installed and whether they are active, plus `conflictingMods` entries and mixins of other mods on the same classes (warning only) |
| Config | `manaSystem`, `foreignSpellsUseDebt`, `applyManaCost` of every adapter and the `bridge…` switches that are off ("all on" if none); then every other option that differs from its default |
| Player | Name and game mode; mana, max mana and debt in RunelessRPG mana; the regeneration while RunelessRPG leads; the same values in the units of every connected mod; the bonus the bridge gives the leading pool (in its units) |
| Client has the bridge | Whether this player's client has the bridge. "No" is fine for the pool and the costs; only the bar choice and the converted numbers are missing |

### Example (copied text)

RunelessRPG leads, the player wears an Iron's Pyromancer robe (+125 Iron's max mana = +25) and leggings with +25 RunelessRPG max mana:

```text
===== RunelessRPG Mana Bridge status =====
Versions: Minecraft 1.21.1, NeoForge 21.1.265, RunelessRPG Mana Bridge 0.1.0, RunelessRPG 0.4.0, Spell Engine 1.10.9, Iron's Spells 'n Spellbooks 1.21.1-3.16.4, Iron's Lib 1.21.1-2.4.0
Leading pool: RunelessRPG (manaSystem = "runelessrpg")
Adapters:
 - RunelessRPG 0.4.0: leads the pool (its own mana storage)
 - Iron's Spells 'n Spellbooks 1.21.1-3.16.4: connected, follows the leading pool (factor 0.2, automatic)
Other mana bridges: none found
Config: manaSystem = "runelessrpg", foreignSpellsUseDebt = true, irons_spellbooks.applyManaCost = true; bridge switches: all on
Other options: all at their defaults
Player Dev (survival):
 - Mana: 20.25 / 70 RunelessRPG mana, debt 0
 - Regeneration: 0.5 RunelessRPG mana per second
 - In Iron's Spells 'n Spellbooks mana: 101.25 / 350, debt 0
 - Bridge bonus (in RunelessRPG mana): max mana +25, +0 % of base, x1 on the total; regeneration +0 per second, +0 %, x1
 - Client has the bridge: yes
```

## Reporting a bug

1. Run `/runelessrpg_bridge status` in chat, as the player who has the problem.
2. Click **[Copy as text for a bug report]** at the end of the output.
3. Open a [new issue](https://github.com/Drehverschluss/RunelessRPG-Mana-Bridge/issues/new/choose) and choose **Bug report**. Paste the status into its field and fill in what happened, what you expected and how to get there.
4. If you have one, upload `logs/latest.log` to [mclo.gs](https://mclo.gs) and paste the link.

If the server does not start, there is no status; then the log is the most important part. Please also name other magic and mana mods in your pack (Iron's addons, other mana bridges), and the client options you changed (`manaDisplay`, `displayUnit`).

Ideas, for example another mana mod the bridge should connect, are welcome as a **Feature request** on the same page.
