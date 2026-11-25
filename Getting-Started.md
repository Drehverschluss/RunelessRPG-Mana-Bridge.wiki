# Getting started

## Installation

The bridge has to be installed on the **server and on every client**, in the same version. In singleplayer it is just one more mod in the `mods` folder.

| Mod | Tested version | Needed |
|---|---|---|
| NeoForge | `21.1.265` | required (`21.1.265` or newer) |
| RunelessRPG Mana Bridge | `0.1.0` | this mod |
| [RunelessRPG](https://www.curseforge.com/minecraft/mc-mods/runelessrpg) | `0.4.0` | **required** (`0.4.0` or newer; older versions lack the API the bridge needs) |
| [Spell Engine](https://www.curseforge.com/minecraft/mc-mods/spell-engine) with Spell Power | `1.10.9`, `1.6.0` | required by RunelessRPG |
| [Iron's Spells 'n Spellbooks](https://www.curseforge.com/minecraft/mc-mods/irons-spells-n-spellbooks) | `1.21.1-3.16.4` | optional for the game to start, but without it the bridge does nothing (`1.21.1-3.16.4` or newer) |
| Iron's Lib, GeckoLib, Curios API, playerAnimator | `1.21.1-2.4.0`, `4.9.2`, `9.5.1`, `2.0.4` | required by Iron's Spells 'n Spellbooks, not by the bridge |
| Ars Nouveau | `5.13.5` | not connected yet, the bridge does nothing for it |

Without Iron's the bridge writes one line to the log ("Mana mods present: none (nothing to do)") and changes nothing.

**Client and server versions.** A client without the bridge can join a server with it: the pool, the costs and the debt are right, because the server computes them; the client only lacks the bar choice and the converted numbers. A client with the bridge can join a server without it; the bridge then stays off on that client. Details: [[Display]].

## What changes for a player with the defaults

With the defaults RunelessRPG leads the pool (`manaSystem = "runelessrpg"`):

- You have **one mana pool**: RunelessRPG's 20 mana and 0.5 mana per second. Iron's spells, Iron's Mana potion, Gluttony and the `/mana` command use it.
- **Iron's costs are converted**: 1 Iron's mana = 0.2 RunelessRPG mana. Firebolt costs 2 instead of 10, Fireball 12 instead of 60, Electrocute 1.2 per second instead of 6.
- **Iron's own regeneration is off** (RunelessRPG regenerates the pool), and Iron's rule for the mana after a respawn is skipped (the pool is full after a respawn, as in RunelessRPG).
- **Iron's gear still counts**: a robe with +125 Iron's max mana gives +25 RunelessRPG max mana, a staff with +25 % Iron's mana regeneration gives +25 % regeneration.
- **The same rules for all spells**: RunelessRPG's Mana Cost (`runelessrpg:mana_cost`) lowers Iron's costs too, and Iron's spells can go into mana debt like Spell Engine spells when RunelessRPG allows debt (DEBT modes, Borrowed Power).
- **You see RunelessRPG's bar**, and all numbers in RunelessRPG mana, also in Iron's tooltips ("12 Mana Cost" on the Fireball scroll). You can switch to Iron's bar in the client config; then all numbers are in Iron's mana.

![RunelessRPG leads](https://raw.githubusercontent.com/Drehverschluss/RunelessRPG-Mana-Bridge/main/docs/images/0.1.0/01-runelessrpg-leads.png)

For packs where Iron's is the main magic, Iron's can lead the pool instead; see [[Modes]].

## Something looks wrong?

Run `/runelessrpg_bridge status` in chat. It shows which mod leads, whether the Iron's adapter is connected and why not, and your own mana. See [Commands and bug reports](Commands-and-Bug-Reports).
