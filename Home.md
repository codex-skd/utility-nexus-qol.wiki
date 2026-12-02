# Utility Nexus QoL

Two optional, low-footprint, player-facing tweaks: a beacon beam over your Waystones, and a way to pick between conflicting recipes.

Neither is essential and neither adds content. Install this because you want one of these two things,
not because your pack needs another library.

Source: <https://github.com/codex-skd/utility-nexus-qol>
Issues: <https://github.com/codex-skd/utility-nexus-qol/issues>

## Versions

| Minecraft | Loader | Version | Java |
| --- | --- | --- | --- |
| 26.1.2 | NeoForge 26.1.2.78 | 0.0.0-beta.1 | 25 |
| 1.21.1 | NeoForge 21.1.259 | 1.1.4 | 21 |

## At a glance

| | |
| --- | --- |
| Required mods | **none** |
| Features | **2** |
| Blocks or items added | **none** |
| Commands | **none** |
| Optional integrations | Waystones, Polymorph, Tom's Storage |

## The two features

### Waystone Beam — client-side

A vanilla-style **beacon beam of light rising out of every Waystones block in view**, so your bases
and travel hubs are visible from a distance. Colour and height are configurable.

**Requires Waystones**, and it is gated twice — by the config flag *and* by a runtime `ModList` check.
Without Waystones it registers nothing and does not crash. See [Waystone Beam](Waystone-Beam).

### Recipe Conflict Selector — server and client

When two or more crafting recipes produce **different results from the same grid contents** — common
in a modded pack — a small **swap-arrows button** appears above the result slot in the crafting table
and in the 2×2 inventory grid. Click it, pick from a panel of results, done.

Enabled by default. See [Recipe Selector](Recipe-Selector).

## Why this mod exists separately

It is deliberately a home for **optional player-facing enhancements that do not fit** the
server-operations focus of *Utility Nexus Admin* or the crash-patching focus of *Utility Nexus Fixes*.

That framing matters: it tells you what to expect. This is a small, focused mod, not a general-purpose
utility grab-bag, and it is not a dependency of anything else in the family.

## Where to start

- [Getting Started](Getting-Started) — install, and what each feature needs.
- [Recipe Selector](Recipe-Selector) — the conflict problem and how the picker works.
- [Waystone Beam](Waystone-Beam) — the visual feature and its gating.
- [Configuration](Configuration] — the two config files and every option.
- [Compatibility](Compatibility) — the three integrations, and the version quirk.
- [Credits and License](Credits-and-License).

---

Utility Nexus QoL is by Stalking Dragons, released under the MIT License. Waystones, Polymorph and Tom's Storage retain full credit for their own work. Not affiliated with or endorsed by them.
