# Display

Every player chooses which mana bar they see and in which unit all mana numbers are shown. These are client options in `config/runelessrpg_bridge-client.toml` (also in game: mod list → RunelessRPG Mana Bridge → Config → Client settings → Display). Every change works at once. The display never changes the pool, the costs or the bridge.

![Client options](https://raw.githubusercontent.com/Drehverschluss/RunelessRPG-Mana-Bridge/main/docs/images/0.1.0/07-config-screen.png)

## Which bar: `manaDisplay`

| Value | Shown bar |
|---|---|
| `"auto"` (default) | The bar of the leading mod: RunelessRPG's while RunelessRPG leads, Iron's while Iron's leads |
| `"runelessrpg"` | RunelessRPG's bar |
| `"irons_spellbooks"` | Iron's bar |
| `"all"` | Both bars |

If the chosen mod's adapter is off, the leading mod's bar is shown. The other bar is hidden through its HUD layer (`runelessrpg:mana_bar_behind` and `runelessrpg:mana_bar_front` for RunelessRPG, `irons_spellbooks:mana_overlay` for Iron's); the configs of RunelessRPG and Iron's are not touched. Where a bar sits on the screen is set in that mod's own client config, as before.

| RunelessRPG leads | Iron's leads |
|---|---|
| ![RunelessRPG's bar](https://raw.githubusercontent.com/Drehverschluss/RunelessRPG-Mana-Bridge/main/docs/images/wiki/bar-runelessrpg.png) | ![Iron's bar](https://raw.githubusercontent.com/Drehverschluss/RunelessRPG-Mana-Bridge/main/docs/images/wiki/bar-irons.png) |

Both bars with `manaDisplay = "all"`:

![Both bars](https://raw.githubusercontent.com/Drehverschluss/RunelessRPG-Mana-Bridge/main/docs/images/wiki/both-bars.png)

## Which unit: `displayUnit`

| Value | Unit of every mana number |
|---|---|
| `AUTO` (default) | The unit of the leading mod. If exactly one bar of a mod that does not lead is shown (for example Iron's bar while RunelessRPG leads), that mod's unit, so the bar and the tooltips match |
| `LEADER` | Always the unit of the leading mod |
| `RUNELESS` | Always RunelessRPG mana |

The unit applies to **every** mana number you see:

| Where | Converted |
|---|---|
| RunelessRPG's bar | the number at the bar |
| Iron's bar | the number and the length (shared mana and shared max in Iron's units) |
| Spell Engine spell tooltips | "Mana: 4" (RunelessRPG converts its own numbers) |
| Iron's spell tooltips | "12 Mana Cost", "1.2 Mana/s" for channeled spells (cost per second), with Mana Cost included |
| Iron's spell wheel | "2 Mana" |
| Iron's Inscription Table | the mana cost of the selected spell |
| Max mana on gear | flat values of `irons_spellbooks:max_mana` and of RunelessRPG's `max_mana` / `mana_regen`; mods that use the attribute's own text (for example Gearscope) show it too |

Percent values (+25 % mana regeneration, +10 % max mana) stay as they are.

![The same gear in both units](https://raw.githubusercontent.com/Drehverschluss/RunelessRPG-Mana-Bridge/main/docs/images/0.1.0/03-gear-in-both-units.png)

Left: RunelessRPG's unit, right: Iron's unit. An Iron's Pyromancer robe (+125 Iron's max mana) and a chestplate with +25 RunelessRPG max mana show "+25" and "+25" in RunelessRPG mana and "+125" and "+125" in Iron's mana.

![Iron's spell cost in both units](https://raw.githubusercontent.com/Drehverschluss/RunelessRPG-Mana-Bridge/main/docs/images/wiki/spell-cost-both-units.png)

Example with RunelessRPG leading (factor 0.2), measured in my tests:

| `manaDisplay` | Bar | Iron's Fireball | RPG Series Fireball | Iron's +50 max mana | RunelessRPG +25 max mana |
|---|---|---|---|---|---|
| `"auto"`, `"runelessrpg"` or `"all"` | RunelessRPG's | 12 | 4 | +10 | +25 |
| `"irons_spellbooks"` | Iron's | 60 | 20 | +50 | +125 |

`convertForeignTooltips = false` shows Iron's own numbers in Iron's tooltips, spell wheel and Inscription Table (without Mana Cost); RunelessRPG still converts its own numbers.

## Bars in debt: `showRunelessBarOnDebt`

Iron's bar cannot show mana below 0. While you are in debt it stands at 0, and RunelessRPG's bar appears with the minus (in the display unit), also if you chose Iron's bar. `showRunelessBarOnDebt = false` turns that off.

![Debt](https://raw.githubusercontent.com/Drehverschluss/RunelessRPG-Mana-Bridge/main/docs/images/wiki/bar-debt.png)

## Iron's bar with Spell Engine weapons: `showForeignBarWithSpellWeapons`

Iron's bar in its "Contextual" mode (Iron's client option `manaBarDisplay`) shows only while you hold an Iron's casting item or your mana is not full. With the bridge it also shows while you hold a Spell Engine spell weapon (an item with spells, for example an RPG Series staff), so you see the pool while casting Spell Engine spells. `showForeignBarWithSpellWeapons = false` turns that off. Iron's "Never" and "Always" stay as you set them.

![Iron's bar with a Spell Engine staff](https://raw.githubusercontent.com/Drehverschluss/RunelessRPG-Mana-Bridge/main/docs/images/wiki/irons-bar-spell-weapon.png)

## Clients and servers without the bridge

| Situation | What the player sees |
|---|---|
| Bridge on the server and the client | Everything on this page |
| Bridge only on the server | Pool, costs and debt are right, the server computes them. The client has no bar choice (RunelessRPG's bar in RunelessRPG mana, Iron's bar by Iron's own rules) and no converted numbers: Iron's tooltips show Iron's own costs. Iron's bar shows the shared mana after Iron's next sync |
| Bridge only on the client | The client can join; the bridge stays off on this client, both mods work as without it |

`/runelessrpg_bridge status` shows "Client has the bridge: no" for a client without it.
