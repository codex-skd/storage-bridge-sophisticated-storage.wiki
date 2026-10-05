# Getting Started

> Applies to Storage Bridge (Sophisticated Storage) 0.0.0-beta.1 for Minecraft 1.21.1 (NeoForge).

## Requirements

| | |
| --- | --- |
| Minecraft | 1.21.1 |
| NeoForge | 21.1.249+ |
| Java | 21 |
| **Sophisticated Storage** (+ Sophisticated Core) | **required** |
| **Apothic Enchanting** | **required** |
| **Apotheosis** + **Placebo** | **required** |

All declared as **hard `required` dependencies** in the mod metadata. The loader will refuse to start
if any is missing.

Sophisticated Storage needs **Sophisticated Core**, which is also a declared dependency.

## Install it

Drop the JAR in `mods/`. No configuration, no config file, no in-game setup.

## The gesture

**Right-click a Sophisticated Storage Controller.**

| | |
| --- | --- |
| **Hand** | main hand |
| **Sneaking** | **do not sneak** |
| **Face** | any — the Sophisticated Storage Controller has **no front face** |

That is the same click Sophisticated Storage already uses to deposit your inventory into the
controller's storages. This mod hooks it and **adds targets**, so:

1. **Books and gems are routed first** to a Library or Gem Case, if a reachable one exists.
2. **Then Sophisticated Storage's own deposit runs** as it always would.

Both happen on one click.

## Reach

A target counts as reachable when it touches any of:

| | Bounded by |
| --- | --- |
| The **Controller** itself | — |
| **Any storage connected to it** | Sophisticated Storage's own `controllerRange` |
| **Any linked block**, such as a **Storage Link** | — |

So a Gem Case at the end of a linked chain, or on a storage the controller has connected, is reachable.

**If a target is not being found**, check that it is actually connected or linked to the controller —
physical adjacency on its own is not enough, and the connection must be within `controllerRange`.

## If nothing happens

In order of likelihood:

1. **Nothing in your inventory matches.** The rules are strict by design — see
   [Transfer Rules](Transfer-Rules).
2. **You were sneaking.**
3. **You clicked something other than the Controller.** The gesture resolves the controller from the
   clicked block.
4. **The target is outside `controllerRange`**, or is neither connected nor linked.
5. **The destination refused the item.** Both the Library and the Gem Case validate and can decline.

## Uninstalling

Remove the JAR. Nothing is stored in saves and no blocks are added, so no world data is affected.

## Status

**Beta** — `0.0.0-beta.1`, the first published version of this bridge. Treat the behaviour as
provisional.