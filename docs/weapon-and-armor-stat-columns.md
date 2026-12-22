# Weapon and armor stat columns

This page records the values in the `weapon`, `armor` and `equipment` columns
that the client reads for combat stats, in extraction `2012.09.19.0001`. Column
numbers are zero-based and exclude the row ID field.

## Source identity

| Input | Data rows | SHA-256 |
|---|---:|---|
| `csv/weapon.csv` | 1161 | `DC6E03F788A7B7397AF7D1EF0B704F60FB804D6504273884700A0086B08991BF` |
| `csv/armor.csv` | 3599 | `52089B074F355ABD270E706CB5C6E07EEB7F2EE884B8EEB163D8DEF12438689E` |
| `csv/equipment.csv` | 4875 | `ACB958EF75422726F84DE5A087B5F335EBE148AA5C3C754E7F8B8E26F6084B9B` |
| `csv/itemData.csv` | 8403 | `F17193D832B375761CD01A37B25FF7D2C2947967DDC5BA4C2B16C0507D422912` |

The hashes match `manifests/tables.json`. Column roles come from the getters
described in
`xivl-client-scripts:docs/weapon-and-armor-stat-accessors.md`. Matching a
getter's column argument to the CSV column number is an inference that the
stored types and values support. Counts below were computed from these files.

## Weapon columns that are zero on every row

| Column | Type | Client role |
|---:|---|---|
| 92 | `u16` | attack |
| 93 | `u16` | magic attack |
| 99 | `u16` | rate |
| 100 | `u16` | magic rate |
| 103 | `u16` | critical |
| 104 | `u16` | magic critical |
| 105 | `u16` | parry |

The client's getters for these values therefore return 0 for every row of this
extraction. This does not show that the values are zero on a server.

## Frequency (column 98, `s8`)

The value is 1 on 1103 rows and 2 on 58 rows. The 58 rows are exactly the nail
weapon rows (catalog IDs 4020000 through 4029999).

## Interval (column 136, `float`) and damage power (column 135, `s16`)

Column 135 is nonzero on 494 rows. None of them has a zero interval. Seven rows
have an interval but no damage power: IDs 3920010, 3920013, 3920014, 4020308,
4030009, 4080108 and 5020115.

| Catalog ID range start | Class | Rows with an interval | Interval range |
|---:|---|---:|---|
| 3910000 | throwing | 23 | 4.0 |
| 3920000 | arrow | 21 | 4.0 |
| 4020000 | nail | 58 | 2.8 to 3.4 |
| 4030000 | sword | 78 | 2.2 to 3.0 |
| 4040000 | axe | 58 | 3.9 to 4.3 |
| 4070000 | bow | 59 | 3.1 to 4.3 |
| 4080000 | lance | 60 | 3.1 to 3.9 |
| 5020000 | thaumaturge | 64 | 2.9 to 4.3 |
| 5030000 | conjurer | 80 | 3.0 to 4.3 |

Bait, shield, crafting or gathering tool and accessory-range rows have no
interval. Neither do the single rapier, mace, gun, mystic and archanist rows.

## Damage attribute (columns 106 to 111)

Column 106 holds an ID from 1 to 4 and column 107 is 1.0 on every row. Columns
108 and 110 are -1 and columns 109 and 111 are 0 on every row, so no row has a
second or third attribute.

| Value | Rows | Battle weapon classes that use it |
|---:|---:|---|
| 1 | 199 | sword, axe |
| 2 | 84 | lance, rapier |
| 3 | 753 | nail, shield, mace, gun, mystic, thaumaturge, conjurer, archanist |
| 4 | 125 | throwing, arrow, bait, bow |

Crafting and gathering tools use 1, 2 or 3, and every accessory-range row uses
3. Reading 1 as slashing, 2 as
piercing, 3 as blunt and 4 as projectile is an inference from these classes. No
client name for the IDs was resolved.

## Ammo virtual damage (column 141, `s16`)

The value is nonzero on 59 rows, which are exactly the 59 bow rows. It ranges up
to 56. The client reads it directly. No script derives it from damage power or
from an arrow row, and the stored pairs show no single ratio. For example,
4070001 has damage power 6 and virtual damage 4, and 4070002 has 8 and 5.

## Shield values in `itemData`

Of 85 shield rows (4100000 through 4109999), column 50 (defence) is nonzero on
80 and column 53 (rate) is nonzero on 80. Column 56 (guard time) is 0 on all
8403 `itemData` rows.

## Level grow and adjustment columns

`itemData` columns 49, 51, 52, 54, 55, 57, 58 and 60 have no declared type and
no value on any row. These are the grow selector and compatibility adjustment
positions that `getItemParam1` to `getItemParam4` read.

## Armor damage cut (columns 121 to 128)

On all 3599 `armor` rows the four ID columns are -1 and the four value columns
are 0. `getArmorDamageCut` therefore returns 0 for every shipped armor and
accessory row. All 278 `accessory.csv` IDs also have an `armor.csv` row.

## Additional effect (`equipment` column 137, `s16`)

The value is nonzero on 31 rows, all weapons, with values from 1001 to 1023.
Examples are 4030404 Flametongue with 1001, 4030507 Ifrit's Blade with 1002 and
4030607 Garuda's Gaze with 1006. No sheet keyed by these numbers was
identified.

## Not established

- The units of interval and frequency.
- The names of the damage attribute IDs and damage cut types.
- The source of the weapon values that are zero here.
- The effect selected by each additional effect number.
