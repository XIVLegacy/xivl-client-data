# Recipe sheet columns

The client `recipe` sheet stores one signed 32-bit column in seven rows. It
declares no material, crystal, shard, count, craft class, level, facility or
quality column. The bounded searches below found no reader in the shipped
scripts or the identified executable.

The seven column 0 values are also recorded in
`xivl-client-scripts:docs/local-guildleve-supplies-contract.md`. This page adds
the definition, the item names and the reader searches.

## Definition

The sheet master is resource `0x01030000` (`data/01/03/00/00.DAT`), 7044
bytes, SHA-256
`860023878f9ad1e98fd1baa3e3380f971f86bf1f7747043cf0c3c7459cee2eb4`. It names
the sheet with `infofile="16974221"`. The identity is also recorded in the
`recipe` row of [`sheet_inventory.csv`](../manifests/sheet_inventory.csv).

The definition is resource `0x0103018D` (`data/01/03/01/8D.DAT`), 388 bytes,
SHA-256
`9dacd6dc8b4b8b5966d4aa83b673653cf375c7f5128514701d57264cd4e74703`. The
decoded XML is 387 bytes, SHA-256
`1b3c7b334aec5afaf7d231fe3ac699b9aefef47b63e0740febe4e24b082eeed6`. The decode
recipe is "The scrambled XML container" in
`xivl-tools:docs/formats/ssd-sheet.md`.

Its single `sheet` element has `name="recipe"`, `mode="client"`,
`column_max="15"`, `column_count="1"`, `cache="-1"` and `type="none"`. The
`type` list is one `s32`. The `index` list is position 0. One block declares
first identifier 1000000 and 10 slots.

| Part | Resource | Bytes | SHA-256 |
| --- | --- | ---: | --- |
| Data | `0x0103018E` | 28 | `54f121a1b7e49b92b6f61a9c5fc4c9194ff15862962c74b14dfd898d1c8c8803` |
| Enable ranges | `0x0103018F` | 8 | `5a4730757f46fe2b4019509449136e1dfd96bcbb2a4758ad5893151438838d4d` |
| Row offsets | `0x01030190` | 40 | `287b404e877fd44fc741870035841377832e71186b8b3589dca0d180f4bdf2be` |

The enable file holds one range, seven rows from 1000001. The data resource is
seven little-endian words. The CSV extraction, `csv/recipe.csv`, is 267 bytes
with the SHA-256 recorded in [`tables.json`](../manifests/tables.json). It has
15 column positions because of `column_max`. Positions 1 through 14 have no
type and no value, so they are not stored fields.

## Rows

Column 0 has no name in the definition. Each value is also a row ID in
`csv/xtx_itemName.csv`, 4428170 bytes, SHA-256
`917c34eb0621b7d7a8261145023d0bb95cd8ca9eb52288ceb66e80d08f0d78c2`. The
English name is data position 5 after the row ID, as mapped in
[`items.py`](../tools/mappings/items.py).

| Recipe row | Column 0 | English name at that item ID |
| ---: | ---: | --- |
| 1000001 | 3020002 | Hi-potion |
| 1000002 | 3020003 | Mega-potion |
| 1000003 | 3020004 | Placeholder text `\[en]` |
| 1000004 | 3020004 | Placeholder text `\[en]` |
| 1000005 | 4030004 | Bronze Spatha |
| 1000006 | 4100004 | Thalassian Targe |
| 1000007 | 3020005 | Placeholder text `\[en]` |

That column 0 is a product item ID is an inference from the value match. No
reader establishes it.

## Consumers

The observations below are bounded static searches.

- The 2671 `.le.lpb` files under the installed `client/script` directory
  contain no Lua string constant equal to `recipe`. For comparison,
  `area/areabaseclass_layout` passes the name `passiveGL_craft` to
  `prepareSpreadSheet`.
- `ffxivgame.exe`, 15996808 bytes, SHA-256
  `9341f2b4567440b310a4d494f5cc5599ca334ba51c8042247317ff466492f2e9`, has
  three ASCII strings containing `recipe` in any letter case. They are
  `craft_learning_recipe`, `craftMakingRecipeHistory` and
  `craftRewardRecipeHistory`, at file offsets `0xE71F70`, `0xE7237C` and
  `0xE72398`. A UTF-16LE search finds none.
- A byte search of the executable does not find the definition ID 16974221 as a
  little-endian 32-bit value.

These searches do not exclude a name or ID computed at run time.

The recipe window fills its fields from method arguments, not from this sheet.
See `xivl-client-scripts:docs/craft-recipe-material-checks.md`.

## Not established

- The meaning or intended use of column 0 and of the seven rows.
- Whether a generic native sheet loader opens `recipe` through a numeric,
  computed or server-supplied name.
- The server's source for recipe materials, crystals, class, level or quality
  rules.
