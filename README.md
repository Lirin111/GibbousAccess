# Gibbous Access

An accessibility mod that makes Gibbous - A Cthulhu Adventure (Steam, Windows) fully playable for blind players. Everything the game shows is spoken through your screen reader, and you play the whole game from the keyboard.

Mod developer: Lirin's Workshop.

## Download

Get the newest GibbousAccess zip (for example GibbousAccess-1.0.2.zip) from the Releases page of this repository. It contains:

- GibbousAccessSetup.exe, the installer. It speaks your Windows language (you can change it at the top), finds the game in your Steam libraries by itself, installs the mod and can remove it again. It only adds files to the game folder (version.dll and the A11y folder); the game's own files and your saves are never changed.
- Gibbous accessibility readme.html, the full manual with every key, in all 14 languages of the game. Choose the language at the top of the page.

Close the game, run the installer, choose Install, then start the game from Steam as usual. If the game's own configuration window appears, press Enter to start. You will hear "Gibbous accessibility loaded" in the game's language.

## What the mod does

- Speaks every line of dialogue with the speaker's name, the narration, chapter titles, radio programmes and the end credits.
- Speaks the title screen and every menu: options as "Name: value", the language picker, the cutscene gallery, save and load slots, the help page and the quit question.
- Full keyboard play: Left and Right arrows move between the things, people and exits in a location, said with their direction from your character ("left", "back", "here"); Up and Down choose the action (Look at, Use, Talk to, Pick up and the rest); Enter does it through the game's own actions. Exits are named by where they lead.
- Inventory: look at items, use them on things and people, combine two items, all from the keyboard. Items gained and lost are announced.
- Conversations: every choice with its number, Enter says it.
- Don's diary (the game's task notebook) page by page, with new and finished tasks announced; letters, case files, the butcher's diary and other documents line by line.
- Every puzzle screen works from the keyboard and says its state in words: the file cabinet, the pentagram bookcase, the Inner Sanctum letter and triangle locks, the Heads-R-Us heads, the Shoggoth pit cage, the planetarium, Olmstein's pod, the world map and sign, the R'lyeh islands and transformations. The mod never gives solutions.
- Says the name of each location when you enter it; D describes the location, Shift+D the selected character.
- F8 turns reading of the game's voiced lines (dialogue, video subtitles, radio) on and off, for players who follow the English voices. The game itself has no such key (its F1 to F4, F6 and F7 are hidden cheat keys, F5 and F9 quick save and load, so the mod uses F8). The setting is remembered, and R still repeats the last line.
- Audio descriptions of all videos (intro, cutscenes, ending, credits) and of the game's own animated scenes, spoken in the pauses between the game's lines.
- Follows the game's language and changes with it at once: English, French, Italian, German, Spanish, Simplified Chinese, Japanese, Korean, Russian, Romanian, Hungarian, Arabic, Polish and Portuguese (Brazil).

## Requirements

- Gibbous - A Cthulhu Adventure from Steam, on 64-bit Windows 10 or 11.
- A screen reader such as NVDA or JAWS. Without one, the mod speaks with the Windows voice (SAPI).

## Recommended settings

In the game's Options turn on Subtitles and Movie subtitles. The mod reads the lines of videos only when the game shows their subtitles.

## Problems and suggestions

Open an issue in this repository and describe what you were doing. The mod writes everything it spoke and every key you pressed to A11y\a11y.log in the game folder; attaching it helps a lot.

## Credits and licenses

- Gibbous - A Cthulhu Adventure is made by Stuck In Attic. This mod is not made, endorsed or supported by Stuck In Attic. You need your own copy of the game.
- Screen reader speech uses Tolk by Davy Kager (https://github.com/ndarilek/tolk, GNU LGPL 3.0) and the NVDA Controller Client by NV Access (GNU LGPL 2.1). Both are shipped unmodified as separate DLLs.
- Game code patching uses Harmony by Andreas Pardeike (MIT license). Its copyright notice and license are in THIRD-PARTY-NOTICES.txt in this repository.
