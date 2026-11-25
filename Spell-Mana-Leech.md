# Spell Mana Leech

RunelessRPG's attribute `runelessrpg:spell_mana_leech` gives mana back for the damage of direct spell hits. With the bridge it also works on **Iron's spells**, in both modes, with all of RunelessRPG's rules:

- Only hits of spells **you cast yourself**. Channeled ticks count.
- Further targets in the same tick give less (25 %), with **the same counter** as Spell Engine spells.
- No mana from overkill: the damage counts up to the target's health and absorption.
- Healing gives nothing. Targets in `#runelessrpg:no_mana_leech` (armor stands by default) give nothing.
- The mana goes into the leading pool in RunelessRPG mana, so it is converted while Iron's leads.

The switch is `irons_spellbooks.spellManaLeech` (default `true`). Details of the attribute: [RunelessRPG wiki → Overcharge and leech](https://github.com/Drehverschluss/RunelessRPG/wiki/Overcharge-and-Leech).

## Which hits count

A hit counts if its damage source is an Iron's spell (`SpellDamageSource`), its owner is you, and the **direct entity** is

- you yourself (instant and channeled spells: Ray of Frost, Electrocute, Eldritch Blast …), or
- an Iron's spell projectile (`AbstractMagicProjectile`) or cone (`AbstractConeProjectile`, for example Fire Breath).

Zones that stay (`AoeEntity` and its subclasses: Blizzard, Poison Cloud, Earthquake …), summons and damage over time do not count. Two entity tags change the rule; `excluded` wins over `direct`:

| Tag | Default entries | Why |
|---|---|---|
| `runelessrpg_bridge:spell_leech/direct` | `minecraft:lightning_bolt`, `minecraft:evoker_fangs`, `minecraft:firework_rocket`, `irons_spellbooks:devour_jaw`, `irons_spellbooks:sunbeam`, `irons_spellbooks:ice_spike`, `irons_spellbooks:poison_splash` | Instant hits with one hit per target that do not stay as a zone |
| `runelessrpg_bridge:spell_leech/excluded` | `irons_spellbooks:echoing_sword`, `irons_spellbooks:echoing_arrow`, `irons_spellbooks:ball_lightning` | Projectile classes that act on their own (Echoing Strikes is triggered by a weapon hit) or stay for a while (Ball Lightning) |

All entries are optional (`"required": false`), so the tags also load without Iron's.

## Iron's spells (3.16.4)

In my tests I cast all 111 Iron's spells against three targets; 51 of them hit in the test window. This is the result with the default tags.

| Counts | Does not count |
|---|---|
| Acupuncture, Blood Needles, Blood Slash, Devour, Ray of Siphoning, Wither Skull, Dragon Breath, Magic Arrow, Magic Missile, Starfall, Shadow Slash, Chain Creeper, Lob Creeper, Fang Strike, Fang Swirl, Firecracker, Arrow Volley, Throw, Blaze Storm, Flaming Barrage, Burning Dash, Fireball, Firebolt, Fire Breath, Magma Bomb, Scorch, Fire Arrow, Raise Hell, Guiding Bolt, Sunbeam, Divine Smite, Cone of Cold, Icicle, Ray of Frost, Ice Spikes, Ascension, Lightning Bolt, Electrocute, Lightning Lance, Shockwave, Volt Strike, Poison Arrow, Poison Breath, Poison Splash, Stomp, Eldritch Blast | Thunderstorm (strikes on its own every 2 seconds), Ball Lightning, Firefly Swarm, Earthquake, Wisp; fire fields, poison clouds and other damage over time; summons |

- Fang Swirl uses the same fangs as Fang Strike and cannot be told apart, so it counts too.
- Raise Hell counts because Iron's sets the player as its direct entity.
- Chain Lightning did not hit in the test window; by the rule it counts (a projectile that ends by itself). Echoing Strikes does not count (excluded by the tag).
- Spells that did not hit in the test window (mostly spells without damage) follow the same rule.

## Changing it with a datapack

Example: Firebolt should not give mana. Add a file `data/runelessrpg_bridge/tags/entity_type/spell_leech/excluded.json` to a datapack (or `kubejs/data/…`):

```json
{
  "replace": false,
  "values": [
    { "id": "irons_spellbooks:firebolt", "required": false }
  ]
}
```

`irons_spellbooks:firebolt` is the entity type of the Firebolt projectile. After `/reload` Firebolt hits give no mana. To let an entity of an addon count, add its entity type to `spell_leech/direct.json` the same way.
