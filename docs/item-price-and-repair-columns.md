# Item price, level-type and repair columns

This page records the `itemData.csv` columns that the client reads for sale
price and repair, with their values in extraction `2012.09.19.0001`. Column
numbers are zero-based.

## Source identity

| Input | SHA-256 |
|---|---|
| `csv/itemData.csv` | `F17193D832B375761CD01A37B25FF7D2C2947967DDC5BA4C2B16C0507D422912` |
| `csv/xtx_itemName.csv` | `917C34EB0621B7D7A8261145023D0BB95CD8CA9EB52288CEB66E80D08F0D78C2` |
| `csv/xtx_text_skillName.csv` | `170FD51685AB160989DD836C1D67DDF87E95627180CF17AB86DEE271D04AB746` |

The hashes match `manifests/tables.json`. Column roles come from the getters in
`xivl-client-scripts:lua/scripts/item/itembaseclass_common.lua`. All columns
below have the stored type `s32`.

| Column | Client role |
|---:|---|
| 33 | Maximum life |
| 35 | Base sell price |
| 46 | Level type, where 1 makes item level an equip requirement |
| 47 | Item level |
| 64 | Repair skill |
| 65 | Repair material item ID |
| 66 | Repair material count |
| 67 | Repair level |
| 68 | Repair licence |

The price arithmetic is in
`xivl-client-scripts:docs/item-sell-price-contract.md`. The repair predicates
are in `xivl-client-scripts:docs/item-repair-eligibility-contract.md`.

## Sell price

Column 35 is positive on 6241 of 8403 rows and zero on 2162. No row is
negative. Among the 4482 equipment rows (IDs 3900000 through 9999999), 652 are
zero and so are unsellable to the client.

## Level type

Column 46 is 0 on 2870 equipment rows and 1 on 1612.

## Repair columns

3972 equipment rows have positive maximum life, nonzero repair skill and
material, and a material count of 1 through 8. These are the data conditions of
`isRepairable`. The native stackable test is not evaluated here.

On those rows:

- The material count is always 1.
- The repair level equals `max(1, item level - 10)` on 3527 rows. The other
  445 rows differ, so the column is not derivable.
- The repair level ranges from 1 through 40.

Column 68 is 0 on all 4482 equipment rows.

### Repair skill

| Skill ID | Skill | Rows |
|---:|---|---:|
| 29 | Woodworking | 313 |
| 30 | Smithing | 282 |
| 31 | Armorcraft | 377 |
| 32 | Goldsmithing | 520 |
| 33 | Leatherworking | 901 |
| 34 | Clothcraft | 1552 |
| 35 | Alchemy | 23 |
| 36 | Cooking | 4 |

Names are from `csv/xtx_text_skillName.csv`.

### Repair material

The material follows the item level band without exception on the 3972 rows.

| Item level | Material ID | Name | Rows | Repair level range |
|---|---:|---|---:|---|
| 1 to 10 | 10013001 | Grade 1 Dark Matter | 451 | 1 |
| 11 to 20 | 10013002 | Grade 2 Dark Matter | 460 | 1 to 10 |
| 21 to 30 | 10013003 | Grade 3 Dark Matter | 713 | 1 to 20 |
| 31 to 40 | 10013004 | Grade 4 Dark Matter | 823 | 10 to 30 |
| 41 to 50 | 10013005 | Grade 5 Dark Matter | 1525 | 1 to 40 |

## Not established

- The meaning of column 68.
- A rule that produces column 67 on the 445 rows that differ.
- Server prices, repair charges or material consumption.
