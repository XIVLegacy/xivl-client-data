# Consumable quality adjustment column

`equipment.csv` column 78 is the percentage that the client consumption-detail
helper applies when an item's main quality is greater than 1. Its value differs
by consumable class and by item. The helper and the rounding rules are in the
[food magic-critical finding](hq-food-magic-critical.md#dedicated-consumption-calculation).

## Column 78 by item class

The rows are every item whose `_item.csv` column 0 names one of these seven
classes. Each has a matching `equipment.csv` row. Column numbers follow the
numeric sheet header after the CSV row ID.

| `_item` column 0 | Rows | Column 78 | Item IDs at a value other than the common one |
| --- | ---: | --- | --- |
| `Normal/FoodItem` | 292 | 10 on 239, 0 on 53 | 0: `3010024`, `3010419`-`3010421`, `3010601`-`3010602`, `3011314`-`3011315`, `3011501`-`3011545` |
| `Normal/PotionItem` | 25 | 10 on 22, 0 on 3 | 0: `3020004`-`3020005`, `3020104` |
| `Normal/EnchantMedicineItem` | 29 | 10 on 22, 0 on 7 | 0: `3020530`-`3020535`, `3020537` |
| `Normal/CmnGoodStatusItem` | 28 | 0 on all | none |
| `Normal/CmnBadStatusItem` | 8 | 50 on 7, 0 on 1 | 0: `3020309` |
| `Normal/CmnRemoveStatusItem` | 8 | 0 on all | none |
| `Normal/RaiseItem` | 3 | 0 on all | none |

## Columns 75 and 76

The helper appends the pair in columns 75 and 76 after the three parameter
pairs. It gives that pair a limit of 0 and applies no quality multiplier to it.
An ID of -1 skips it.

In these 393 rows the pair is `(1015063, 3)` on 243 `FoodItem` rows and
`(-1, 0)` on every other row. `DesktopWidget.getParameterUnit` subtracts
1000000 from an ID above that value and returns unit code 1, at
`xivl-client-scripts:lua/scripts/widget/desktopwidget_itemdetail.lua:2550-2565`.
`xtx_text_paramName.csv` row 15063 names `EXP`.

## Limits

These are client detail inputs. They do not establish the values a server
applied, or that an item of each class ever existed at quality 2.

## Source identity

The export is build `2012.09.19.0001`.

| Member | SHA-256 |
| --- | --- |
| `csv/_item.csv` | `f41dba38473a8a4014826c5b0cd639e12c6652700c9f760660fcb241d7469dda` |
| `csv/equipment.csv` | `acb958ef75422726f84de5a087b5f335ebe148aa5c3c754e7f8b8e26f6084b9b` |
| `csv/xtx_text_paramName.csv` | `aebca8a881055ecf060a03347300a3107294951b8d11f7b0c2eaf5ba4d60c0ba` |

The helper is
`xivl-client-scripts:lua/scripts/item/itembaseclass_common.lua:1795-1919`,
SHA-256 `7620492917230c3e060ed84d3197bf164c234a3ab73e48a0939bc65107f6b7fa`.
