# Game Focus Mode

Game Focus Mode shows only a selected set of games in the launcher. It is useful when you want a smaller, curated list instead of browsing every ROM on the SD card.

## Creating The Selection File

Create this file on the SD card:

```text
/Collections/Selection.txt
```

Add one ROM path per line. Paths should start from the SD card root.

```text
/Roms/Game Boy (GB)/Tetris.gb
/Roms/Game Boy (GB)/Final Fantasy Adventure.gb
/Roms/Nintendo Entertainment System (FC)/Final Fantasy II.nes
/Roms/PC Engine (PCE)/Bonk's Adventure.pce
```

When `Selection.txt` exists, UnuOS shows only the games listed in that file.

## Screenshots

| English | Japanese | Simplified Chinese |
| --- | --- | --- |
| ![Game Focus Mode in English](images/game-focus-en.png) | ![Game Focus Mode in Japanese](images/game-focus-ja.png) | ![Game Focus Mode in Simplified Chinese](images/game-focus-zh-cn.png) |

## Behavior

- The listed games are shown in the same order as `Selection.txt`.
- Settings, Tools, Collections, Recently Played, and system folders are hidden while Game Focus Mode is active.
- Empty lines are ignored.
- Missing or incorrect paths are skipped.
- Removing or renaming `Selection.txt` returns the launcher to the normal full library view.

## Box Art

Selected games use their normal box art locations.

```text
/Roms/Game Boy Advance (GBA)/Metroid Fusion.gba
/Roms/Game Boy Advance (GBA)/.res/Metroid Fusion.gba.png
```

## Notes

`Selection.txt` uses the same format as regular collection files.
