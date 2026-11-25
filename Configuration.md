# Configuration

| File | Side | Content |
|---|---|---|
| `config/runelessrpg_bridge-server.toml` | server (in singleplayer the integrated server) | Leading pool, debt rule, other bridges, one section per adapter |
| `config/runelessrpg_bridge-client.toml` | every client | Bar, display unit, converted tooltips, Ars' red flash |

Both can also be changed in game: mod list → RunelessRPG Mana Bridge → Config. The server options can only be edited there in singleplayer (NeoForge does not allow it while connected to a server); on a server, edit the file.

![Config screen while connected to a server](https://raw.githubusercontent.com/Drehverschluss/RunelessRPG-Mana-Bridge/main/docs/images/wiki/config-screen-top.png)

**Every option works at runtime.** NeoForge reloads a changed file on its own; the bridge then looks at the leader, the adapters and the other bridges again on the server thread and sends the new values to the clients. A change of `manaSystem` moves every online player's mana and debt into the new pool (see [Modes](Modes#switching-modes)).

The sections `[irons_spellbooks]` and `[ars_nouveau]` exist also while that mod is not installed, so their values stay when the mod is removed and added again. They only have an effect while the mod is installed.

## Server: `[general]`

| Option | Default | Values | Effect |
|---|---|---|---|
| `manaSystem` | `"runelessrpg"` | `"runelessrpg"`, `"irons_spellbooks"`, `"ars_nouveau"` | Mod ID of the mod that leads the shared pool. If it cannot lead (not installed, adapter off, self test failed, another bridge active, its adapter is off in a chain, unknown ID), RunelessRPG leads with one warning in the log. See [[Modes]] |
| `foreignSpellsUseDebt` | `true` | | Spells of other mods (Iron's, Ars) may go into mana debt like Spell Engine spells (RunelessRPG's `DEBT` and `DEBT_LIMIT` modes, Borrowed Power). Off: they always need the full mana |
| `conflictingMods` | `[]` | list of mod IDs | More mod IDs of bridges that touch the same mana pools. While one of them is installed, every adapter except RunelessRPG's turns off. The known bridges are detected anyway, see [Other mana bridges](Other-Mana-Bridges) |
| `ignoreConflicts` | `false` | | Keep all adapters on even if another bridge is active. Only for packs that solve it in another way: two bridges at the same pool give wrong numbers |
| `notifyConflictsInChat` | `true` | | Tell operators in chat at login which adapter is off because of another bridge |
| `chainWithArsNSpells` | `true` | | Chain with the mana unification of Ars 'n Spells: in its mode `iss_primary` only the Iron's adapter runs, in `ars_primary` only the Ars adapter, and Ars 'n Spells keeps Ars ↔ Iron's. Off: any active mana unification of Ars 'n Spells turns both adapters off (`hybrid` always does). See [Other mana bridges](Other-Mana-Bridges#the-chain-with-ars-n-spells) |

## Server: `[runelessrpg]`

RunelessRPG's own bonuses while **another mod leads** the pool (they have no effect while RunelessRPG leads).

| Option | Default | Effect |
|---|---|---|
| `bridgeMaxMana` | `true` | Modifiers on `runelessrpg:max_mana` (gear, enchantments, affixes) count for the leading pool. Flat values are converted into its unit (+25 → +125 Iron's or Ars mana with the factor 0.2) |
| `bridgeManaRegen` | `true` | Modifiers on `runelessrpg:mana_regen` count: flat values are added to the leading mod's regeneration (+0.25 per second → +1.25 Iron's or Ars mana per second), percent values multiply it |
| `bridgePercentBonuses` | `true` | Percent modifiers on `runelessrpg:max_mana` (of the base value or of the total) count as the same percent on the leading pool. Off: only flat max mana counts |

## Server: `[irons_spellbooks]`

| Option | Default | Values | Effect |
|---|---|---|---|
| `enabled` | `true` | | Connect Iron's to the shared pool. Off: Iron's keeps its own mana as without the bridge; if Iron's leads, RunelessRPG leads instead |
| `manaFactor` | `-1.0` | −1 … 1000 | 1 Iron's mana = this much RunelessRPG mana. −1 = automatic: RunelessRPG base max mana ÷ Iron's base max mana (20 ÷ 100 = 0.2 with the defaults), so it follows changed base values. Every value of 0 or less means automatic |
| `applyManaCost` | `true` | | `runelessrpg:mana_cost` (with its lower limit and Spell Infinity) applies to Iron's spells, in every mode |
| `bridgeMaxMana` | `true` | | Max mana bonuses of Iron's (modifiers on `irons_spellbooks:max_mana` above the base: gear, rings, upgrade orbs, effects) count for the leading pool while Iron's does not lead; flat values converted with the factor (+50 → +10) |
| `bridgeManaRegen` | `true` | | Iron's `mana_regen` above 1.0 counts as a percent bonus on the leading pool's regeneration while Iron's does not lead (+15 % → × 1.15) |
| `bridgePercentBonuses` | `true` | | Percent modifiers on `irons_spellbooks:max_mana` count as the same percent on the leading pool while Iron's does not lead. Off: only flat max mana counts. (Iron's `mana_regen` is always a percent and depends only on `bridgeManaRegen`) |
| `disableOwnRegen` | `true` | | While Iron's does not lead: Iron's own regeneration is off for players; the leading pool regenerates |
| `ignoreOwnRespawnRule` | `true` | | While Iron's does not lead: Iron's does not set the mana after a respawn (its `manaSpawnPercent`); the leading pool decides |
| `spellManaLeech` | `true` | | `runelessrpg:spell_mana_leech` also works on direct hits of Iron's spells, see [Spell Mana Leech](Spell-Mana-Leech) |

## Server: `[ars_nouveau]`

| Option | Default | Values | Effect |
|---|---|---|---|
| `enabled` | `true` | | Connect Ars to the shared pool. Off: Ars keeps its own mana as without the bridge; if Ars leads, RunelessRPG leads instead |
| `manaFactor` | `-1.0` | −1 … 1000 | 1 Ars mana = this much RunelessRPG mana. −1 = automatic: RunelessRPG base max mana ÷ Ars' `baseMax` (20 ÷ 100 = 0.2 with the defaults). Every value of 0 or less means automatic |
| `applyManaCost` | `true` | | `runelessrpg:mana_cost` (with its lower limit and Spell Infinity) applies to Ars spells, after Ars' own discounts and cost events, in every mode |
| `bridgeMaxMana` | `true` | | Only while Ars does not lead: max mana bonuses of Ars gear (modifiers on Ars' max mana: Mana Boost, armor tiers, perks, curios, effects) and changes of Ars addons count for the leading pool; flat values converted (+75 → +15) |
| `bridgeManaRegen` | `true` | | Only while Ars does not lead: regeneration bonuses of Ars gear (Mana Regen, armor tiers, the Mana Regeneration potion) and changes of Ars addons count, converted (+4 per second → +0.8) |
| `bridgePercentBonuses` | `true` | | Only while Ars does not lead: percent modifiers on Ars' max mana count as the same percent on the leading pool. Off: only flat values count |
| `bridgeProgression` | `true` | | Only while Ars does not lead: max mana and regeneration from learned glyphs and the spell book tier (Ars' `glyphmax`, `tierMax`, `glyphRegen`, `tierRegen`) count, converted (50 glyphs and tier 3: +180 max mana and +3.9 per second). Independent of the three switches above. See [Ars Nouveau](Ars-Nouveau#why-the-progress-counts) |
| `applyFamiliarReserve` | `true` | | Only while Ars does not lead: the share of the max mana that Ars familiars reserve is taken from the shared max (as a percent modifier on the leading pool, 15 % → × 0.85). While Ars leads, Ars does it itself |
| `disableOwnRegen` | `true` | | Only while Ars does not lead: Ars' own regeneration is off for players; the leading pool regenerates |
| `spellManaLeech` | `true` | | `runelessrpg:spell_mana_leech` also works on direct hits of Ars spells, see [Spell Mana Leech](Spell-Mana-Leech#which-hits-of-ars-spells-count) |
| `leechZoneGlyphs` | `["ars_nouveau:glyph_linger", "ars_nouveau:glyph_wall", "ars_nouveau:glyph_orbit"]` | list of glyph IDs | Glyphs after which damage counts as a lasting zone or orbit, so Spell Mana Leech does not apply |

Ars has no rule that writes the mana after a respawn, so there is no `ignoreOwnRespawnRule` for Ars.

Turning a `bridge…` switch or `applyFamiliarReserve` off or on changes the max mana at once; RunelessRPG then limits the mana to the new max, as with taking off gear.

## Client: `[display]`

| Option | Default | Values | Effect |
|---|---|---|---|
| `manaDisplay` | `"auto"` | `"auto"`, `"all"`, `"runelessrpg"`, `"irons_spellbooks"`, `"ars_nouveau"` | Which mana bar is shown: the leading mod's, all, or the bar of that mod. If that mod's adapter is off, the leading mod's bar is shown |
| `showRunelessBarOnDebt` | `true` | | Also show RunelessRPG's bar while you are in mana debt (other bars cannot show debt) |
| `displayUnit` | `AUTO` | `AUTO`, `LEADER`, `RUNELESS` | Unit for all displayed mana amounts: the leading mod's or of the one other bar you show (`AUTO`), always the leading mod's (`LEADER`), always RunelessRPG mana (`RUNELESS`) |
| `convertForeignTooltips` | `true` | | Convert mana amounts in tooltips of other mods (Iron's spell costs, spell wheel, Inscription Table, Ars' Rings of Discount and spell book, max mana and regeneration on gear) to the display unit |
| `showForeignBarWithSpellWeapons` | `true` | | Iron's and Ars bars in their "contextual" mode also show while you hold a casting item of another connected mod (a Spell Engine spell weapon, an Iron's or Ars spell book) |
| `forwardInsufficientFlash` | `true` | | Ars' bar flashes red whenever a spell of any mod fails for lack of mana (also Spell Engine and Iron's spells), like it does for Ars spells. Only while Ars is connected |

Details and pictures: [[Display]].

## What the server sends to the clients

NeoForge sends the server config to a client only once, at login. So the bridge sends its own small payload at login, after every config reload and whenever the leader or an adapter changes: the leading pool, `foreignSpellsUseDebt` and for every adapter whether it is connected, its configured `manaFactor` and `applyManaCost`. The client uses them for its own check before a cast and for the displays. The channel is optional: clients without the bridge get nothing and can still join.

## Options of other mods that matter

| Mod, file | Option | Why |
|---|---|---|
| RunelessRPG, `runelessrpg-server.toml` | `baseMaxMana`, `baseManaRegen` | Base pool while RunelessRPG leads; `baseMaxMana` also sets the automatic factors. No effect on the pool while Iron's or Ars leads |
| RunelessRPG, `runelessrpg-server.toml` | `manaMode`, `maxDebtPercent`, `creativeFreeCasting`, `minManaCostPercent` | Debt mode, lower limit of Mana Cost and creative casting, also for Iron's and Ars spells |
| Iron's, `irons_spellbooks-server.toml` `[Misc]` | `manaSpawnPercent`, `manaRegenMultiplier` | Mana after a respawn and regeneration speed while Iron's leads |
| Iron's, `irons_spellbooks-client.toml` | `manaBarDisplay` and the bar position | Iron's own bar (Never / Always / Contextual, anchor and offset) |
| Iron's, spell config | `mana_multiplier` per spell | Iron's own spell costs; the bridge converts whatever Iron's computes |
| Ars, `ars_nouveau-server.toml` | `baseMax`, `baseRegen`, `glyphmax`, `tierMax`, `glyphRegen`, `tierRegen` | Ars' base pool and progress; `baseMax` sets Ars' automatic factor, the progress values count through `bridgeProgression` |
| Ars, `ars_nouveau-client.toml` | `xManaBar`, `yManaBar` | Position of Ars' bar |
| Ars 'n Spells, `ars_n_spells-server.toml` | `enable_mana_unification`, `mana_unification_mode` | Decide whether the chain or both adapters run, see [Other mana bridges](Other-Mana-Bridges) |
