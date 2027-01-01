# SweetSweatUp v5.6

Procedural sweat for **GloveUp!** Boxers sweat with real drops instead of only a shiny skin.

Built for GloveUp! 0.3.0 (25 Dec 2026 update, game build GU-CB5C4AFD7CBC3470A70A0A67). What changed between versions: [CHANGELOG.md](CHANGELOG.md).

**[Download the latest version](https://github.com/Ollones741/SweetSweatUp/releases/latest)**

## Pick your sweat level

You switch levels in the game itself, in **Main Menu > MODS**:

| Enabled in the MODS menu | What you get |
|---|---|
| **Main** | Boxers start the fight dry and get wetter as it goes on. Clothes soak through by the later rounds. The recommended look. |
| **Main + More** | Wet sooner, more running drops, shinier skin, and the whole body sweats. Clothes get wet earlier. |
| **Main + Waterfall** | Soaked from the first round: streams all over the body, glossy wet skin and wet clothes. |

**Keep Main enabled.** It is the mod itself. More and Waterfall only change its settings and do nothing without it. If both are enabled, you get Waterfall.

### Saliva (optional)

Want spit too? Enable **SweetSweatUp: Saliva** in the same menu. It works with any sweat level and is off by default.

- A solid shot to the head makes spit fly out of the mouth, and some of it keeps hanging from the lip for a few seconds.
- A boxer whose head health is low starts to drool: a drop grows on the lip, stretches into a thread and falls.

## Install

1. Close the game. If you have an older version, delete its files first: everything that starts with `SweatDrops_` in `GloveUp\Content\Paks\~mods` and in `GloveUp\DisabledMods\Content\Paks\~mods`.
2. Unzip the archive and copy the `GloveUp` folder from it into the game's folder, `...\steamapps\common\GloveUp!\`. It already has a folder with this name, so agree to merge them. No game files are replaced.
3. Start the game and open **Main Menu > MODS**. You should see `SweetSweatUp: Main` enabled, and `SweetSweatUp: More`, `SweetSweatUp: Waterfall` and `SweetSweatUp: Saliva` disabled.

To change the level or turn saliva on, enable or disable the add-ons in that menu and restart the game.

To uninstall, close the game and delete all `SweatDrops_` files from both folders in step 1. No UE4SS or other loaders are needed.

## What it does

- Drops bead up and grow during the fight, mostly on the forehead, temples, chest, back and shoulders.
- Heavy drops break loose and run down the skin, leaving a wet trail and wiping the drops in their path.
- Near maximum sweat the drops merge and run off in streams.
- Drops act like water: they refract the skin under them, reflect the scene and catch the light. Their shading follows the light on the body.
- Sweat reads from the normal fight camera too, and the skin gets a wet sheen that grows with the amount of sweat.
- Clothes get wet: dark patches spread from the neckline, armpits, back and waistband. Every boxer gets a different pattern in every fight.
- Beaten boxers shed tears: they run down the cheeks after heavy head shots and when head health gets low.
- Eyes, eyebrows, eyeliner, lips and teeth get no sweat drops.
- The face gets wiped at the end of the break between rounds, then sweat slowly comes back.
- Sweat shows in the knockout replay and in saved match replays. Saliva from the add-on does not show in replays.

## Not seeing any sweat?

- Look during a fight: there is no sweat in the menus.
- With only Main enabled, give it some time. The amount of sweat follows the game's own sweat level, so keep **Sweat** turned on in the game's Settings.
- Check that `SweetSweatUp: Main` is enabled in **Main Menu > MODS**.
- Not in the list? Then the files are in the wrong place: `SweatDrops_P.pak` should be in `GloveUp\Content\Paks\~mods`.
- Skin gets wet but clothes stay dry? Another mod is probably replacing the same file with an older copy of this sweat. Try disabling your other mods one by one.

## Compatibility

- Works on the vanilla game and together with the blood mod pack, as long as both are made for the same game build.
- Mods that change boxer animations may conflict with it — only one of them will work.
- Works in both DirectX 12 and DirectX 11 modes.

## Game updates — important

The mod is made for one game version. After a game update, **remove the mod** or disable Main in the MODS menu until a new version is out — an old version can break new animations. The game's MODS menu shows when the mod is outdated.

## Performance

In v5.4 the sweat on both boxers took about 0.15 ms of GPU time per frame (RX 6750 GRE, 1080p). Since v5.5 it also draws wet clothes and more detailed drops, so it costs somewhat more. No hitch when sweat first shows up.

## Credits

Thanks to **dolphszn** — the blood mod pack inspired this mod.
