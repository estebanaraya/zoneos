<img src="img/zos-logo.png" width="1280" alt="zoneOS">

# zoneOS

**HUD, UI and PDA overhaul for S.T.A.L.K.E.R. G.A.M.M.A.** 0.5.3.1-alpha, a public alpha for testing.

<img src="img/zos-startup-anim.gif" width="1280" alt="The zoneOS start animation">

Your HUD and interfaces evolve as you upgrade your PDA, giving a fresh experience as you progress. If you want to keep a
specific look, you can always go into the settings and customize it exactly the way you want it.

**[Download](https://github.com/estebanaraya/zoneos/releases)** · **[Guide](https://estebanaraya.github.io/zoneos/)** ([PDF](zoneOS_Guide_0.5.2-alpha.pdf)) ·
**[Manual at a glance](zoneOS_Manual_0.5.2-alpha.pdf)** · **[Bugs and ideas](https://github.com/estebanaraya/zoneos/issues)**

![Unique themes per faction: Promin on the four PDAs, then Clear Sky and Duty](img/zos-themes-pda.jpg)

![The four HUD looks](img/zos-hud-tiers.jpg)

## Gallery

| | |
| --- | --- |
| ![The Gen 3 HUD](img/zos-gen3-low.jpg) The Gen 3 HUD | ![Loot on Gen 3 glass](img/zos-inv-gen3.jpg) Loot on Gen 3 glass |
| ![Home on the OLED screen](img/zos-scr-oled.jpg) Home on the Milspec's OLED screen | ![Home on the Phosphor screen](img/zos-scr-green.jpg) Home on PDA 1's Phosphor screen |
| ![Themes on the HUD](img/zos-themes-hud.jpg) Themes on the HUD | ![Home on the E-paper screen](img/zos-scr-paper-black.jpg) Home on the KilTrak's E-paper screen |
| ![Loot on Gen 4 glass](img/zos-inv-gen4.jpg) Loot on Gen 4 glass | ![Trade, ROMEO theme](img/zos-trade-romeo.jpg) Trade under the ROMEO theme |
| ![Battle belt and rig](img/zos-inv-band.jpg) Battle belt, Ready supplies and a chest rig | ![Magazines](img/zos-inv-mags.jpg) Magazines show their rounds and ammo type |
| ![Magazine card](img/zos-inv-mag-card.jpg) The magazine card | ![Crafting](img/zos-craft.jpg) The crafting menu |
| ![Upgrade tree](img/zos-craft-upgrade.jpg) The upgrade tree | ![The start animation in game](img/zos-startups.jpg) The start animation in its four looks |

## Features

- Completely revamped UI and UX for the base G.A.M.M.A. and ROMEO experience
- Dozens of quality-of-life improvements across the board, including search in your stash, patches as attachments, and more
- Unique themes per faction
- Built-in support for rigs, battle belts, and magazines
- Four generations that follow your PDA: Phosphor, E-paper, Colour e-paper and OLED screens, each with its own HUD look and
  inventory glass
- Every PDA page redrawn: Home, Map, Tasks, Messages, Relations, Guide, Statistics and Radio, plus zoneOS Settings
- Our own map marks: hostiles are diamonds, allies are circles, neutrals are squares
- A HUD in place of the game's own, on its own switch, with a HUD editor to drag, scale and fade each cluster
- Inventory, trade and loot as see-through glass over the game
- One crafting grid for every workshop mode
- Every setting in zoneOS Settings, MCM and the HUD editor

The guide shows every look and every function.

## Requirements

zoneOS is a UI framework for S.T.A.L.K.E.R. G.A.M.M.A., tested on installer version 920. It requires the DX11 renderer. DX9 and DX10 are not supported.

These are the versions we tested and the minimum we support. Update each mod to the latest version.

- **Required:** [Modded Exes 2026.12.21](https://github.com/themrdemonized/xray-monolith/releases) and [Wearable Devices 0.10.3](https://github.com/sulikz/st-wearable-devices/releases). G.A.M.M.A. ships older exes, so update Modded Exes and install Wearable Devices separately.
- **Optional, tested with:** [Screen Space Shaders 24 Hotfix 2](https://www.moddb.com/mods/stalker-anomaly/addons/screen-space-shaders) and [Atmospherics 2.69 Hotfix 1 for Screen Space Shaders 24](https://www.moddb.com/mods/stalker-anomaly/addons/hippos-shaders-and-atmospherics). With Modded Exes 2026.12.21, both need their grass instancing installer option.

If you use Glossy Puddles, update it to v3.2 when you update Atmospherics.

ROMEO players: run the latest ROMEO pack, and update anything in it that is older than the minimum.

Bug reports on [GitHub issues](https://github.com/estebanaraya/zoneos/issues) are supported on these versions or newer.

## Install

1. Install the zip with MO2. In MO2 Quick Install, name the mod `Z_PDA_Redesign` to match these instructions.
2. Place it low in the load order, below G.A.M.M.A.'s UI mods. The folder is `Z_PDA_Redesign`.
3. Start the game. Existing saves load. Settings live in zoneOS Settings (the gear at the foot of the PDA's rail), in MCM, and in the HUD editor.

zoneOS draws the map in the look of your PDA's screen.

You can turn zoneOS off and keep playing your save. Your items, tasks and money stay. If you saved with your sidearm drawn, the pistol stays in the knife slot and the knife is in your backpack. Make a save before you turn it off.

## Known issues

This is an alpha: expect rough edges. The guide and the zip's README list the known issues; tell us what you find in
the [issues](https://github.com/estebanaraya/zoneos/issues).

## License

You are welcome to reuse zoneOS code and design tokens under the [MIT license](LICENSE), with third-party assets subject to their own terms in [THIRD_PARTY.md](THIRD_PARTY.md). Please link to the [releases page](https://github.com/estebanaraya/zoneos/releases) instead of reuploading the archives.

## Credits

This is an alpha and the credits are still being completed. If your work is missing or credited wrongly, tell us in the
issues.

- **Wearable Devices:** Sulik, Jeremussy, Wiarubane. Used with their permission (2026-10-16): the CRT pattern, the stat
  rule `get_state` and the BIO body silhouette. Everything else of Wearable Devices is read at run time, not copied.
- **S.T.A.L.K.E.R. Anomaly:** the Anomaly team, on GSC Game World's engine and assets.
- **G.A.M.M.A.:** Grokitach and the G.A.M.M.A. team. MCM, SortingPlus and Encyclopedia Messages Restored: RavenAscendant.
- **Modded Exes:** demonized and contributors (shader scaffold, map widget, DLTX, DXML).
- **Fonts:** JetBrains Mono and IBM Plex Sans (SIL OFL 1.1).
- **Icons:** line icons picked one by one from Lucide 0.400.0 (ISC), Tabler Icons 3.19.0 (MIT), Phosphor Icons 2.1.1 (MIT)
  and Iconoir 7.9.0 (MIT); pixel icons from the HackerNoon Pixel Icon Library 1.1.0 (CC BY 4.0), Pixelarticons 2.4.2 (MIT)
  and Pixicons 1.0.39 (MIT). The other icons are drawn for this project.

Every mod zoneOS works with, the licences and the provenance: the guide, and `CREDITS.md` and `licenses/` in the zip.

Thanks also to LostInPlace, Godemis, Leekos, Bling and everyone who has given feedback and support.

This project was built with Claude.
