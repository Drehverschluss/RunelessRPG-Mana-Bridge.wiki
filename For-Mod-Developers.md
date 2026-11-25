# For mod developers

The bridge is built so that more mana mods can be added without changing its core. Every mana mod is an **adapter** with the same interface. The core never touches a class of another mod; it talks to adapters and to RunelessRPG's public API only.

> **Experimental.** The interface below is marked `@ApiStatus.Experimental` and may still change before version 1.0. In this version the list of adapters is fixed inside the bridge; there is no way yet to register an adapter from another mod. If you would like to connect your mana mod, please open a [feature request](https://github.com/Drehverschluss/RunelessRPG-Mana-Bridge/issues/new/choose).

The shared pool itself runs through RunelessRPG's API for other mana systems (replaceable `ManaStorage`, debt account, `canAfford` / `spend` for other spells, `getManaBonus`, Spell Mana Leech predicates, display factor). It is documented in the [RunelessRPG wiki → API and events → Other mana systems](https://github.com/Drehverschluss/RunelessRPG/wiki/API-and-Events#other-mana-systems). A mod can also use that API directly, without this bridge.

## The interface `ManaAdapter`

Package `com.drehverschluss.runelessrpg_bridge.api`. All amounts are in the adapter's own mana units; the core converts them with the factor "1 own mana = factor RunelessRPG mana".

| Method | Default | Purpose |
|---|---|---|
| `String modId()` | – | Mod ID of the mana mod; also the name of its config section |
| `String displayName()` | `modId()` | Name for config comments, logs and the status command |
| `double baseMaxMana(Player)` | – | Base max mana in own units (Iron's: 100, Ars: its `baseMax`, 100); the automatic factor is RunelessRPG's base ÷ this value |
| `void defineConfig(ModConfigSpec.Builder)` | nothing | Own options in its section; the core adds `enabled`, `manaFactor`, `applyManaCost` and the three `bridge…` switches first |
| `void defineClientConfig(ModConfigSpec.Builder)` | nothing | Own client options in `[display]` of the client config, created for every known adapter (Ars: `forwardInsufficientFlash`) |
| `void init(IEventBus, AdapterStatus)` | nothing | Register listeners (mod construction) |
| `void initClient(IEventBus, AdapterStatus)` | nothing | Client part, during client setup |
| `List<String> requiredClasses()` | empty | Classes the self test needs |
| `String mixinConfig()` | `null` | The adapter's mixin config; the self test checks that every mixin was applied and every injector found its target |
| `List<ResourceLocation> hudLayers()` | empty | HUD layers of the mod's mana bar, for `manaDisplay` |
| `boolean isCastingItem(ItemStack)` | `false` | Casting items of the mod, for the "contextual" visibility of other bars |
| `List<ConflictCheck> conflicts()` | empty | Other bridges at the same pool, each with a check whether its mana function is on |
| `boolean canLead()` | `false` | Whether the mod can lead the pool (`manaSystem`) |
| `ManaStorage createStorage()` | `null` | The storage for RunelessRPG's API while the mod leads |
| `BridgeBonus readBonus(Player)` | none | The mod's own bonuses above its base values, by operation, without the bridge's own modifiers; the core filters them with the three `bridge…` switches |
| `BridgeBonus readExtraBonus(Player)` | none | Bonuses with switches of the adapter itself, not filtered by the core (Ars: progress with `bridgeProgression`, the familiars' reserve with `applyFamiliarReserve`) |
| `void applyBonus(Player, BridgeBonus)` | nothing | The other mods' bonuses while this mod leads; `BridgeBonus.NONE` removes them |

`AdapterStatus` tells the hooks at any time whether the adapter is connected (`isConnected`), leads (`isLeading`) or follows (`isActive`), on both sides (on a client as the server sent it). `BridgeBonus` is a record with flat, base-percent and total values for max mana and regeneration and a `reserve` (the bound share of the max mana, 0 … 1; the old constructor with six values stays). The leading mod gets the reserve as its own modifier `runelessrpg_bridge:bridge_max_reserve` (× (1 − reserve) on the total). `ConflictCheck` is a record of another bridge's mod ID, a check whether its mana function is on (`isActive`) and a check whether it works in a chain with this adapter (`chained`; then the adapter stays on; the constructor with two values and `ConflictCheck.always(modId)` stay).

### Added for Ars

Ars as the second adapter needed four additions to the interface: `readExtraBonus`, `defineClientConfig`, the field `BridgeBonus.reserve` and the field `ConflictCheck.chained`. All four have defaults (or the old constructors), so an adapter that does not need them does not have to know them.

## How an adapter is built

Every adapter has two parts:

- **The description** (`IronsAdapter` for Iron's, `ArsAdapter` for Ars): mod ID, config section, other bridges, bar layers. It uses **no class of the mod** and is created for every known mod, also while the mod is missing, so its config section stays in the file.
- **The hooks**: mixins, listeners, the storage, everything with classes of the mod. They are only reached from methods the core calls while the mod is loaded.

Further rules both adapters follow:

- An own package `adapter/<modid>/` and an own mixin config, listed in the mod file with `requiredMods = ["<modid>"]`, so Mixin does not even load it without the mod. A mixin plugin applies the mixins only while the mod is loaded.
- Only `@Inject`, `@WrapOperation` and `@ModifyReturnValue`, every injector with `require = 0`. No `@Overwrite`, no `@Redirect`.
- **Self test**: if a required class is missing or a mixin was not applied, only this adapter turns off, with exactly one warning; the game always starts.
- Only real players: no mobs, no fake players.
- Every hook checks the `AdapterStatus` first; "follows" hooks (redirect the mod's own mana, own regeneration and respawn rule off) and "connected" hooks (costs, leech, displays) are separate, because the state can change at runtime.
- Costs of the mod's spells go through the core (`Pool`): effective cost with Mana Cost, the same check on client and server, payment through `RunelessApi.spend` with the debt rules.

The sources of both adapters are complete examples:

- [`adapter/irons_spellbooks`](https://github.com/Drehverschluss/RunelessRPG-Mana-Bridge/tree/main/src/main/java/com/drehverschluss/runelessrpg_bridge/adapter/irons_spellbooks): a mod with a mana field (`MagicData`), cost hooks in the spell base class, a percent regeneration attribute and entity tags for leech.
- [`adapter/ars_nouveau`](https://github.com/Drehverschluss/RunelessRPG-Mana-Bridge/tree/main/src/main/java/com/drehverschluss/runelessrpg_bridge/adapter/ars_nouveau): a mod with a mana capability, costs checked and paid at the caster, attributes with the base value 0 and one collecting modifier, progress and a reserve through `readExtraBonus`, changes of addons in calculation events, leech by the glyphs of the spell and a client option of its own.

Adding a mod to the core takes one line in `core/Adapters`; everything else lives in the adapter's own package.
