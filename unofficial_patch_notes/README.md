# Diablo II unofficial patch notes, 1.01 to 1.07

These are unofficial, player-facing patch notes for every Diablo II version from 1.01 to 1.07. They were written from this project's rebuilt source code, which reproduces each version's program files byte for byte. Comparing one version's source with the next shows what really changed in the game program, so these notes describe the game as it was shipped, not as it was announced.

## How they differ from Blizzard's notes

- They list changes found in the game code, including many that Blizzard never mentioned. Those are marked **(unannounced)**: not in Blizzard's official notes for that patch. For 1.07, which had no patch notes, the reference is the readme on the Lord of Destruction disc.
- Only changes a player can actually meet in the game as shipped are listed. Code that the shipped data never switches on, flags that are never set, debug and cheat commands a player cannot use, and features that only a server or a tool could trigger are left out. Server rules count when the game server runs them during real play, in Open, TCP/IP or realm games.
- Changes that could not be confirmed, and official notes that could not be found in the game, are left out as well. Most of the latter are server-side, part of the copy protection, or game data.
- The game's data tables were mostly not compared, so balance changes made only in data are usually missing. Where a patch's data files were checked, the findings are under **Game data**, without a marker.
- Everything is written in our own words, not copied from Blizzard's text.

## Patches

| Version | Summary | Notes |
|---|---|---|
| 1.00 | The release version: the baseline the other notes compare against, so it has no notes of its own. | none |
| 1.01 | Quest credit and reward fixes, host crash and anti-cheat fixes; Charge and Leap Attack can miss, Revive and Conversion weaker on higher-level monsters. | [1.01](1.01.md) |
| 1.02 | Separate folders for realm characters, gold anti-cheat, memory and crash fixes, faster automap. | [1.02](1.02.md) |
| 1.03 | Less network traffic, smooth orbs, game creation queue; less experience above level 75. | [1.03](1.03.md) |
| 1.04b | Large fix patch (covers 1.04 and 1.04b): gateways, Change Password, paged ladder, skill range, cube recipe and bow damage fixes. | [1.04b](1.04b.md) |
| 1.04c | Copy-protection change only, for drives that could not start 1.04b; the game is unchanged. | [1.04c](1.04c.md) |
| 1.05 | Longer skill ranges again, Blessed Hammer, Strafe and Guided Arrow fixes, eight-character realm lists, fewer false cheater drops. | [1.05](1.05.md) |
| 1.05b | Small fix patch: Battle.net ad crash, character select screen, chat user list. | [1.05b](1.05b.md) |
| 1.06 | Terms of Service button, compressed game data, strict save checks and deletion of duplicated items. | [1.06](1.06.md) |
| 1.06b | Small fix patch: saving in open games, a chat crash, unknown items no longer block a character. | [1.06b](1.06b.md) |
| 1.07 | Lord of Destruction: Assassin and Druid, Act V, hireling items and levels, runes, charms, ethereal items; many 1.06 server rules gone again. | [1.07](1.07.md) |

## Layout of each file

Each file has a short introduction and then sections such as General, Skills (by class), Items, Monsters, Quests, Multiplayer & Battle.net, Interface, Graphics & sound and Bug fixes, leaving out the ones a patch does not touch. Changes with no visible effect (internal logs, code layout, the program's version stamp) are left out.
