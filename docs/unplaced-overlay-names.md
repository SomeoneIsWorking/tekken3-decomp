# Unplaced overlay names

Tekken 3 loads its overlays from logical files inside `TEKKEN3.BNS` over the executable's packed tail
(`0x800B0CC0` up), so these addresses hold different code per overlay. A name enters a
`config/symbols/<image>.txt` once that image is extracted and has a config. The image column is the
logical index Tekken3-xport tags the function with (`SLUS_004.02-BNS-logical-NN`).

| address | name | image |
|---|---|---|
| `0x800C2434` | `Mode17_Ranking` | 06 |
| `0x800D3228` | `Mode6_Attract` | 07 |
| `0x800DA910` | `MenuGameStart` | 05 |
| `0x800DAB3C` | `MenuBothSidesHuman` | 05 |
| `0x800DB1B8` | `Mode3_Title` | 05 |
| `0x800DB5B4` | `Mode4_MainMenu` | 05 |
| `0x800DDE64` | `Mode5` | 05 |
| `0x800E1374` | `MovieStep` | 05 |
| `0x800E2054` | `MovieStop` | 05 |
| `0x800E22F0` | `MovieStopTail` | 05 |
| `0x800EEE8C` | `Mode12` | 09 |
| `0x800EF92C` | `Mode13` | 09 |
| `0x800F0458` | `Mode14` | 09 |
| `0x800F18E8` | `Mode15` | 09 |
| `0x800FF0C4` | `Mode19` | 08 |
| `0x8010FF4C` | `Mode9_OnePlayerSelect` (arcade and Tekken Force: phase 1 waits on both players, phase 2 commits and enters `0x800AFA9C`/`0x800AFA9D`) | 04 |
| `0x8010DC30` | `OnePlayerSelectStep` (one player's select state; true when chosen) | 04 |
| `0x8010E328` | `OnePlayerSelectCommit` (each human's character and costume to `0x800ADD5C`/`0x800ADD98`) | 04 |
| `0x800B5A48` | `BallBackdrop` (game type 7's beach: 15 columns of 32x32 sprites from the view's scroll over a 32-column map, then a sky TILE; `StageDraw` calls it) | not measured |
| `0x800B4914` | `ScrollBackdrop` (game type 8's backdrop: rows of seven 64x64 sprites from the scroll; `StageDraw` calls it) | not measured |

Data in the same range, read while that overlay is resident:

| address | name | read by |
|---|---|---|
| `0x800B8E44` | `g_MenuEntries` (ten `{name, game type byte}` pairs; type 7 shown per `g_TekkenBallUnlock`, 10 per `g_TheaterUnlock`) | `Mode4_MainMenu` |
| `0x80118628` | `g_OnePlayerSelect` (per player `0x7C` bytes; character at `+0x60`, costume at `+0x64`) | `Mode9_OnePlayerSelect` |
| `0x800B6640` | `g_BallSky` (a TILE per buffer, `0x10` apart, linked into bucket `0x3FE`) | `BallBackdrop` |
| `0x800B6660`..`0x800B6674` | `BallBackdrop` state: map columns (32), rows (8), tile word and CLUT maps, scroll divisor, the camera yaw when `g_BallState` last changed | `BallBackdrop` |
| `0x800B8D58` | `g_SelectionBlock` (per player `0xAC` bytes, `character << 2 \| costume` at `+0x50`) | `Mode10_CharacterSelect` |
| `0x800B981C` | `g_MovieDescriptors` | `MovieStep` |
| `0x800B9C70` | `g_MovieTable` (entry 0 is descriptor 21) | `MovieStep` |
| `0x800EC020` | `g_OptionPage` (0 list, 1 GAME OPTION, 2 RECORDS, 3 MEMORY CARD, 4 KEY CONFIGURATION, 5 DISPLAY ADJUST, 6 leaves) | `Mode5` |
| `0x800EAD24` | `g_OptionPages` (52 bytes a page: open row at `+4`, 20-byte rows at `+0x20`, title at `+0x24`, row count at `+0x28`; a row is value address, label, value names, then kind, count and page) | `Mode5` |
| `0x800EC526` | `g_MovieResult` (`-1` end, `-2` skipped) | `MovieStep` |
| `0x800EC528` | `g_MoviePhase` | `MovieStep` |
| `0x800EC548` | `g_MovieFirstSector` | `MovieStep` |
| `0x800B6B94`..`0x800B6BB0` | `ScrollBackdrop` state: map columns, rows, tile word and CLUT maps, scroll divisor, OT bucket, slope angle, stage kind | `ScrollBackdrop` |
| `0x800B6C0C` | `g_BackdropScroll` (the view's x before the divisor) | `ScrollBackdrop` |
| `0x800B6C10` | `g_BackdropEndShown` (nonzero: only the end sprite) | `ScrollBackdrop` |
| `0x800B6B34` | `g_BackdropMarkers` (three 4-word sprites per buffer) | `ScrollBackdrop` |
