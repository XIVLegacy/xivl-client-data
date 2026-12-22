# Market item sheet columns

`marketItem.csv` has 20 rows, keyed by market ward index 1 through 20. Column
numbers are zero-based and exclude the row key. Every column is stored as
`s32`.

## Columns

| Columns | Content | Consumer |
| --- | --- | --- |
| 0-23 | item kind codes from `itemData` column 40. 0 is an unused slot | `isProperMarket` |
| 24 | minimum item level | `isProperMarket`, rows 7, 8 and 9 only |
| 25 | maximum item level | `isProperMarket`, rows 7, 8 and 9 only |
| 26 | equals the Limsa Lominsa ward name key | none found |
| 27 | equals the Gridania ward name key | none found |
| 28 | equals the Ul'dah ward name key | none found |

The script rules are in
`xivl-client-scripts:docs/market-ward-item-category-and-bazaar-tax.md`.

In rows 1-19, columns 26-28 equal 1260, 2260 and 3260 plus the row key. These
are the `xtx_placeName` ward ranges recorded in
`xivl-decomp:docs/actor/retainer-ward-districts.md`.
Row 20 holds 0 in all three, although the name ranges continue to Cobblers
Ward.

Rows 7, 8 and 9 list the same 14 kinds. Their level bounds are 1-20, 21-40 and
41-255. The other rows hold 1-255, which the script does not read.

No other kind appears in two rows. Rows 19 and 20 list no kind, so no item is
proper for them.

## Items covered per ward

This table joins the listed kinds to `itemData` rows and groups them by the
client's catalog ID predicates. Counts are rows before the level test.

| Row | Ward name (Limsa) | Kinds | Items covered |
| ---: | --- | ---: | --- |
| 1 | Tinkerers | 4 | 199 event items, 113 materials, 5 potion-range items |
| 2 | Battlecraft | 12 | 442: nail, sword, axe, bow, lance, shield, throw and arrow |
| 3 | Spellcraft | 4 | 144: thaumaturge and conjurer weapons |
| 4 | Fieldcraft | 8 | 98: miner, botanist and fisher tools, bait and lures |
| 5 | Tradescraft | 16 | 194: the eight crafting tool families |
| 6 | Armorfitters | 5 | 506 armor |
| 7-9 | Tailors | 14 | 2634 armor, split by item level |
| 10 | Jewelers | 6 | 180 armor, 278 accessories |
| 11 | Grocers | 21 | 287 food, 14 materials |
| 12 | Chirurgeons | 9 | 95 potion-range items, 5 food, 199 materials |
| 13 | Ironmongers | 14 | 377 materials |
| 14 | Woodcutters | 3 | 76 materials |
| 15 | Tanners | 10 | 236 materials |
| 16 | Masons | 3 | 195 materials |
| 17 | Clothiers | 12 | 522 materials |
| 18 | Crystaliers | 3 | 356 materia, 19 materials, 18 money-range items |
| 19-20 | Menders, Cobblers | 0 | none |

The `itemData` kinds listed in no row are 0, 1003, 1005, 7033 and 7101.

## Sources

Extraction `2012.09.19.0001`. `manifests/tables.json` pins the members.

| Member | SHA-256 |
| --- | --- |
| `marketItem.csv` | `154de8740b6ebfd995856c346b0d7fe7c03e6a52107260385d977865ac8b7fd0` |
| `itemData.csv` | `f17193d832b375761cd01a37b25ff7d2c2947967ddc5ba4c2b16c0507d422912` |

`marketItem` is game-schema resource `0x010303B6` in
`manifests/sheet_inventory.csv`.

## What is not established

- Whether the client or a server reads columns 26-28. No decoded script does.
- Names for the kind codes.
- Whether a server used this sheet for listing limits or tax.
