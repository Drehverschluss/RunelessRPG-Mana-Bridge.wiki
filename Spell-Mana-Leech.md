# Spell Mana Leech

RunelessRPG's attribute `runelessrpg:spell_mana_leech` gives mana back for the damage of direct spell hits. With the bridge it also works on **Iron's spells** and **Ars spells**, in every mode, with all of RunelessRPG's rules:

- Only hits of spells **you cast yourself**. Channeled ticks count.
- Further targets in the same tick give less (25 %), with **one counter for all mods**: a Spell Engine, an Iron's and an Ars hit in the same tick count as first, second and third target.
- No mana from overkill: the damage counts up to the target's health and absorption.
- Healing gives nothing. Targets in `#runelessrpg:no_mana_leech` (armor stands by default) give nothing.
- The mana goes into the leading pool in RunelessRPG mana, so it is converted while Iron's or Ars leads.
- Since 0.2.0 the damage includes the [[Overcharge]] bonus: an Iron's Firebolt with 6 damage gave 3 mana at `spell_mana_leech` 0.5, and 3.3 with overcharge 0.2 (6.6 damage).

The switches are `irons_spellbooks.spellManaLeech` and `ars_nouveau.spellManaLeech` (default `true`). Details of the attribute: [RunelessRPG wiki → Overcharge and leech](https://github.com/Drehverschluss/RunelessRPG/wiki/Overcharge-and-Leech).

In my tests an Iron's Shockwave and an Ars spell that hit in the same tick gave 100 % and 25 % (shared counter), and the same with a Spell Engine Frost Nova and an Ars spell.

## Which hits of Iron's spells count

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

## Which hits of Ars spells count

Ars spells deal their damage through Ars' spell damage event. A hit counts if you cast the spell yourself (the caster is you as a player, not a rune, a turret or a familiar) and no **zone glyph** comes before the damaging glyph. The zone glyphs are the option `ars_nouveau.leechZoneGlyphs`, by default `ars_nouveau:glyph_linger`, `ars_nouveau:glyph_wall` and `ars_nouveau:glyph_orbit`: after them the spell stays for a while and hits again and again. The bridge checks the glyphs of every part of the spell, also the part that Linger, Wall and Orbit start on their own.

Measured in my tests (Harm on Husks, `spell_mana_leech` 0.5):

| Spell | Counts | Why |
|---|---|---|
| Projectile + Harm | yes | one hit when the projectile lands |
| Touch + Harm | yes | one hit when you cast it |
| Self + Harm | – | it only hits yourself, RunelessRPG does not count hits on yourself |
| Underfoot + Burst + Harm, Projectile + Burst + Harm | yes, further targets 25 % | one area in one moment, like Frost Nova of Spell Engine |
| Projectile + Delay + Harm | yes | the same spell, only later |
| Projectile + Linger + Harm | no | Linger is a zone glyph |
| Touch + Wall + Harm | no | Wall is a zone glyph |
| Self + Orbit + Harm | no | Orbit is a zone glyph (the projectiles circle and hit on their own) |
| Runes (also "sensitive" runes) | no | the rune casts the spell, not you |
| Turrets | no | the turret casts the spell with a fake player |
| Summons, effects (Wither, fire, poison) | no | no direct spell hit |
| Overkill on a target with 1 health | only up to the health | as with Spell Engine spells |

Example: Burst should not give mana either. Set in `config/runelessrpg_bridge-server.toml`:

```toml
[ars_nouveau]
leechZoneGlyphs = ["ars_nouveau:glyph_linger", "ars_nouveau:glyph_wall", "ars_nouveau:glyph_orbit", "ars_nouveau:glyph_burst"]
```

The change works at once. Glyphs of Ars addons can be added with their IDs the same way. `ars_nouveau.spellManaLeech = false` turns Spell Mana Leech off for all Ars spells.

In a chain with Ars 'n Spells one adapter is off, and spells of that mod give no Spell Mana Leech through the bridge: Ars spells on `iss_primary`, Iron's spells on `ars_primary` (see [Other mana bridges](Other-Mana-Bridges)).
