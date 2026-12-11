# SweetSweatUp v5.1

Procedural sweat for **GloveUp!** by **doGlarseN**.

Built for GloveUp! 0.3.0 (Steam build of 28 Nov 2026).

## What it does

Boxers sweat with real drops instead of only a shiny skin:

- Drops bead up and grow as the fight goes on, mostly on the forehead, temples, chest, back and shoulders.
- Heavy drops break loose and run down the skin in small jerks, leaving a wet trail and tiny beads behind, and wiping the drops in their path.
- Near maximum sweat the beads merge and more sweat runs off in streams, like a really soaked fighter.
- Drops act like water: they refract the skin under them, reflect the scene and catch a highlight. All sizes are real-world: 1вЂ“6 mm drops.
- Drops always run down with gravity; on skin turned sideways they fade instead of sliding the wrong way.
- Eyes, eyebrows, eyeliner, lips and teeth stay dry.
- The face gets wiped at the end of the break between rounds (also when the break is skipped), then sweat slowly comes back during the round.
- Sweat shows in the knockout replay and in saved match replays.

The amount of sweat follows the game's own sweat level: boxers start the fight dry and get wetter as it goes on.

## Install

See [INSTALL.txt](INSTALL.txt). No UE4SS or other loaders are needed.

## Compatibility

- Works on the vanilla game.
- Works together with BoxerTweaks and the blood mod pack by **dolphszn**: this mod does not replace the boxer blueprint (`Boxer_BP`), so the mods do not overwrite each other.
- **Not compatible** with mods that replace the boxer animation blueprint (`Boxer_ABP`) вЂ” the sweat code lives there. Only one of them can work.
- If another mod already puts its own overlay material on the body or face, sweat will not appear on that mesh.

## Game updates вЂ” important

The mod contains a copy of the boxer animation blueprint from the game version it was built for. After a game update an old version of the mod can bring back old animations or break new ones.

If the game updates and the mod has not been updated yet, **remove the mod** until a new version is out.

## Performance

About 0.15 ms of GPU time per frame for all sweat on both boxers (RX 6750 GRE, 1080p). No hitch when sweat first shows up.

## Credits

Thanks to **dolphszn** вЂ” the blood mod pack inspired this mod, and the idea to wipe the face after the break comes from there too.
