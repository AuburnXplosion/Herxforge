# Herxforge

**Make your own Barony items, monsters, bosses, maps and whole adventures, then press Play.** You draw and click. No coding needed.

Herxforge is an unofficial mod launcher and mod maker for [Barony](https://store.steampowered.com/app/371970/Barony/). It comes with its own changed copy of the game program, so mods can add things the normal game can't. Your Steam game stays as it is.

### [⬇ Download Herxforge](../../releases/latest)

![Drawing a sword on a grid, with a 3D preview next to it](pictures/draw-a-sword.png)

> [!IMPORTANT]
> Herxforge is a fan project. Barony is made by Turning Wheel LLC, who did not make, check or approve Herxforge and don't support it. You need your own copy of Barony on Steam. Use Herxforge at your own risk.

## What you can make

- **Items:** brand-new weapons, armor and jewelry, drawn on a grid that turns into 3D. Give them special abilities, such as setting enemies on fire, coming back when thrown or levitation.
- **Spells, classes and races:** choose their numbers, powers, starting gear and look.
- **Monsters and bosses:** draw and animate a body, then build a boss fight with phases, moves and effects.
- **Maps:** dig rooms, place doors, traps, chests and monsters, walk through in 3D, then play it.
- **Dialogue and quests:** conversations with choices, and quests with goals and rewards.
- **Campaigns:** put your maps, story and final boss together into a game of its own.
- **Shops, loot, sounds, music and looks:** change what the game has or add your own.
- **Scripts:** if you like to code, write your own rules in Lua, JavaScript or TypeScript. Examples help you start.

You can also open a mod you already have and change a copy of it.

| Draw a monster | Make a map |
| --- | --- |
| ![Drawing a goblin's arm, with a preview of its whole body](pictures/draw-a-monster.png) | ![A dungeon seen from above in the map maker](pictures/make-a-map.png) |
| **Give items special abilities** | **Walk through it in 3D** |
| ![Choosing special abilities for an item](pictures/special-abilities.png) | ![Looking around a map in 3D](pictures/walk-in-3d.png) |
| **Write dialogue** | **Write a script** |
| ![A conversation with choices and a preview](pictures/write-dialogue.png) | ![A short script that gives gold on every new floor](pictures/write-a-script.png) |

## Try the demo adventure

Press **Try the demo adventure** to play The Midnight Bakery, a five-floor campaign made with Herxforge. An old baker's sourdough has crowned itself king, and you have to take the cellar back. **Look inside** opens a copy in the makers, so you can see how it's made and change it.

| The bakery cellar | A boss fight |
| --- | --- |
| ![A cellar with tables, ovens and a bread monster](pictures/demo-cellar.png) | ![Baron Burnt filling the room with flames](pictures/demo-boss.png) |

## Play mods made by others

- **Workshop mods:** subscribe on Steam, and they show up in Herxforge. Tick the ones you want.
- **S.A.M mods:** Herxforge 1.6 has the [S.A.M Framework](https://github.com/spider12223/SAM-Framework) 3.20.0 by spider12223 built in, so mods made for it run without installing it. Nine were tried: Catfolk, Playable Baron Herx, Fellowship, Trade Mod, Monster Hunter Class, Runeweaver, Class: Summoner, VanillaPlus and Linked together. Others may need fixes, so please [report](../../issues) problems here first, not to S.A.M's maker.
- **Mod sets and packs:** save a set of mods under a name, or share it as a link.

## What you need

- A 64-bit Windows PC
- Your own Barony on Steam, installed and at **version 5.0.2**
- About 1 GB of free space
- Steam running and signed in when you play

Herxforge contains none of Barony's art, sound, music or maps. It copies them from your own Steam game during setup.

## Set it up

1. Download the newest Herxforge zip from the [latest release](../../releases/latest). Skip the files called "Source code". GitHub adds those by itself.
2. Right-click the zip, choose **Extract All**, and put the folder anywhere outside Steam.
3. Open the folder and double-click **Herxforge.exe**.
4. Press **Set up** and wait a few minutes while it copies the game files.
5. Press **Play**, try the demo, or pick something under **Make your own mod**.

**Already have Herxforge?** Close it, then copy everything from the new folder into your old one and let Windows replace the files. Your mods, saves and settings stay.

**Windows will probably warn you.** It shows "Windows protected your PC" for programs it doesn't know, and Herxforge isn't signed with a paid certificate. If you're happy to run it, choose **More info**, then **Run anyway**. Only download Herxforge from this page.

## Play with friends

Everyone needs their own Barony 5.0.2, the same version of Herxforge, and the same mods ticked in the same order.

1. Everyone starts Steam and opens Herxforge. Press **Play with a friend**. One of you sends the code it shows, and the others paste it to switch to the same mods.
2. Everyone presses **Play**.
3. One player chooses **Play Game**, **New Adventurer**, **Host Online Party** and shares the room code.
4. The others choose **Play Game**, **Lobby Browser**, **Enter Lobby Code**.

A party can have up to 8 players. The host picks the number in the lobby settings. S.A.M mods are made for up to 4. Version 1.6 only plays with 1.6, so everyone needs to update.

You can't play with people on the normal game. Online play worked in tests so please [report](../../issues) how it goes.

## Good to know

- **Saves and achievements:** Herxforge keeps its own saves, and achievements earned in it don't count on Steam.
- **DLC:** you only get the DLC you own on Steam.
- **Barony updates:** Herxforge is made for 5.0.2. If Barony updates, wait for a matching Herxforge before you set it up again.
- **What doesn't work:** uploading to the Workshop, online scoreboards, voice chat, sound effects such as echo, and the bard's instrument music.
- **Sharing:** share the zip or your mods, never your Herxforge folder. After setup it holds Barony's own files.
- **Removing it:** delete the Herxforge folder. Your saves and mods in it go too, so copy out anything you want to keep.

The full guide is in the zip.

## Something went wrong?

[Open an issue](../../issues) and say what you did, what happened and which mods were on. The file `log.txt` in your Herxforge folder often shows the cause. Issues are public, so check the log for your name or folder paths before you attach it.

Please don't ask Barony's makers for help with Herxforge.

## Licenses

Herxforge's game program is a changed version of [Barony's open source code](https://github.com/TurningWheel/Barony), Copyright (c) 2013-2020 Turning Wheel LLC, used under the BSD 2-Clause License. That license and the ones for all other included software are in [THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt). The built-in S.A.M Framework is Copyright (c) 2026 spider12223, used under the MIT License. Its maker has nothing to do with Herxforge. Barony and its name, art and sound belong to their owners.
