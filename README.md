# SweetSweatUp v5.3.1

Procedural sweat for **GloveUp!** Boxers sweat with real drops instead of only a shiny skin.

Built for GloveUp! 0.3.0 (Steam build of 17 Dec 2026). What changed between versions: [CHANGELOG.md](CHANGELOG.md).

**[Download the latest version](https://github.com/Ollones741/SweetSweatUp/releases/latest)**

## Pick your sweat level

There is one archive with three folders. Install the files from **only one** of them:

| Folder | What you get |
|---|---|
| **Regular** | Boxers start the fight dry and get wetter as it goes on. The recommended look. |
| **More** | Wet sooner, more running drops, shinier skin, and the whole body sweats. |
| **Waterfall** | Soaked from the first round: streams all over the body and glossy wet skin. |

## Install

1. Open `...\steamapps\common\GloveUp!\GloveUp\Content\Paks\` and create a folder named `~mods` if you don't have one.
2. Copy the three files from the folder you picked into `~mods`: `SweatDrops_P.pak`, `SweatDrops_P.ucas` and `SweatDrops_P.utoc`.

To switch levels, replace them with the files from another folder. To uninstall, delete the three files. No UE4SS or other loaders are needed.

## What it does

- Drops bead up and grow during the fight, mostly on the forehead, temples, chest, back and shoulders.
- Heavy drops break loose and run down the skin, leaving a wet trail and wiping the drops in their path.
- Near maximum sweat the drops merge and run off in streams.
- Drops act like water: they refract the skin under them, reflect the scene and catch the light.
- Sweat reads from the normal fight camera too, and the skin gets a wet sheen that grows with the amount of sweat.
- Eyes, eyebrows, eyeliner, lips and teeth stay dry.
- The face gets wiped at the end of the break between rounds, then sweat slowly comes back.
- Sweat shows in the knockout replay and in saved match replays.

## Not seeing any sweat?

- Look during a fight: there is no sweat in the menus.
- With Regular, give it some time. The amount of sweat follows the game's own sweat level, so keep **Sweat** turned on in the game's Settings.
- Check that all three files are in `~mods` and are named exactly as above.

## Compatibility

- Works on the vanilla game and together with the blood mod pack.
- Mods that change boxer animations may conflict with it — only one of them will work.
- Works in both DirectX 12 and DirectX 11 modes.

## Game updates — important

The mod is made for one game version. After a game update, **remove the mod** until a new version is out — an old version can break new animations.

## Performance

About 0.15 ms of GPU time per frame for all sweat on both boxers (RX 6750 GRE, 1080p). No hitch when sweat first shows up.

## Credits

Thanks to **dolphszn** — the blood mod pack inspired this mod.
