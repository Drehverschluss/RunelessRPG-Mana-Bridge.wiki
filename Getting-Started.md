# Getting started

## Installation

The bridge has to be installed on the **server and on every client**, in the same version. In singleplayer it is just one more mod in the `mods` folder.

| Mod | Tested version | Needed |
|---|---|---|
| NeoForge | `21.1.265` | required (`21.1.265` or newer) |
| RunelessRPG Mana Bridge | `0.2.0` | this mod |
| [RunelessRPG](https://www.curseforge.com/minecraft/mc-mods/runelessrpg) | `0.4.1` | **required** (`0.4.1` or newer; older versions lack the API the bridge needs, 0.4.1 added the methods for overcharge) |
| [Spell Engine](https://www.curseforge.com/minecraft/mc-mods/spell-engine) with Spell Power | `1.10.9`, `1.6.0` | required by RunelessRPG |
| [Iron's Spells 'n Spellbooks](https://www.curseforge.com/minecraft/mc-mods/irons-spells-n-spellbooks) | `1.21.1-3.16.4` | optional (`1.21.1-3.16.4` or newer) |
| Iron's Lib, playerAnimator | `1.21.1-2.4.0`, `2.0.4` | required by Iron's Spells 'n Spellbooks, not by the bridge |
| [Ars Nouveau](https://www.curseforge.com/minecraft/mc-mods/ars-nouveau) | `5.13.5` | optional (`5.13.5` or newer) |
| Curios API, GeckoLib | `9.5.1`, `4.9.2` | required by Iron's and Ars, not by the bridge |

Iron's and Ars are both optional for the game to start; the bridge connects whichever of the two is installed. Without both it writes one line to the log ("Mana mods present: none (nothing to do)") and changes nothing.

**Client and server versions.** A client without the bridge can join a server with it: the pool, the costs and the debt are right, because the server computes them; the client only lacks the bar choice and the converted numbers. A client with the bridge can join a server without it; the bridge then stays off on that client. A client with 0.1.0 can join a server with 0.2.0 and the other way round (tested): the pool and the costs are right, but a 0.1.0 client gets the question at the first start only as a chat line and shows costs without the overcharge surcharge, and a 0.1.0 server knows neither the question nor overcharge for Iron's and Ars spells. Update both sides to 0.2.0. Details: [[Display]].

## What changes for a player with the defaults

**The question at the first start** (since 0.2.0): while Iron's or Ars is installed, the bridge asks the owner of a singleplayer world, or an operator on a server, once at login which mana system should lead. Every button shows the base max mana and regeneration it brings; "Decide later" asks again at the next login. Packs usually answer it for you (`askForManaSystem = false`). See [Modes → Choosing the mana system](Modes#choosing-the-mana-system).

With the defaults RunelessRPG leads the pool (`manaSystem = "runelessrpg"`):

- You have **one mana pool**: RunelessRPG's 20 mana and 0.5 mana per second. Iron's spells, Iron's Mana potion, Gluttony, the `/mana` command, Ars spells, the Ring of Jumping, the Repairing perk and the Void Jar use it.
- **Costs are converted**: 1 Iron's mana and 1 Ars mana = 0.2 RunelessRPG mana. Iron's Firebolt costs 2 instead of 10, Fireball 12 instead of 60, Electrocute 1.2 per second instead of 6; an Ars projectile with Harm costs 5 instead of 25.
- **The own regeneration of Iron's and Ars is off** (RunelessRPG regenerates the pool), and Iron's rule for the mana after a respawn is skipped (the pool is full after a respawn, as in RunelessRPG).
- **Gear and progress still count**: a robe with +125 Iron's max mana gives +25 RunelessRPG max mana, a staff with +25 % Iron's mana regeneration gives +25 % regeneration, Mana Boost III (+75 Ars max mana) gives +15. Learned Ars glyphs and the spell book tier raise the pool too (50 glyphs and tier 3: +180 max mana, +3.9 per second). A familiar reserves 15 % of the pool.
- **The same rules for all spells**: RunelessRPG's Mana Cost (`runelessrpg:mana_cost`) lowers Iron's and Ars costs too, and their spells can go into mana debt like Spell Engine spells when RunelessRPG allows debt (DEBT modes, Borrowed Power). Since 0.2.0 RunelessRPG's Overcharge (`runelessrpg:overcharge`) makes them cost more and hit harder, see [[Overcharge]].
- **You see RunelessRPG's bar**, and all numbers in RunelessRPG mana, also in Iron's and Ars tooltips ("12 Mana Cost" on the Fireball scroll, "+15 Max Mana" on Mana Boost III). You can switch to Iron's or Ars' bar in the client config; then all numbers are in that mod's mana.

![RunelessRPG leads](https://raw.githubusercontent.com/Drehverschluss/RunelessRPG-Mana-Bridge/main/docs/images/0.1.0/01-runelessrpg-leads.png)

For packs where Iron's or Ars is the main magic, that mod can lead the pool instead; see [[Modes]].

## Something looks wrong?

Run `/runelessrpg_bridge status` in chat. It shows which mod leads, whether the Iron's and Ars adapters are connected and why not, and your own mana. See [Commands and bug reports](Commands-and-Bug-Reports).
