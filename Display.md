# Display

Every player chooses which mana bar they see and in which unit all mana numbers are shown. These are client options in `config/runelessrpg_bridge-client.toml` (also in game: mod list → RunelessRPG Mana Bridge → Config → Client settings → Display; since 0.2.0 `manaDisplay` and `displayUnit` are buttons there, with a tooltip for every value). Every change works at once. The display never changes the pool, the costs or the bridge.

![Client options with the displayUnit button and its tooltip](https://raw.githubusercontent.com/Drehverschluss/RunelessRPG-Mana-Bridge/main/docs/images/0.2.0/07-config-screen.png)

## Which bar: `manaDisplay`

| Value | Shown bar |
|---|---|
| `"auto"` (default) | The bar of the leading mod: RunelessRPG's, Iron's or Ars' |
| `"runelessrpg"` | RunelessRPG's bar |
| `"irons_spellbooks"` | Iron's bar |
| `"ars_nouveau"` | Ars' bar |
| `"all"` | The bars of all connected mods (two or three) |

If the chosen mod's adapter is off, the leading mod's bar is shown. The other bars are hidden through their HUD layers (`runelessrpg:mana_bar_behind` and `runelessrpg:mana_bar_front` for RunelessRPG, `irons_spellbooks:mana_overlay` for Iron's, `ars_nouveau:mana_hud` for Ars); the configs of the three mods are not touched. Where a bar sits on the screen is set in that mod's own client config, as before.

| RunelessRPG leads | Iron's leads |
|---|---|
| ![RunelessRPG's bar](https://raw.githubusercontent.com/Drehverschluss/RunelessRPG-Mana-Bridge/main/docs/images/wiki/bar-runelessrpg.png) | ![Iron's bar](https://raw.githubusercontent.com/Drehverschluss/RunelessRPG-Mana-Bridge/main/docs/images/wiki/bar-irons.png) |

Ars leads, Ars' bar at the bottom left:

![Ars leads](https://raw.githubusercontent.com/Drehverschluss/RunelessRPG-Mana-Bridge/main/docs/images/0.1.0/08-ars-leads.png)

`manaDisplay = "all"` with RunelessRPG and Iron's:

![RunelessRPG's and Iron's bars](https://raw.githubusercontent.com/Drehverschluss/RunelessRPG-Mana-Bridge/main/docs/images/wiki/both-bars.png)

`manaDisplay = "all"` with all three mods while Ars leads: Ars' bar (bottom left), Iron's bar (67/100) and RunelessRPG's bar (67, in Ars units) show the same pool:

![All three bars](https://raw.githubusercontent.com/Drehverschluss/RunelessRPG-Mana-Bridge/main/docs/images/0.1.0/09-all-three-bars.png)

### Numbers at Ars' bar

Ars' bar shows no number; Ars draws numbers only with its own debug command `/ars-debug on` (permission level 1). With the bridge, the bar and these numbers show the shared pool in Ars units. If you want a number on screen while Ars' bar is chosen, use `manaDisplay = "all"` or RunelessRPG's bar.

## Which unit: `displayUnit`

| Value | Unit of every mana number |
|---|---|
| `AUTO` (default, "Automatic" in the config screen) | The unit of the leading mod. If exactly one bar of a mod that does not lead is shown (for example Iron's or Ars' bar while RunelessRPG leads), that mod's unit, so the bar and the tooltips match |
| `LEADER` ("Leading mod") | Always the unit of the leading mod |
| `RUNELESS` ("RunelessRPG mana") | Always RunelessRPG mana |

The unit applies to **every** mana number you see:

| Where | Converted |
|---|---|
| RunelessRPG's bar | the number at the bar |
| Iron's bar | the number and the length (shared mana and shared max in Iron's units) |
| Ars' bar | the length and the debug numbers (shared mana and shared max in Ars units) |
| Spell Engine spell tooltips | "Mana: 4" (RunelessRPG converts its own numbers) |
| Iron's spell tooltips | "12 Mana Cost", "1.2 Mana/s" for channeled spells (cost per second), with Mana Cost included |
| Iron's spell wheel | "2 Mana" |
| Iron's Inscription Table | the mana cost of the selected spell |
| Ars' Rings of Discount | "Reduce the cost of all spells by 2." (10 Ars mana in RunelessRPG units) |
| Ars' spell book | the cost bar of the spell, with Mana Cost included (see below); without Mana Cost and surcharge while Ars 'n Spells pays Ars spells itself |
| Max mana and regeneration on gear | flat values of `irons_spellbooks:max_mana`, of Ars' max mana and mana regeneration (Mana Boost, Mana Regen, armor tiers, curios, potion) and of RunelessRPG's `max_mana` / `mana_regen`; mods that use the attribute's own text show them too |

Percent values (+25 % mana regeneration, +10 % max mana) stay as they are. Since 0.2.0 every converted cost includes the overcharge surcharge, and Iron's spell tooltips and Ars casting items show an overcharge line (see [[Overcharge]]).

![The same gear in RunelessRPG and Iron's units](https://raw.githubusercontent.com/Drehverschluss/RunelessRPG-Mana-Bridge/main/docs/images/0.1.0/03-gear-in-both-units.png)

Left: RunelessRPG's unit, right: Iron's unit. An Iron's Pyromancer robe (+125 Iron's max mana) and a chestplate with +25 RunelessRPG max mana show "+25" and "+25" in RunelessRPG mana and "+125" and "+125" in Iron's mana.

![The same gear in RunelessRPG and Ars units](https://raw.githubusercontent.com/Drehverschluss/RunelessRPG-Mana-Bridge/main/docs/images/0.1.0/10-gear-in-runelessrpg-and-ars-units.png)

The same with Ars: boots with Mana Boost III (+75 Ars max mana) and the chestplate with +25 RunelessRPG max mana show "+15" and "+25" in RunelessRPG mana (left) and "+75" and "+125" in Ars mana (right).

![Iron's spell cost in both units](https://raw.githubusercontent.com/Drehverschluss/RunelessRPG-Mana-Bridge/main/docs/images/wiki/spell-cost-both-units.png)

Example with RunelessRPG leading (factor 0.2), measured in my tests:

| `manaDisplay` | Bar | Iron's Fireball | RPG Series Fireball | Iron's +50 max mana | Ars Mana Boost III | RunelessRPG +25 max mana | Ring of Lesser Discount |
|---|---|---|---|---|---|---|---|
| `"auto"`, `"runelessrpg"` or `"all"` | RunelessRPG's | 12 | 4 | +10 | +15 | +25 | by 2 |
| `"irons_spellbooks"` | Iron's | 60 | 20 | +50 | +75 | +125 | by 10 |
| `"ars_nouveau"` | Ars' | 60 | 20 | +50 | +75 | +125 | by 10 |

`convertForeignTooltips = false` shows the own numbers of Iron's and Ars in their tooltips, spell wheel, Inscription Table and Rings of Discount (without Mana Cost); RunelessRPG still converts its own numbers.

### Ars' spell book

Ars shows the cost of a spell in its spell book only as a bar: the part of the max mana the spell costs. With the bridge the bar uses the shared max and the cost with Mana Cost: a projectile with Harm (25 Ars mana) and Mana Cost 0.8 costs 20 of a shared max of 100 Ars mana.

![Ars' spell book with its cost bar](https://raw.githubusercontent.com/Drehverschluss/RunelessRPG-Mana-Bridge/main/docs/images/wiki/ars-spell-book-cost.png)

## Bars in debt: `showRunelessBarOnDebt`

Iron's and Ars bars cannot show mana below 0. While you are in debt they stand at 0, and RunelessRPG's bar appears with the minus (in the display unit), also if you chose another bar. `showRunelessBarOnDebt = false` turns that off.

![Debt](https://raw.githubusercontent.com/Drehverschluss/RunelessRPG-Mana-Bridge/main/docs/images/wiki/bar-debt.png)

![Debt while Ars leads: Ars' bar at 0, RunelessRPG's bar at −15 in Ars units](https://raw.githubusercontent.com/Drehverschluss/RunelessRPG-Mana-Bridge/main/docs/images/0.1.0/12-debt-ars-leads.png)

## Bars with casting items of other mods: `showForeignBarWithSpellWeapons`

Iron's bar in its "Contextual" mode (Iron's client option `manaBarDisplay`) and Ars' bar show only while you hold a casting item of their own mod or your mana is not full. With the bridge they also show while you hold a casting item of another connected mod: a Spell Engine spell weapon (an item with spells, for example an RPG Series staff), an Iron's spell book or an Ars spell book. So you see the pool while casting spells of any mod. `showForeignBarWithSpellWeapons = false` turns that off. Iron's "Never" and "Always" stay as you set them.

![Iron's bar with a Spell Engine staff](https://raw.githubusercontent.com/Drehverschluss/RunelessRPG-Mana-Bridge/main/docs/images/wiki/irons-bar-spell-weapon.png)

![Ars' bar with a Spell Engine staff](https://raw.githubusercontent.com/Drehverschluss/RunelessRPG-Mana-Bridge/main/docs/images/wiki/ars-bar-spell-weapon.png)

For this picture Ars' bar was moved up a little in Ars' own client config, because Spell Engine's spell bar sits at the same place by default.

## Ars' bar flashes red: `forwardInsufficientFlash`

Ars' bar flashes red when an Ars spell fails for lack of mana. With the bridge it also flashes when a Spell Engine or Iron's spell fails, so it gives the same signal as RunelessRPG's bar. `forwardInsufficientFlash = false` keeps Ars' own behavior (only Ars spells). The option only works while Ars is connected.

![Ars' bar flashes red after a failed Spell Engine spell](https://raw.githubusercontent.com/Drehverschluss/RunelessRPG-Mana-Bridge/main/docs/images/0.1.0/11-ars-bar-red-flash.png)

## Clients and servers without the bridge

| Situation | What the player sees |
|---|---|
| Bridge on the server and the client | Everything on this page |
| Bridge only on the server | Pool, costs and debt are right, the server computes them. The client has no bar choice and no converted numbers: Iron's and Ars tooltips show their own costs. Iron's and Ars bars show the shared pool (Iron's after its next sync) |
| Bridge only on the client | The client can join; the bridge stays off on this client, all mods work as without it |

`/runelessrpg_bridge status` shows "Client has the bridge: no" for a client without it.
