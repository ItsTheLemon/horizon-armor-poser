# Armor Poser for Horizon

Pose armor stands from a screen: arms, legs, rotation, size, presets and more.

This is an unofficial port of the Fabric mod **[Armor Poser](https://modrinth.com/mod/armor-poser)** by **Mrbysco** to [Horizon](https://playhorizon.dev), the Rust rewrite of Minecraft: Java Edition. The idea, the design and the original code are theirs. They don't make, endorse or support this port, so please report problems with it [here](https://github.com/ItsTheLemon/horizon-armor-poser/issues) and not to them.

| The original mod | |
| --- | --- |
| Download (Fabric) | <https://modrinth.com/mod/armor-poser> |
| Source code | <https://github.com/Mrbysco/Armor-Poser> |

![The pose screen](screenshots/screen.jpg)

## What it does

- **Pose every part** of an armor stand by typing or scrolling angles for the head, body, arms and legs.
- **Switches** for arms, base plate, gravity, size, visibility and name.
- **Preset poses**, plus your own saved ones. Copy and paste poses between stands.
- **Move and align** stands with small steps, and swap what they hold.
- **Edit groups** of stands together, and find invisible ones nearby.

## How to use it

Sneak and use an armor stand with an empty hand.

## Good to know

- In multiplayer the server decides if stands can be edited: it needs the mod as well.
- The pose list can't be moved through with the arrow keys.

## Install

You need **Horizon Nightly 2026-12-24 (`ee172b7`) for Minecraft 26.4.1**. The mod hooks into the game's own code, so each release works on the exact Horizon build it names.

1. Download `armorposer-16.0.2-horizon.1.hmod` from the [latest release](https://github.com/ItsTheLemon/horizon-armor-poser/releases/latest).
2. Put it in the `horizon-native-mods` folder of your instance and turn it on in the Horizon launcher.
3. Start the game. The launcher builds the mod and asks you to allow native code. Native mods run with your user rights, so only allow ones you trust. All the source is here to read.

To build it from this folder: `horizon-launcher native-build path/to/horizon-armor-poser`

## Credits and licence

- **Armor Poser** by Mrbysco, MIT. 
- **Puzzles Lib and Forge Config API Port** by Fuzss ([MPL-2.0](https://github.com/Fuzss/puzzleslib)), ported along with it.
- **Cloth Config** by shedaniel ([LGPL-3.0](https://github.com/shedaniel/cloth-config)), ported along with it.
- Horizon port by [ItsTheLemon](https://github.com/ItsTheLemon), written with the help of AI (Claude).

This port is released under **MIT**, the original's licence: [LICENSE](LICENSE). Bundled libraries keep their own: [LICENSE-cloth](LICENSE-cloth), [LICENSE-configscreen](LICENSE-configscreen), [LICENSE-forge.md](LICENSE-forge.md), [LICENSE-night-config.md](LICENSE-night-config.md). The icon is cut from a screenshot of this port and isn't the original's logo.

Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.
