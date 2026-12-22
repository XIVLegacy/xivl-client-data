# Status sheet columns

The client `status` sheet definition spans 59 column positions and stores 12
of them. The status script class reads several positions that the definition
does not declare, including every power, second parameter and third parameter
position.

## Definition

The definition is resource `0x01030198` (`data/01/03/01/98.DAT` in the
install), 1070 bytes, SHA-256
`d9c8e4bac1121ab15528bd3bb7cdc64200e2def913c46a6e0fcd45fd35c6a146`.
The decoded XML is 1069 bytes, SHA-256
`83d0cfacc5e47ee789f03aafd23ee66f6e9060934fa9ee2f9638ab18c44f07c5`.
The decode recipe is the scrambled container section of
`xivl-tools:docs/formats/ssd-sheet.md`.

Its single `sheet` element has `name="status"`, `mode="client"`,
`column_max="59"` and `column_count="12"`. The `index` element lists the
positions of the stored columns as 25, 31, 42, 47 and 51 through 58.

Three blocks hold rows. Their first identifiers and slot counts are 0 and 1,
220000 and 12016, and 251000 and 2004. The extraction has 399 rows, one of
which is row 0.

The empty cells at other positions in `csv/status.csv`
([manifest identity](../manifests/tables.json)) therefore correspond to
columns that the definition does not declare. The
`xivl-client-scripts:docs/sanction-status-base-contract.md` page records such
empty cells at positions 48 and 49 of row 223992.

## Stored columns

Positions are zero-based and follow the CSV row ID, as in
[status names](status-names.md). Readers are methods of `StatusBaseClass` in
`xivl-client-scripts:lua/scripts/status/statusbaseclass.lua`.

| Column | Type | Script reader | Meaning supported by the reader |
| ---: | --- | --- | --- |
| 25 | `s32` | `getStatusIcon` | Value returned as the status icon. 196 distinct values, 231 on 85 rows. |
| 31 | `float` | `getStatusParam1AtSheet` | Base value of parameter 1. 0 on 160 rows and 50 on 116. |
| 42 | `s32` | none found | Not established. 0 on 298 rows, otherwise negative, from -1 to -32. |
| 47 | `float` | `getStatusLifeAtSheet` | Base value of life. 30 on 262 rows, -1 on 36. Unit not established. |
| 51 | `bool` | none found | Not established. True on 70 rows. |
| 52 | `bool` | none found | Not established. True on 55 rows. |
| 53 | `float` | none found | Not established. Values -1 (366 rows), 1, 2, 3 and 6. |
| 54 | `bool` | none found | Not established. True on all 399 rows. |
| 55 | `s8` | none found | Not established. Values -1 (368 rows), 1 (30) and 3 (1). |
| 56 | `bool` | none found | Not established. True on rows 231007 and 231008 only. |
| 57 | `bool` | none found | Not established. False on all rows. |
| 58 | `bool` | none found | Not established. False on all rows. |

"None found" covers reads through the `statusSheet` global in the decoded
script corpus. It does not cover native readers.

## Positions read but not declared

| Column | Script reader | Role inside the reader |
| ---: | --- | --- |
| 26 | `getStatusPowerLevelAdjustGrow` | Power grow selector |
| 27 | `getStatusPowerAtSheet` | Power base |
| 28 | `getStatusPowerAtSheet` | Power compatibility coefficient |
| 30 | `getStatusParam1LevelAdjustGrow` | Parameter 1 grow selector |
| 32 | `getStatusParam1AtSheet` | Parameter 1 compatibility coefficient |
| 34 | `getStatusParam2LevelAdjustGrow` | Parameter 2 grow selector |
| 35 | `getStatusParam2AtSheet` | Parameter 2 base |
| 36 | `getStatusParam2AtSheet` | Parameter 2 compatibility coefficient |
| 38 | `getStatusParam3LevelAdjustGrow` | Parameter 3 grow selector |
| 39 | `getStatusParam3AtSheet` | Parameter 3 base |
| 40 | `getStatusParam3AtSheet` | Parameter 3 compatibility coefficient |
| 45 | `getProcessPriority` | Process priority |
| 48 | `getStatusLifeLevelAdjustGrow` | Life grow selector |
| 49 | `getStatusLifeAtSheet` | Life compatibility coefficient |

The retail client data therefore supplies a base value for parameter 1 and for
life, and no stored value for power, parameters 2 and 3, any grow selector,
any compatibility coefficient or the process priority. The formulas that use
these positions are in `xivl-client-scripts:docs/status-sheet-values.md`.

## Equal values in column 42

This is an observation about the data. Several sets of related rows share one
nonzero value, with names from [`status_names.csv`](../derived/status_names.csv).

| Value | Example rows |
| ---: | --- |
| -30 | 223129 Protect, 223130 Shell, 223239 Protect |
| -23 | 223154-223159, the rows from Flare to Quake |
| -16 | 223001 Quick, 223224 Swiftsong, 228021 Heavy, also 223188 |
| -9 | 223058 Aegis Boon, 223059 Deflection, 223060 Outmaneuver, also 223236 |

A grouping for replacement or exclusivity would fit these sets. No reader
establishes it.

## Not established

- The meaning of columns 42 and 51 through 58, and whether native code reads
  them.
- What `_getData` returns, or whether it fails, for a position that the
  definition does not declare.
  `xivl-client-structs:docs/spreadsheet-native-contract.md`, "Cached rows and
  _getData", records that a missing cell key reaches the native
  invalid-parameter route. It is not established that an undeclared position
  is such a missing key at run time.
- Any server-side values for the undeclared positions.
- The unit of column 47 and the meaning of -1.
