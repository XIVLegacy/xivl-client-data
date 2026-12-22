# Grand Company rank name selection

The rank title widgets pick the company's name column inside one text macro.
This resolves the `company` column that [Grand Company rank rows](gc-rank.md)
leaves as `unresolved`. Data facts use the `2012.09.19.0001` extraction.

## Caller inputs

The widgets call `setText` with text row `8079 + company`, then the rank ID,
then a gender number. The gender number is 1 for `isMale` and 2 for
`isFemale`. The number comes from the local player, except in the profile
widget, which reads it from the character it displays.

Call sites, under `xivl-client-scripts:lua/scripts/widget/`:

| Script | Lines of the row operand | SHA-256 |
| --- | --- | --- |
| `grandcompanystatuswidget.lua` | 396, 571 | `893B7F452119B5AFD6B277A8D25A326B3C9089B71228F9406B1A4D2BF0CF7F18` |
| `pcprofilewidget.lua` | 1017 | `8DB01ACB3CA10557CFF4B5E5946252B71F8CF4005E25FA641376F81C77F324D6` |
| `statuswidget.lua` | 3081 | `29A01E8DADAE3A9DD57A42D453F21338BCF33AEC436FE509F6E565F263151385` |
| `grandcompanyjoinwidget.lua` | 54, 61 | `4025D1367708DACF3A2183E6422B637613BD3FDA3C32773BB4297DC1E4484AB1` |
| `ask/grandcompanyshopwidget.lua` | 529 | `1935651D3054BE16AC446A292528CA90ED2FD948BBF57C87F772A1F42149F9FE` |
| `ask/questdeliverywidget.lua` | 904 | `BA34706ADA144E2F7D2D91C7ACF6B4D6F31FCB9F9EC7A95A1A3D00345F35640D` |

The status widget passes rank 127 for a company slot at one call
(`grandcompanystatuswidget.lua:571-575`).

## Macro columns

Rows 8080, 8081 and 8082 of `xtx__text_ui` each hold a sheet macro over
`xtx/gcRank`. Its row operand is the first caller argument, the rank ID. Each
language cell names a literal column. Column numbers are zero-based sheet
positions after the CSV row ID, as on [gc-rank.md](gc-rank.md).

| Text row | Company | `ja` | `en` | `de` | `fr` | `chs` |
| ---: | ---: | ---: | ---: | ---: | --- | ---: |
| 8080 | 1 | 3 | 9 | 15 | 21, 22 | 27 |
| 8081 | 2 | 4 | 10 | 16 | 23, 24 | 28 |
| 8082 | 3 | 5 | 11 | 17 | 25, 26 | 29 |

The French cell wraps two sheet macros in macro `0x09` on the second caller
argument, the gender number, inside a `head` macro.
`xivl-tools:src/formats/src/richstring.rs` names macro `0x09` `switch` and
`0x2B` `head`.

INFERRED. The switch is one-based, so gender 1 takes the first column and
gender 2 the second. In `xtx_gcRank` the second column of each pair carries the
feminine form where the two differ. The other four languages do not use the
gender number.

## Name variants

The `name_en` and `name_ja` columns of
[`derived/gc_rank.csv`](../derived/gc_rank.csv) take English columns 9 to 11
and Japanese columns 3 to 5 for variants 0 to 2. Joined with the table above:

| `name_variant` | Company ID |
| ---: | ---: |
| 0 | 1 |
| 1 | 2 |
| 2 | 3 |

For rank row 11, company 1 reads `Storm Private Third Class`, company 2
`Serpent Private Third Class` and company 3 `Flame Private Third Class`.

## Related columns

Rows 8090 to 8092 also point into `xtx/gcRank`, with English columns 12 to 14,
which carry titles without a company name. None of the call sites above uses
them.

## Sources

| CSV | Bytes | SHA-256 |
| --- | ---: | --- |
| `xtx__text_ui.csv` | 1284564 | `23762A422118D99C4144A48B3495C52511B1B1B865E4FC50FDC61A973E3C6ECE` |
| `xtx_gcRank.csv` | 8390 | `79DA51D4BD70E78F3AF2DBCFCCC018D6D9A85B93EF524EC187DA2ABB6663F297` |

The identities match [`manifests/tables.json`](../manifests/tables.json).

## Not established

- The client's evaluation of macro `0x09` was not traced in the executable.
- Which code reads rows 8090 to 8092.
- What a widget shows for a rank ID with no `xtx/gcRank` row.
- Rendered output in a live client.
