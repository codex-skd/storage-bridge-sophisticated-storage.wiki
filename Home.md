# Storage Bridge (Sophisticated Storage)

Move books and gems from a Sophisticated Storage controller into an Apothic Library or an Apotheosis Gem Case — with one right-click, no hoppers, no pipes.

Source: <https://github.com/codex-skd/storage-bridge-sophisticated-storage>
Issues: <https://github.com/codex-skd/storage-bridge-sophisticated-storage/issues>

## Versions

| Minecraft | Loader | Version |
| --- | --- | --- |
| 1.21.1 | NeoForge 21.1.249+ | 0.0.0-beta.1 |

Java 21.

## At a glance

| | |
| --- | --- |
| Required mods | **five — all hard dependencies** |
| Bridges | **two** |
| Hoppers, pipes | **none** |
| Blocks or items added | **none** |
| Mixins into other mods | **none** |

## Only two bridges, and that is deliberate

Its two siblings — [Storage Drawers](https://github.com/codex-skd/storage-bridge-storage-drawers) and
[Functional Storage](https://github.com/codex-skd/storage-bridge-functional-storage) — each have
**three**.

This one has **two**, because **the controller already *is* Sophisticated Storage**. Depositing into a
Sophisticated Storage chest is what Sophisticated Storage does on that very click, so a bridge to one
would be duplicating the mod's own behaviour. There is nothing left for it to add.

## One gesture does it

**Right-click a Sophisticated Storage Controller.** Main hand, not sneaking, any face.

**Books and gems are routed first**, then Sophisticated Storage performs its own deposit.

## Reach

A target is reachable when it touches:

- the **Controller** itself, **or**
- **any storage connected to it**, bounded by Sophisticated Storage's own `controllerRange`, **or**
- **any linked block**, such as a **Storage Link**.

## Where to start

- [Getting Started](Getting-Started) — install, the gesture, and reach.
- [The Two Bridges](The-Two-Bridges) — what each destination accepts.
- [Transfer Rules](Transfer-Rules) — the asymmetry, and the routing order.
- [Compatibility](Compatibility) — dependencies and the sibling mods.
- [Credits and License](Credits-and-License).

---

Storage Bridge (Sophisticated Storage) is by Stalking Dragons, released under All Rights Reserved. Not affiliated with or endorsed by Sophisticated Storage, Sophisticated Core, Apothic-Enchanting or Apotheosis.
