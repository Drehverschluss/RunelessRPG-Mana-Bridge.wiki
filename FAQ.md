# FAQ

## I was asked which mana system should lead. What should I pick?

**(since 0.2.0)** The bridge asks the owner of a singleplayer world or an operator once at login, while Iron's or Ars is installed. Pick the mod that is the main magic of your world: RunelessRPG for Spell Engine and the RPG Series (small pool, fixed regeneration), Iron's or Ars if you mostly cast their spells or use many of their addons. Each button shows the base max mana and regeneration it brings. The gear and the Ars progress of all mods count either way, and you can change it later without losing mana. See [Modes → Which mode fits my pack?](Modes#which-mode-fits-my-pack).

## How do I stop the question?

Answer it once: every button, also keeping the current value, turns `askForManaSystem` off. "Decide later" or Esc asks again at the next login. Packs set `askForManaSystem = false` in the `runelessrpg_bridge-server.toml` they ship, then nobody is asked. On a client without the bridge the question is a chat line; doing nothing means "later".

## Why is the server settings button in the config screen grey?

NeoForge lets the config screen edit server options only in a singleplayer world that is not open to LAN. In the main menu they are not loaded yet; on a server or with LAN open they are greyed out. Use `/runelessrpg_bridge manaSystem <id>` for the leading pool (operators, see [Commands and bug reports](Commands-and-Bug-Reports#runelessrpg_bridge-manasystem)) or edit the file on the server.

## Why does my Iron's scroll get no overcharge bonus?

Scrolls cost no mana, and overcharge only works on spells you pay for, as with Spell Engine spells: no surcharge, no bonus. The same goes for Ars turrets, runes from Runic Chalk and spells that Ars 'n Spells pays. See [[Overcharge]].

## Why do my Ars spells cost no overcharge surcharge with Ars 'n Spells?

Ars 'n Spells pays Ars spells itself in every mode of its mana unification, also on `separate`. These payments skip overcharge, `runelessrpg:mana_cost` and the debt rules of the bridge, so they also get no overcharge bonus. Set `enable_mana_unification = false` in `ars_n_spells-server.toml` if every function of the bridge should work for Ars spells. See [Other mana bridges](Other-Mana-Bridges#the-chain-with-ars-n-spells).

## Does my summon keep its overcharge bonus when I switch weapons?

Yes. Summons, zones and runes keep the overcharge they were made with, for their whole lifetime, also after the chunk is saved and loaded (RunelessRPG's `overchargeAffectsSummons`, default on). Taking off the gear or switching weapons afterwards changes nothing; the next summon takes the new value. See [Overcharge → Summons, zones and runes](Overcharge#summons-zones-and-runes-keep-their-bonus).

## Which mode should I use with Iron's or Ars addons?

Let the mod lead whose addons you use most: `manaSystem = "irons_spellbooks"` or `"ars_nouveau"`. Then that mod's own mana is the pool, and addons that read its mana or its max mana see the real numbers. While another mod leads, addon spells still pay from the shared pool, but an addon that reads the max mana attribute gets the mod's own value without the gear of the other mods. Details: [Modes → Iron's addons](Modes#irons-addons-in-both-directions) and [Ars Nouveau → Addons](Ars-Nouveau#addons-of-ars).

## Why is my Iron's mana empty after I died?

Iron's leads in your pack, and Iron's own rule decides the mana after a respawn: `manaSpawnPercent` in `irons_spellbooks-server.toml` (section `[Misc]`), default `0.0` = empty. Set it to `1.0` to start full. While RunelessRPG leads, the pool is full after a respawn; while Ars leads, you keep the mana you had when you died.

## Why is my Ars mana smaller after a relog or respawn?

Ars leads in your pack, and Ars computes the max mana at login and respawn before your gear counts again. If its first regeneration step comes before that, Ars cuts the mana down to that max, so mana above the max without gear is lost (with Mana Boost III a full 175 can become 100). Whether it happens depends on the tick in which you log in or respawn, so it does not happen every time. This is Ars' own behavior; it happens without the bridge too. While RunelessRPG or Iron's leads, it does not happen to the shared pool.

## Why does Ars' bar show no number?

Ars never draws a number at its bar, only the bar itself. Ars shows numbers with its debug command `/ars-debug on` (permission level 1); with the bridge they show the shared pool in Ars units. For a number on screen, choose RunelessRPG's bar or `manaDisplay = "all"` in the client config. See [[Display]].

## Why do Ars glyphs also give me mana for the RPG Series?

While Ars follows, Ars' progress (learned glyphs and the spell book tier) counts for the shared pool (`bridgeProgression`, default on). Without it, an Ars player would have about a tenth of the mana Ars itself gives. The pool is shared, so the extra mana is there for Spell Engine and Iron's spells too. A pack that does not want that sets `bridgeProgression = false`. See [Ars Nouveau → Why the progress counts](Ars-Nouveau#why-the-progress-counts).

## Why does my familiar take 16 % and not 15 %?

Ars leads in your pack. Ars takes the familiar's 15 % off its max and rounds down to a whole number: 100 × 0.85 = 84, so 16 mana are reserved. While Ars follows, the bridge takes exactly 15 % of the shared max (20 → 17).

## Why do Ars spells ignore Mana Cost with Ars 'n Spells?

Ars 'n Spells pays the spells of the mods it connects itself: Ars spells in every mode of its mana unification (`iss_primary`, `ars_primary` and also `separate`), Iron's spells on `ars_primary`. These payments skip `runelessrpg:mana_cost`, the debt rules and the overcharge of the bridge. Set `enable_mana_unification = false` in `ars_n_spells-server.toml` if every function of the bridge should work for Iron's and Ars spells; `separate` is not enough. See [Other mana bridges](Other-Mana-Bridges#the-chain-with-ars-n-spells).

## Why are there two "Max Mana" lines in a tooltip?

RunelessRPG, Iron's and Ars each have their own max mana attribute, and gear can have more than one (for example an Iron's robe with a RunelessRPG affix from Apotheosis, or gear a pack gave both values). All of them count for the one pool: the bridge converts the values of the mods that do not lead. With the display unit all lines show the same unit, so you can add them up. Example: "+25 Max Mana" (Iron's robe, converted) and "+25 Max Mana" (RunelessRPG) give +50 RunelessRPG max mana while RunelessRPG leads.

## Why is a number off by 0.2?

Iron's sends whole numbers to the client, its costs are whole numbers, and Ars' costs and max mana are whole numbers. One Iron's or Ars mana is 0.2 RunelessRPG mana with the default factor, so numbers can differ by up to 0.2 from what you compute. The server always decides with the exact value. See [How it works → Rounding](How-It-Works#rounding).

## Why does my Iron's Fireball cost 12 and not 60?

RunelessRPG leads and you see RunelessRPG's bar, so every number is in RunelessRPG mana: 60 Iron's mana × 0.2 = 12. Switch to Iron's bar (`manaDisplay = "irons_spellbooks"` in the client config) to see 60 again. The cost itself is the same share of the pool either way. The same goes for Ars: Mana Boost III shows "+15" with RunelessRPG's bar and "+75" with Ars' bar.

## Why does Iron's or Ars' bar show 0 while I still cast?

You are in mana debt (RunelessRPG's DEBT mode or Borrowed Power). Iron's and Ars bars cannot show debt, so they stay at 0; RunelessRPG's bar appears with the minus. Everything that comes into the pool pays the debt first.

## The own regeneration of Iron's or Ars does not work.

While another mod leads, their regeneration is off on purpose: the leading mod regenerates the shared pool (RunelessRPG 0.5 per second by default, plus bonuses; Iron's `mana_regen` gear counts as a percent bonus, Ars' Mana Regen, potion and progress as flat bonuses). If you want Iron's regeneration (2 % of the max mana per second) or Ars' (5 per second plus glyphs and tier), let that mod lead.

## The Iron's or Ars adapter is off. Why?

`/runelessrpg_bridge status` shows the reason in the line of the adapter: disabled in the config, the self test failed (the mod changed in an update), another mana bridge is active, or a chain with Ars 'n Spells in which only the other adapter runs. See [Other mana bridges](Other-Mana-Bridges).

## Do I need the mod on the client?

Yes, it should be on the server and on every client. A client without it can join and plays with the right pool and costs, but without the bar choice and the converted numbers. See [Display → Clients and servers without the bridge](Display#clients-and-servers-without-the-bridge).

## Can I switch the mode on an existing world?

Yes, in every direction. Best while the server runs, for example with `/runelessrpg_bridge manaSystem <id>` (since 0.2.0): then every online player keeps their mana and debt. See [Modes → Switching modes](Modes#switching-modes).

## How do I report a bug?

Run `/runelessrpg_bridge status`, click "[Copy as text for a bug report]" and paste it into a [bug report](https://github.com/Drehverschluss/RunelessRPG-Mana-Bridge/issues/new/choose). See [Commands and bug reports](Commands-and-Bug-Reports).
