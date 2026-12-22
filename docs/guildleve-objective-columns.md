# Guildleve objective columns

This page records which `guildleve` columns feed the in-leve objective text,
and how their nonzero cells group by objective. It covers extraction
`2012.09.19.0001`. Column numbers are zero-based after the row ID, as in
`tools/mappings/guildleve.py`, and match the column argument of the client's
sheet reads.

## Column uses

| Column | Mapping name | Client use |
| ---: | --- | --- |
| 17 | `objective` | `guildleveText` row ID used by `worldMaster` 50089, the instruction line |
| 19 | `targetLocation` | `guildleveText` row ID read by `GuildleveBaseClass.getGuildleveWordText` and by the two harvest Director classes, then passed to `worldMaster` 50003 as a row label |
| 39-42 | `aimNum1`-`aimNum4` | No `guildleveSheet` read found in the client Lua |
| 55-58 | `item1`-`item4` | Item labels selected by `worldMaster` 50002 for label index 1-4 |
| 59-62 | `mob1`-`mob4` | Display-name labels selected by `worldMaster` 50001 for label index 1-4 |

Column 17 comes from the encoded `worldMaster` 50089 expression, which looks
up `guildleveText` with a row taken from `guildleve` column 17 of the supplied
guildleve. The column number is a compact integer in the expression, decoded by
the grammar in `xivl-tools:docs/formats/ssd-sheet.md`. Every nonzero column 17
value is a `guildleveText` key. Columns 55-62 are recorded in
[message operand rows](message-operand-rows.md). The column 19 use is in
`xivl-client-scripts:docs/content-director-ui-contracts.md`. Every nonzero
column 19 value is a `guildleveText` key, so the mapping name
`targetLocation` does not describe this use. No other use of column 19 was
searched for.

The recovered client Lua requests only columns 5, 19 and 21 through
`guildleveSheet._getData`. Objective counts in work values come from the
synchronized `aimNum` array, not from a script read of columns 39-42.

Which rows a client draws, and with which label index, depends on the Director
class. See
`xivl-client-scripts:docs/guildleve-objective-rows-by-director.md`.

## Nonzero cells by objective

Row counts per objective, with class, plate and time-limit values, are also in
[selected guildleve rows](guildleve-selected-row-values.md#objective-plate-and-time-limit-joins).
Each cell group lists, in column order, the number of rows with a nonzero
value. Column 19 lists the distinct values. The 204 rows with objective 0 are
omitted.

| Objective | Rows | Aim 39-42 | Item 55-58 | Label 59-62 | Column 19 |
| ---: | ---: | --- | --- | --- | --- |
| 10011 | 61 | 60,18,4,1 | 0,0,0,0 | 60,35,10,1 | 0 |
| 10012 | 7 | 7,5,2,1 | 0,0,0,0 | 7,6,5,1 | 0 |
| 10021 | 40 | 40,4,1,1 | 36,2,0,0 | 33,5,1,1 | 0 |
| 10031 | 44 | 44,43,9,2 | 0,0,0,0 | 44,43,9,2 | 0 |
| 10041 | 28 | 28,0,6,0 | 0,0,0,7 | 28,28,6,14 | 0 |
| 10042 | 1 | 1,0,0,0 | 0,0,0,0 | 1,1,0,0 | 0 |
| 10051 | 30 | 30,4,0,0 | 20,4,0,20 | 1,0,0,0 | 0 |
| 10061 | 9 | 4,1,0,0 | 0,0,0,0 | 4,1,0,0 | 30001 |
| 10071 | 4 | 4,0,0,0 | 0,0,0,2 | 4,0,0,2 | 0 |
| 10081 | 6 | 6,0,0,0 | 0,0,0,0 | 6,0,0,0 | 30002 |
| 11011 | 15 | 0,0,0,15 | 0,0,0,0 | 0,0,0,0 | 31001 |
| 11013 | 15 | 0,0,0,15 | 0,0,0,0 | 0,0,0,0 | 31003 |
| 11014 | 15 | 0,0,0,15 | 0,0,0,0 | 0,0,0,0 | 31004 |
| 11021 | 54 | 54,0,0,0 | 54,0,0,0 | 0,0,0,0 | 31001, 31003, 31004 |
| 12001 | 19 | 19,10,7,5 | 0,0,0,0 | 19,11,7,5 | 0 |
| 12002 | 9 | 9,9,6,1 | 0,0,0,1 | 9,9,6,1 | 0 |
| 12003 | 3 | 3,3,3,3 | 3,3,3,3 | 0,0,0,0 | 0 |
| 12004 | 12 | 12,12,12,12 | 12,12,12,12 | 0,0,0,0 | 0 |
| 12005 | 4 | 4,0,0,0 | 4,4,4,4 | 4,0,0,0 | 0 |
| 12006 | 6 | 6,6,2,4 | 0,0,0,0 | 6,6,2,4 | 0 |
| 12007 | 1 | 1,0,0,1 | 0,0,0,0 | 1,0,0,1 | 0 |
| 12008 | 1 | 1,1,0,0 | 0,0,0,0 | 1,1,0,0 | 0 |
| 12009 | 2 | 2,2,2,0 | 0,0,0,0 | 2,2,2,0 | 0 |
| 12010 | 1 | 1,1,0,1 | 0,0,0,1 | 1,1,0,0 | 0 |
| 12011 | 1 | 1,0,0,1 | 0,0,0,0 | 1,1,0,1 | 0 |
| 12012 | 1 | 1,1,0,1 | 0,0,0,0 | 1,1,0,1 | 0 |
| 12013 | 1 | 0,0,0,0 | 0,0,0,0 | 0,0,0,0 | 30003 |
| 13001 | 9 | 9,0,0,0 | 0,0,0,0 | 9,0,0,0 | 0 |
| 13002 | 9 | 9,9,9,9 | 0,0,0,0 | 9,9,9,9 | 0 |
| 13003 | 12 | 12,0,0,0 | 0,0,0,12 | 12,0,0,0 | 0 |

The `guildleveText` rows 30001, 30002 and 30003 label a defense duration, a
count of locations reached and remaining time. Rows 31001, 31003 and 31004
label mining, logging and fishing points.

## Inferred layout fit

INFERRED: the row text and the column layout match these Director row shapes.
The sheets do not name a Director class, and no server assignment is
established.

| Objective | Matching row shape |
| --- | --- |
| 10041 | Detect row 5 (item label 4, nonzero on 7 of 28 rows) |
| 10061 | Survive row 5 (timed, label 30001) |
| 10071 | Hunt row 5 (item label 4, nonzero on 2 of 4 rows) |
| 10081 | Round row 5 (label 30002) |
| 11011, 11013, 11014 | Harvest point search (label from column 19, aim in slot 4) |
| 11021 | Harvest item collection (item row 1, column 19 row 4) |
| 12013 | FreeGo row 4 (timed, label 30003) |
| 13003 | Company emote search row 5 (item label 4) |

## Request sheet targets

`worldMaster` 50090 looks up a display name from the `request` sheet, using
its two arguments as row and column. See
[request article text](request-warden-operation-text.md#request-article-text).
`RequestDirector` supplies `7 + n` as the column, where `n` is a positive
value from its work.

INFERRED: `n = 1` selects column 8, the first typed column of `request.csv`.
In columns 8-23, 21 of the 103 rows have nonzero values. Each such row fills
a contiguous run from column 8, at most 13 columns long. All 212 nonzero values
are keys of `xtx_displayName.csv`, from 3200104 to 3210001.

## Not established

- The Director class or server objective logic for any row.
- Any server use of columns 39-42, or a client use outside the Lua sheet reads.
- How a server chooses a `request` row or a target selector.
- Rendered strings.

## Source

`guildleve.csv`, `worldMaster.csv`, `xtx_guildleveText.csv`, `request.csv` and
`xtx_displayName.csv`, with sizes and SHA-256 identities in
[tables.json](../manifests/tables.json). `guildleve.csv` is 80,881 bytes with
624 rows, SHA-256
`74EE8061449BF538D504443017C776F994C06FD1BCD2FD008BBEE18284D93B2D`.
Counts treat a cell as nonzero when it is neither empty nor `0`, after the two
header rows.
