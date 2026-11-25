# FAQ

## Which mode should I use with Iron's addons?

Let Iron's lead (`manaSystem = "irons_spellbooks"`). Then Iron's own mana is the pool, and addons that read Iron's mana or its attribute `irons_spellbooks:max_mana` see the real numbers. While RunelessRPG leads, addon spells still pay from the shared pool, but an addon that reads the max mana attribute gets Iron's own value without RunelessRPG's gear. Details: [Modes → Iron's addons](Modes#irons-addons-in-both-modes).

## Why is my Iron's mana empty after I died?

Iron's leads in your pack, and Iron's own rule decides the mana after a respawn: `manaSpawnPercent` in `irons_spellbooks-server.toml` (section `[Misc]`), default `0.0` = empty. Set it to `1.0` to start full. While RunelessRPG leads, the pool is full after a respawn.

## Why are there two "Max Mana" lines in a tooltip?

RunelessRPG and Iron's each have their own max mana attribute, and gear can have both (for example an Iron's robe with a RunelessRPG affix from Apotheosis, or gear a pack gave both values). Both count for the one pool: the bridge converts the value of the mod that does not lead. With the display unit both lines show the same unit, so you can add them up. Example: "+25 Max Mana" (Iron's robe, converted) and "+25 Max Mana" (RunelessRPG) give +50 RunelessRPG max mana while RunelessRPG leads.

## Why does nothing happen with Ars Nouveau?

This version only connects Iron's Spells 'n Spellbooks. Ars Nouveau keeps its own mana, its own bar and its own costs; the bridge does not touch it. `/runelessrpg_bridge status` shows "installed, but this version has no adapter for it".

## Why is a number off by 0.2?

Iron's sends whole numbers to the client and its costs are whole numbers. One Iron's mana is 0.2 RunelessRPG mana with the default factor, so numbers can differ by up to 0.2 from what you compute. The server always decides with the exact value. See [How it works → Rounding](How-It-Works#rounding).

## Why does my Iron's Fireball cost 12 and not 60?

RunelessRPG leads and you see RunelessRPG's bar, so every number is in RunelessRPG mana: 60 Iron's mana × 0.2 = 12. Switch to Iron's bar (`manaDisplay = "irons_spellbooks"` in the client config) to see 60 again. The cost itself is the same share of the pool either way.

## Why does Iron's bar show 0 while I still cast?

You are in mana debt (RunelessRPG's DEBT mode or Borrowed Power). Iron's bar cannot show debt, so it stays at 0; RunelessRPG's bar appears with the minus. Everything that comes into the pool pays the debt first.

## Iron's own regeneration does not work.

While RunelessRPG leads, Iron's regeneration is off on purpose: RunelessRPG regenerates the shared pool (0.5 per second by default, plus bonuses; Iron's `mana_regen` gear counts as a percent bonus). If you want Iron's regeneration (2 % of the max mana per second), let Iron's lead.

## The Iron's adapter is off. Why?

`/runelessrpg_bridge status` shows the reason in the line of the adapter: disabled in the config, the self test failed (Iron's changed in an update), or another mana bridge is active. See [Other mana bridges](Other-Mana-Bridges).

## Do I need the mod on the client?

Yes, it should be on the server and on every client. A client without it can join and plays with the right pool and costs, but without the bar choice and the converted numbers. See [Display → Clients and servers without the bridge](Display#clients-and-servers-without-the-bridge).

## Can I switch the mode on an existing world?

Yes. Best while the server runs: then every online player keeps their mana and debt. See [Modes → Switching modes](Modes#switching-modes).

## How do I report a bug?

Run `/runelessrpg_bridge status`, click "[Copy as text for a bug report]" and paste it into a [bug report](https://github.com/Drehverschluss/RunelessRPG-Mana-Bridge/issues/new/choose). See [Commands and bug reports](Commands-and-Bug-Reports).
