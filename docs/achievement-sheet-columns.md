# Achievement sheet columns

The `achievement` sheet stores ten columns. They hold a row kind, a progress maximum, a point value, a title ID, an
icon, a reward item ID and, on category rows, the map position and name of the reward NPC. The category of a row and
its list-step entries are not columns. The executable holds both.

`STATIC` is read from the identified executable or from client scripts. `MEASURED` is counted from
`achievement.csv`. `INFERRED` is a meaning that those reads support but do not state.

## Source

The member is `csv/achievement.csv` of [tables.json](../manifests/tables.json), extraction `2012.09.19.0001`: 28895
bytes, SHA-256 `3aecdc3005619b76c813318b12ba7e9b38588d0e3007811d43668a307a68243f`, 746 rows with IDs 100 to 2082.
Column numbers below are the CSV labels, which are the values of the definition's `index` list. The definition, its
types and the enable rows are recorded in `xivl-client-structs:docs/achievement-sheet-loader.md`.

## Columns

| Column | Type | Meaning | Values in the 746 rows (`MEASURED`) |
| ---: | --- | --- | --- |
| 0 | `s32` | Row kind (`INFERRED`), see [Row kinds](#row-kinds) | 0 on 12 rows, 1 on 596, 2 on 33, 3 on 105 |
| 1 | `s32` | Progress maximum | 1 to 100000000, 39 distinct values, 1 on 317 rows |
| 2 | `s32` | Achievement points | 0 on 146 rows, 1 on 4, 5 on 446, 10 on 95, 20 on 38, 30 on 16, 40 on 1 |
| 3 | `s32` | Title ID, a row of `xtx/title` | Nonzero on 208 rows, 105 distinct IDs from 101 to 1100 |
| 4 | `s32` | Icon | Nonzero on every row, 142 distinct values from 1 to 82632 |
| 5 | `s32` | Reward item ID, a row of `itemData` | Nonzero on 50 rows, 26 distinct IDs |
| 16 | `s8` | First map coordinate of the reward NPC (`INFERRED`) | 0 to 63 |
| 17 | `s8` | Second map coordinate of the reward NPC (`INFERRED`) | 0 to 43 |
| 18 | `s32` | Place name of the reward NPC, a row of `xtx/placeName` | 1 on every row other than 11 category rows |
| 19 | `s32` | Name of the reward NPC, a row of `xtx/displayName` | 0 on every row other than 11 category rows |

Every nonzero value of columns 3, 5 and 19 and every column 18 value on the category rows exists as a row ID in
`xtx_title.csv`, `itemData.csv`, `xtx_displayName.csv` or `xtx_placeName.csv` respectively (`MEASURED`).

None of the identified readers treats a column as an item quantity. The identified readers below do not read column 0.
Which rows exist is set by the sheet's enable rows.

## Native readers

All entries are `STATIC`. The loader and map addresses are in
`xivl-client-structs:docs/achievement-sheet-loader.md`, and the call contracts are in
`xivl-client-structs:docs/achievement-target-native-contract.md`,
`xivl-client-structs:docs/trophy-group-native-contract.md` and
`xivl-client-structs:docs/player-misc-native-contract.md`.

| Native | Column | Row that supplies the value |
| --- | ---: | --- |
| `_getAchievementRate`, second result | 1 | The queried ID. IDs 1098 to 1104 use the constant 6, which equals their column 1. |
| `_getAchievementSheetDataPoint` | 2 | The queried ID |
| `_getAchievementSheetDataIcon` | 4 | The queried ID |
| `_getAchievementSheetDataTitle` | 3 | The row that the switch `0x0070F910` returns for the queried ID. The result is 0 when the switch returns 0. |
| `_getAchievementSheetDataItem` | 5 | The row that the switch `0x007101E0` returns for the queried ID. The result is 0 when the switch returns 0. |

The last two do not return the queried row's own cell. The redirected rows are listed in
`xivl-decomp:docs/script/achievement-reward-parents-and-list-steps.md`.

`_getAchievementCategoryId` takes a position from 1 to 12 and returns an executable constant. It reads no column.
The counts of `_countAchievementItem` and `_countAchievementRateList`, the category item IDs of
`_getAchievementItemId` and the step values of `_getAchievementRateList` also come from the executable.

The clamp and the displayed percentage use column 1 as the denominator of progress. The detail widget can fall back
to the step count, as `xivl-client-structs:docs/achievement-rate-consumer.md` describes. On 79 of the 82 rows that have
a step list, column 1 equals the step count. Rows 1010, 1011 and 1012 have column 1 equal to 15 with 21, 22 and 25
steps (`MEASURED` against the switch results). That column 1 is the number required to earn the row is `INFERRED`.

## Script readers

`AchievementPopupWidget.processSpreadSheetDataAsync` in
`xivl-client-scripts:lua/scripts/widget/achievementpopupwidget.lua` reads columns 4, 2, 3 and 5 of the earned row
itself, not through the natives (`STATIC`). Column 4 sets the icon. The other three are read when the widget's
`unlockFlag` is false, which is the value the native receive path passes
(`xivl-decomp:docs/script/player-achievement-titles.md`). A positive column 2 sets the two point digits. A nonzero
column 5 shows text row 12013 with that item. Otherwise a nonzero column 3 shows text row 12012 with that title. The
popup therefore shows no reward for a reward that only the redirected row holds. Rows 719 and 756 have column 5 equal
to 0 while their item rows 897 and 898 do not. Rows 905 and 914 have column 3 equal to 0 while their title rows 997 and
998 do not.

## Reward NPC columns

Text row 12019 of `xtx__text_ui.csv` is the category heading. `AchievementListWidget` supplies it with the category
ID. In the English field the row reads `xtx/achievement` column 8 for the heading and then an `NPC:` line. The
general branch of that line reads these cells of sheet `achievement` at the row of the category ID (`STATIC`):

- `xtx/displayName` at column 19,
- `xtx/placeName` at column 18,
- column 16 and column 17, shown in parentheses with a hyphen between them.

The column expressions in the field are the bytes `11`, `12`, `13` and `14`, which encode 16 to 19 because compact
integers encode their value plus one. That 16 and 17 are map grid coordinates is `INFERRED` from this format.

| Row | Column 16 | Column 17 | Column 18 | Place | Column 19 | Name |
| ---: | ---: | ---: | ---: | --- | ---: | --- |
| 100 | 36 | 25 | 1003 | Eastern La Noscea | 1300203 | Atelloune |
| 200 | 38 | 19 | 3002 | Eastern Thanalan | 1600143 | Rammbroes |
| 400 | 5 | 3 | 3051 | Ul'dah | 1000185 | Orrick |
| 500 | 24 | 14 | 2009 | North Shroud | 1200231 | Terremiaux |
| 600 | 38 | 19 | 3002 | Eastern Thanalan | 1400162 | Dedeyadi |
| 700 | 37 | 19 | 3002 | Eastern Thanalan | 1100409 | Rebeccah |
| 900 | 29 | 20 | 3001 | Central Thanalan | 1200138 | Alamenain |
| 1000 | 9 | 27 | 3003 | Western Thanalan | 1000088 | Derwin |
| 1200 | 12 | 24 | 1002 | Western La Noscea | 1000148 | Jonathas |
| 1300 | 35 | 43 | 2011 | South Shroud | 1100455 | Millith Ironheart |
| 1400 | 63 | 34 | 4006 | Coerthas Eastern Lowlands | 1000435 | Nedrick Ironheart |
| 1500 | 0 | 0 | 1 | not used | 0 | not used |

Category 1500 has a separate branch. It tests the global integer operands 52, 53 and 54 in that order, which read
zero-based elements 51, 52 and 53 (`xivl-decomp:docs/resource/battle-log-line-path.md`, BL-07). The first one above 0
and below 127 selects one fixed entry: display name 1900215 with place 1512, 2200066 with place 2526, or 1500182 with
place 3514, each with coordinates `1-1`. These are the NPCs named Storm Private Rhof, Serpent Private Larke and Flame
Private Nonoku Noku. When no operand qualifies the branch prints only the name at column 19 of row 1500, which is 0.

## Row kinds

No identified reader uses column 0. Its values partition the rows exactly as separate executable tables do
(`STATIC` tables, `MEASURED` comparison), which is the basis for the `INFERRED` meanings.

| Column 0 | Rows | Executable correspondence | Meaning (`INFERRED`) |
| ---: | ---: | --- | --- |
| 0 | 12 | Exactly the 12 category master IDs | Category row |
| 1 | 596 | 591 are exactly the IDs of the category item lists and of the popup admission switch `0x0057CE20`. The other 5 are 1107, 1108, 1109, 1110 and 1221. | Listed achievement |
| 2 | 33 | Exactly the 33 results of the item switch `0x007101E0` | Unlisted row that holds an item reward |
| 3 | 105 | Exactly the 105 results of the title switch `0x0070F910` and the IDs of the available title whitelist | Unlisted row that holds a title reward |

The five other kind 1 rows are discussed in `xivl-decomp:docs/script/player-achievement-titles.md`.

## Not established

- The column names of the retail schema.
- The rule by which a server advances progress or decides that a row is earned.
- Whether a server grants a reward on the listed row or on its kind 2 or kind 3 row, and at what moment.
- The producer of global integer elements 51 to 53.
- The meaning of column 18 value 1 and of zeros on rows that are not category rows.
- The source of the script value `achievementSheet`. `xivl-client-scripts:lua/scripts/area/areabaseclass_layout.lua`
  prepares the sheet `achievement`, and the link between the two is `INFERRED`.
