# RunelessRPG Mana Bridge

RunelessRPG Mana Bridge connects [RunelessRPG](https://www.curseforge.com/minecraft/mc-mods/runelessrpg) (mana for Spell Engine spells), [Iron's Spells 'n Spellbooks](https://www.curseforge.com/minecraft/mc-mods/irons-spells-n-spellbooks) and [Ars Nouveau](https://www.curseforge.com/minecraft/mc-mods/ars-nouveau) into **one shared mana pool** on Minecraft 1.21.1 (NeoForge). Spells of all three mods take their mana from the same pool. The pack chooses which mod leads the pool, and every player chooses which mana bar to see.

![Banner](https://raw.githubusercontent.com/Drehverschluss/RunelessRPG-Mana-Bridge/main/docs/images/0.1.0/00-banner.png)

> **Beta.** Version 0.2.0 is still a beta. I tested it thoroughly with automated tests: all three modes, the choice of the mana system, costs, overcharge for every form of Iron's and Ars spells, debt, gear and Ars progress, familiars, displays, other bridges and chains, two players, clients and servers with and without the bridge. I do not play with Iron's Spells 'n Spellbooks or Ars Nouveau myself, so your reports are the real test. Please report bugs on the [issue tracker](https://github.com/Drehverschluss/RunelessRPG-Mana-Bridge/issues) and add the output of `/runelessrpg_bridge status` (see [Commands and bug reports](Commands-and-Bug-Reports)).

Iron's and Ars are both optional: the bridge connects whichever of the two is installed. Addons of both mods are not tested one by one.

## At a glance

- **One pool**: Iron's spells, Iron's Mana potion, Gluttony and the `/mana` command, Ars spells, the Ring of Jumping, the Repairing perk and the Void Jar use the same mana as Spell Engine spells. 1 Iron's mana and 1 Ars mana = 0.2 RunelessRPG mana by default. See [How it works](How-It-Works).
- **Three modes**: RunelessRPG leads (default), Iron's leads or Ars leads. The leading mod keeps its base mana, regeneration and rules for respawn and death; the others follow. See [[Modes]].
- **Gear of all mods counts**: Iron's robes, rings, spell books and upgrade orbs, Ars' enchantments, armor tiers, curios and potion, and RunelessRPG's enchantments, affixes and gear raise the pool of the leading mod. Ars' learned glyphs and spell book tier count too.
- **Choose in game** (since 0.2.0): a question at the first start, the command `/runelessrpg_bridge manaSystem <id>` and buttons in the config screen set the leading pool at runtime, without losing mana. See [Modes → Choosing the mana system](Modes#choosing-the-mana-system).
- **Same rules for all spells**: Iron's and Ars spells follow `runelessrpg:mana_cost` and the debt rules of Spell Engine spells, in every mode. See [Iron's Spells](Irons-Spells) and [Ars Nouveau](Ars-Nouveau).
- **Overcharge** (since 0.2.0): `runelessrpg:overcharge` makes Iron's and Ars spells cost more and hit harder, with the rules of Spell Engine spells; summons, zones and runes keep their bonus. See [[Overcharge]].
- **Your bar, your unit**: every player picks the mana bar and the unit of all numbers; Iron's tooltips, spell wheel and Inscription Table, Ars' gear tooltips, Rings of Discount and spell book cost bar are converted. See [[Display]].
- **Spell Mana Leech** works on direct hits of Iron's and Ars spells. See [Spell Mana Leech](Spell-Mana-Leech).
- **Other bridges**: a chain with Ars 'n Spells; Ars Mana Bridge, Mana Transform, Mana Unifier and Unified Mana are detected, so two bridges never pull at the same pool. For every function with Ars 'n Spells, turn its mana unification off. See [Other mana bridges](Other-Mana-Bridges).
- **Status command** for bug reports: `/runelessrpg_bridge status`. See [Commands and bug reports](Commands-and-Bug-Reports).

## Quick start

1. Install NeoForge `21.1` for Minecraft `1.21.1`, [RunelessRPG](https://www.curseforge.com/minecraft/mc-mods/runelessrpg) `0.4.1` or newer (with Spell Engine) and [Iron's Spells 'n Spellbooks](https://www.curseforge.com/minecraft/mc-mods/irons-spells-n-spellbooks), [Ars Nouveau](https://www.curseforge.com/minecraft/mc-mods/ars-nouveau) or both, with their dependencies.
2. Put the RunelessRPG Mana Bridge jar into the `mods` folder of the **server and every client**.
3. Play. At the first login the bridge asks which mana system should lead (in singleplayer, or an operator on a server). With RunelessRPG leading you have 20 mana and 0.5 mana per second, Iron's and Ars spells cost a fifth of their own cost (Iron's Fireball 60 → 12, an Ars projectile with Harm 25 → 5), and you see RunelessRPG's bar. For Iron's or Ars as the main magic of your pack, see [[Modes]].

## Pages

| Page | Content |
|---|---|
| [Getting started](Getting-Started) | Installation, what changes for a player with the defaults |
| [How it works](How-It-Works) | Leading pool, the switch, the factors, the principle "a mode change only changes the regeneration", the bridge for gear, rounding |
| [[Modes]] | RunelessRPG, Iron's or Ars leads, choosing it in game, templates for packs, addons, switching modes |
| [Iron's Spells](Irons-Spells) | What changes for every part of Iron's: costs, debt, channeled spells, potions, `/mana`, gear, respawn |
| [Ars Nouveau](Ars-Nouveau) | What changes for every part of Ars: costs, debt, Caster Tome, progress, familiars, Ars' rules while it leads |
| [[Display]] | Bar choice, display unit, converted tooltips, bars in debt, clients without the bridge |
| [Spell Mana Leech](Spell-Mana-Leech) | Which hits of Iron's and Ars spells count, the two entity tags, the zone glyphs |
| [[Overcharge]] | Overcharge for Iron's and Ars spells: cost, bonus, what counts as paid, summons and zones, every spell form (since 0.2.0) |
| [[Configuration]] | Every option of the server and client config |
| [Other mana bridges](Other-Mana-Bridges) | The chain with Ars 'n Spells, detection of other bridges and what happens then |
| [Commands and bug reports](Commands-and-Bug-Reports) | `/runelessrpg_bridge status`, `/runelessrpg_bridge manaSystem`, how to report a bug |
| [For mod developers](For-Mod-Developers) | The `ManaAdapter` interface and how an adapter is built |
| [[FAQ]] | Common questions |
| [[Credits]] | Licenses and credits |
