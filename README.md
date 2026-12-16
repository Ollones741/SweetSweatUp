# SweetSweatUp v5.2.1-test-build

Procedural sweat for **GloveUp!**

Built for the GloveUp! **test** branch (Steam: GloveUp! → Properties → Betas → `test`; the game still shows version 0.3.0).

> **This build is only for the test branch.** On the regular branch use SweetSweatUp v5.1 from the `main` branch of this repository. The mod carries a copy of the boxer animation blueprint, so a build for the other branch breaks new animations (hook charging) and boxers may T-pose.

## What it does

Boxers sweat with real drops instead of only a shiny skin:

- Drops bead up and grow as the fight goes on, mostly on the forehead, temples, chest, back and shoulders.
- Heavy drops break loose and run down the skin in small jerks, leaving a wet trail and tiny beads behind, and wiping the drops in their path.
- Near maximum sweat the beads merge and more sweat runs off in streams, like a really soaked fighter.
- Drops act like water: they refract the skin under them, reflect the scene and catch a highlight. All sizes are real-world: 1–6 mm drops.
- Drops always run down with gravity; on skin turned sideways they fade instead of sliding the wrong way.
- Eyes, eyebrows, eyeliner, lips and teeth stay dry.
- The face gets wiped at the end of the break between rounds (also when the break is skipped), then sweat slowly comes back during the round.
- Sweat shows in the knockout replay and in saved match replays.

The amount of sweat follows the game's own sweat level: boxers start the fight dry and get wetter as it goes on.

## SweetSweatUp - MORE Sweat

Want soaked fighters? Get the **SweetSweatUp - MORE Sweat** archive. It has three folders: **Regular** (the usual mod) and two stronger levels:

- **More** — boxers get wet sooner and hit full sweat faster, with about twice as many drops. More of them run down, and the whole body sweats, not only the sweatiest spots.
- **Waterfall** — boxers are soaked from the first round, with dense drops and streams all over the body.

Install the files from **only one** folder. They use the same file names, so to switch levels just replace them with the files from another folder.

## Install

See [INSTALL.txt](INSTALL.txt). No UE4SS or other loaders are needed.

## Compatibility

- Works on the vanilla test branch. Other mods built for the regular branch (including the blood mod pack) replace the new boxer logic or animations and may break the test branch features.
- Mods that change boxer animations may conflict with it — only one of them will work.

## Game updates — important

The mod is made for one game version. After a game update, **remove the mod** until a new version is out — an old version can break new animations.

## Performance

About 0.15 ms of GPU time per frame for all sweat on both boxers (RX 6750 GRE, 1080p). No hitch when sweat first shows up.

## Credits

Thanks to **dolphszn** — the blood mod pack inspired this mod.
