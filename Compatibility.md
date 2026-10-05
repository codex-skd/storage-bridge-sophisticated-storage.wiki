# Compatibility

> Applies to Storage Bridge (Sophisticated Storage) 0.0.0-beta.1 for Minecraft 1.21.1 (NeoForge).

## Loaders

| Loader | Minecraft | Supported |
| --- | --- | --- |
| NeoForge | 1.21.1 | Yes — 21.1.249+ |
| Fabric | any | **No** |
| Forge | any | **No** |

Java 21.

## Dependencies — five required

Every dependency is **hard `required`**, ordered `AFTER` the ones it needs:

| Mod | Companion |
| --- | --- |
| Sophisticated Storage | **Sophisticated Core** |
| Sophisticated Core | — |
| Apothic Enchanting | — |
| Apotheosis | — |
| Placebo | — |

**The loader will refuse to start if any is missing.** There is no graceful degradation: with two
bridges, both targets have to be able to answer.

## How it talks to the other mods

Through each mod's **public item-handling capability** — the standard `IItemHandler` capability
NeoForge exposes. **No mixins into any of them**, no core mods, no custom protocol.

The practical consequence: the mod depends on those capabilities staying public and stable, rather than
on any mod's internals.

## Reach, and what bounds it

A target is reachable when it touches the controller, any storage **connected** to it, or any **linked**
block such as a Storage Link.

**The connected-storage reach is bounded by Sophisticated Storage's own `controllerRange`.** That is the
host mod's setting, not this one — so if targets are not being found, check the controller's range before
suspecting this mod.

## What it does not do

- **No hoppers or pipes.** That is the point.
- **No Sophisticated Storage bridge** — deliberately. The host mod already deposits into its own chests on
  that click, so a third bridge would duplicate it.
- **No items or blocks added.** Nothing in creative, nothing craftable.
- **No world data stored.**
- **No withdrawal.** Both bridges move items *into* a destination.
- **It does not replace Sophisticated Storage's deposit**, which still runs after the routing.

## Sibling mods

Two independent mods share this design:

| Mod | Bridges from | Bridges to |
| --- | --- | --- |
| **Storage Bridge (Storage Drawers)** | Storage Drawers Controller | 3 |
| **Storage Bridge (Functional Storage)** | Functional Storage Controller | 3 |
| **Storage Bridge (Sophisticated Storage)** — this one | Sophisticated Storage Controller | 2 |

They are siblings, not forks of each other. **Install the one matching the storage mod you actually
run** — or more than one, if you run more than one storage mod.

## Status

**Beta** (`0.0.0-beta.1`). Behaviour is provisional.

## Uninstalling

Remove the JAR. Nothing in saves, no blocks added.
