# RunelessRPG Mana Bridge

RunelessRPG Mana Bridge connects [RunelessRPG](https://www.curseforge.com/minecraft/mc-mods/runelessrpg) (mana for Spell Engine spells) and [Iron's Spells 'n Spellbooks](https://www.curseforge.com/minecraft/mc-mods/irons-spells-n-spellbooks) into **one shared mana pool** on Minecraft 1.21.1 (NeoForge). Spells of both mods take their mana from the same pool. The pack chooses which mod leads the pool, and every player chooses which mana bar to see.

![Banner](https://raw.githubusercontent.com/Drehverschluss/RunelessRPG-Mana-Bridge/main/docs/images/0.1.0/00-banner.png)

> **Beta.** This is the first version (0.1.0). I tested it thoroughly with automated tests: both modes, costs, debt, gear of both mods, displays, other bridges, two players, clients and servers with and without the bridge. I do not play with Iron's Spells 'n Spellbooks myself, so your reports are the real test. Please report bugs on the [issue tracker](https://github.com/Drehverschluss/RunelessRPG-Mana-Bridge/issues) and add the output of `/runelessrpg_bridge status` (see [Commands and bug reports](Commands-and-Bug-Reports)).

At the moment only Iron's Spells 'n Spellbooks is connected. Ars Nouveau is not connected; with Ars installed the bridge does nothing for it.

## At a glance

- **One pool**: Iron's spells, Iron's Mana potion, Gluttony and the `/mana` command use the same mana as Spell Engine spells. 1 Iron's mana = 0.2 RunelessRPG mana by default. See [How it works](How-It-Works).
- **Two modes**: RunelessRPG leads (default) or Iron's leads. The leading mod keeps its base mana, regeneration and respawn rule; the other one follows. See [[Modes]].
- **Gear of both mods counts**: Iron's robes, rings, spell books and upgrade orbs raise the pool while RunelessRPG leads, RunelessRPG's enchantments, affixes and gear while Iron's leads.
- **Same rules for all spells**: Iron's spells follow `runelessrpg:mana_cost` and the debt rules of Spell Engine spells, in both modes. See [Iron's Spells](Irons-Spells).
- **Your bar, your unit**: every player picks the mana bar and the unit of all numbers; Iron's tooltips, spell wheel and Inscription Table are converted. See [[Display]].
- **Spell Mana Leech** works on direct hits of Iron's spells. See [Spell Mana Leech](Spell-Mana-Leech).
- **Other bridges** (Ars 'n Spells, Ars Mana Bridge, Mana Transform, Unified Mana) are detected, so two bridges never pull at the same pool. See [Other mana bridges](Other-Mana-Bridges).
- **Status command** for bug reports: `/runelessrpg_bridge status`. See [Commands and bug reports](Commands-and-Bug-Reports).

## Quick start

1. Install NeoForge `21.1` for Minecraft `1.21.1`, [RunelessRPG](https://www.curseforge.com/minecraft/mc-mods/runelessrpg) `0.4.0` or newer (with Spell Engine) and [Iron's Spells 'n Spellbooks](https://www.curseforge.com/minecraft/mc-mods/irons-spells-n-spellbooks) with its dependencies.
2. Put the RunelessRPG Mana Bridge jar into the `mods` folder of the **server and every client**.
3. Play. RunelessRPG leads the pool: you have 20 mana and 0.5 mana per second, Iron's spells cost a fifth of their Iron's cost (Fireball 60 → 12), and you see RunelessRPG's bar. For Iron's as the main magic of your pack, see [[Modes]].

## Pages

| Page | Content |
|---|---|
| [Getting started](Getting-Started) | Installation, what changes for a player with the defaults |
| [How it works](How-It-Works) | Leading pool, the switch, the factor, the principle "a mode change only changes the regeneration", the bridge for gear, rounding |
| [[Modes]] | RunelessRPG leads or Iron's leads, templates for packs, Iron's addons, switching modes |
| [Iron's Spells](Irons-Spells) | What changes for every part of Iron's: costs, debt, channeled spells, potions, `/mana`, gear, respawn |
| [[Display]] | Bar choice, display unit, converted tooltips, bars in debt, clients without the bridge |
| [Spell Mana Leech](Spell-Mana-Leech) | Which hits of Iron's spells count, the two entity tags |
| [[Configuration]] | Every option of the server and client config |
| [Other mana bridges](Other-Mana-Bridges) | Detection of other bridges and what happens then |
| [Commands and bug reports](Commands-and-Bug-Reports) | `/runelessrpg_bridge status`, how to report a bug |
| [For mod developers](For-Mod-Developers) | The `ManaAdapter` interface and how an adapter is built |
| [[FAQ]] | Common questions |
| [[Credits]] | Licenses and credits |
