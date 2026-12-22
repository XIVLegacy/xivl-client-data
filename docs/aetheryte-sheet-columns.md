# Aetheryte sheet columns

`aetheryte.csv` and `aetheryte_2Dmap.csv` are keyed by ids in the 128xxxx
range that are also `actorclass.csv` row ids. `aetheryteParent.csv` and
`aetheryteChild.csv` are not destination tables. They are the five-language
message sheets of the two object scripts, keyed by message id.

Column positions are zero-based data fields after the row id. The consumers
are traced in
`xivl-client-scripts:docs/aetheryte-teleport-client-inputs.md` and
`xivl-decomp:docs/resource/native-aetheryte-list-consumers.md`.

## Inputs

Extraction `2012.09.19.0001`. Each file matched its byte count or SHA-256 pin
in [`manifests/tables.json`](../manifests/tables.json).

| Member | Data rows | Bytes | SHA-256 |
| --- | ---: | ---: | --- |
| `aetheryte.csv` | 118 | 5629 | `7f0cdeecf05f10bdcf4b917238b0c3a5495dca61de3c4d491886e9d123bf6692` |
| `aetheryte_2Dmap.csv` | 118 | 4284 | `acf5c7e0ae97de5ce8489f20edaa3ee5a1a2633eb533b82498334f1ebbd8e29e` |
| `aetheryteParent.csv` | 235 | 156061 | `8b02c6c8f7fefa10d1d90d7ef79b4ae48edc13f79f7fd0920d4d5a2cadf9e27c` |
| `aetheryteChild.csv` | 60 | 25098 | `0e4717fc041802bab41f04aab91a9da8eac7d3af7fc7c7b421e552f7a400ab8a` |

The join targets were `actorclass.csv`, `xtx_displayName.csv`,
`xtx_placeName.csv`, `mapNavi_data.csv`, `guildleve.csv`,
`guildlevePack.csv` and `xtx__text_ui.csv`, also from the pinned extraction.

## aetheryte.csv

Columns 0-8 and 14 are typed `s32`. Columns 9-13 have no type and are empty
in all 118 rows.

| Column | Observed values | Reading | Client consumer located |
| ---: | --- | --- | --- |
| 0 | `xtx_placeName` row id, resolves in all rows | Place name | Message macros |
| 1 | 0, 1, 2, 3 | Node kind (INFERRED) | None |
| 2 | 0, 1, 6, 7 | Not identified | None |
| 3 | 0 or an aetheryte row id | Parent node | Text `xtx__text_ui` 4132 |
| 4-8 | 0 or aetheryte row ids | Child nodes (INFERRED) | None |
| 14 | 0, 1, then 10 to 90 in steps of 10 | Suggested level (INFERRED) | Text `xtx__text_ui` 6107 |

Column 1 splits the rows as follows:

| Column 1 | Column 2 | Rows | `actorclass` column 5 and its English name |
| ---: | ---: | ---: | --- |
| 0 | 0 | 1 (`1280000`) | 0, none |
| 1 | 1 | 4 (`1280001`, `1280031`, `1280061`, `1280091`) | 4010014, `aetheryte` |
| 2 | 6 | 32 | 4010014, `aetheryte` |
| 3 | 6 | 57 | 4010015, `aetherial gate` |
| 3 | 7 | 24 | 4010015, `aetherial gate` |

Rows with column 1 equal to 1 are named after cities, except `1280091`, whose
place is row 1065, `Limsa Lominsa Aetheryte Plaza`. Rows with value 2 are
named after camps. Of the 24 rows with column 2 equal to 7, 18 use place row
1065 and six name a dungeon place (1101, 1113, 2101, 2113, 3101, 3112). The
data does not say whether row 1065 is a placeholder.

### Parent and child linkage

Every column 1 value 3 row has a parent in column 3, and that parent lists the
row in columns 4-8. Ten further value 2 rows repeat a camp place:
`1280057`-`1280059`, `1280088`, `1280089`, `1280117`-`1280119`, `1280126` and
`1280127`. Their child columns name ids whose column 3 points at another
parent row, so the link is not reciprocal. `1280126` has the place of
`1280121` and the child ids of `1280092`. All ten lie outside the id ranges
that the client's list loops use. Their purpose is not established.

### Columns named by client text

`xtx__text_ui` rows embed sheet references. In the operands below, byte `n`
denotes the integer `n - 1` (INFERRED from agreement with the joins shown).
See `xivl-tools:docs/formats/ssd-sheet.md` for the expression grammar.

| Text row | Reference chain | Columns read |
| ---: | --- | --- |
| 211 | place name of `aetheryte(E8 02)` | 0 |
| 4132 | place name through `guildleve` column 6, then the same chain through column 3 with a `via` suffix | 0, 3 |
| 6107 | `aetheryte(E8 02)` followed by a tilde | 14 |
| 1130, 10714 | place name of `aetheryte(E8 03)` | 0 |
| 2966 | place name of `aetheryte(E8 02)` | 0 |

Text 6107 fills the second list column of `GuildleveAreaOrderWidget`, whose
header is text 6103, `Suggested Level`. The first column is text 211 under
header 6102, `Aetheryte`.

`guildleve.csv` column 6 holds 38 distinct values over its 624 rows, and all
are `aetheryte` row ids.

`guildlevePack.csv` column 0 has 107 rows. 26 hold zero, and every other value
is an `aetheryte` row id. The non-passive guildleve publisher script returns
this column as its pack id.

## aetheryte_2Dmap.csv

The 118 row ids equal those of `aetheryte.csv`. Columns 0-16 have no type and
are empty in every row. Columns 17-20 are typed `u16`.

Each positive value in columns 17-20 is a `mapNavi_data.csv` row id. All 109
positive cells (99 distinct values) resolve. Eighteen rows have none. The map
widget offers one entry for each positive cell, and reads `mapNavi_data`
columns 1 and 2 of the chosen row as map layout and rectangle. Column 0 of
that row joins `_region` and `zoneGroupParam`
([map marker resources](map-marker-resources.md)). Column 17 is the place
name that text 5202 displays.

For example, row `1280061` holds `2700` and `30`, and row `1280031` holds
`1800`, `1850`, `20` and `1932`.

## aetheryteParent.csv and aetheryteChild.csv

Columns 0-4 are `str` and hold Japanese, English, German, French and Chinese
text. The row ids are the message ids passed by
`AetheryteParent` and `AetheryteChild`, for example 117 and 145 in the parent
sheet and 21 and 31 in the child sheet. See
`xivl-client-scripts:docs/aetheryte-object-event-contracts.md`.

Rows with an `aetheryte` column 0 reference are 2, 8-12 and 332 in the parent
sheet and 2, 23 and 59 in the child sheet. The id comes from a formatting
operand, not from the row id.

The English parent row 145 and child row 31 show a required and a current
anima amount from two operands. Parent row 5 and child row 23 contain the
fixed label `anima cost: 1`. A fixed label is not evidence of a charge.

## What is not established

- No column of these sheets holds coordinates, an anima cost or an unlock bit
  that any traced consumer reads as such.
- Columns 1, 2 and 4-8 have no located client consumer. The bytecode corpus
  has no string that loads the `aetheryte` sheet by name, and an ASCII string
  search of `ffxivgame.exe` found no standalone `aetheryte` string. Neither
  search excludes another reader.
- The sheets do not establish which nodes are spawned, where, or in which
  zone variant.
