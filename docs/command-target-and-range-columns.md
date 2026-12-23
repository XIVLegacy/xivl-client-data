# Command target and range columns

`gameCommand` columns 137 to 139 are the target relation flags that
`BattleCommandBaseClass.canAimForRelation` reads. Columns 64 to 67 are the
range block. This page gives their value distributions and the target-control
modes that follow from the flags.

The script rules are in
`xivl-client-scripts:docs/command-target-control-modes.md` and
`xivl-client-scripts:docs/command-range-shape-contract.md`. Getter names for
columns 64 to 68 are also listed in
[Battle parameter table by command](command-battle-params.md).

## Relation flag columns

All three columns are Booleans. Column 137 admits the user, column 138 another
player-side actor and column 139 an actor outside the player side. The
meanings are inferred from the script's mode filters.

| 137,138,139 | All 1611 rows | Rows whose class reads the columns (1345) |
| --- | ---: | ---: |
| `T,F,F` | 672 | 667 |
| `F,F,T` | 547 | 484 |
| `F,F,F` | 229 | 31 |
| `T,T,T` | 81 | 81 |
| `T,T,F` | 48 | 48 |
| `T,F,T` | 20 | 20 |
| `F,T,F` | 12 | 12 |
| `F,T,T` | 2 | 2 |

A row whose class overrides `canAimForRelation`, or does not derive from
`BattleCommandBaseClass`, does not take its flags from these columns.

[`command_battle_params.csv`](../derived/command_battle_params.csv) carries the
raw values for every row as `aim_self`, `aim_ally` and `aim_enemy`, in column
order. "Ally" there is the player side and "enemy" is outside it.

## Resulting target-control modes

Only magic and ability classes can leave mode 0. The counts below join each
row to its class through `manifests/staticactor_class_paths.json` and apply
the script rules.

| Mode | Rows | Command ids |
| ---: | ---: | --- |
| 1 | 7 | 29458-29464 |
| 3 | 44 | flags `T,T,F` |
| 5 | 9 | 26524, 26525, 26696, 27146, 27188, 28473, 28474, 28675, 29041 |
| 6 | 2 | 28478, 28479 |
| 7 | 183 | flags `F,F,T` |
| 8 | 4 | 27349, 29037, 29038, 29040 |
| 11 | 4 | 28660, 28661, 28663, 28664 |

No row resolves to mode 2, 4, 9 or 10. Rows 29043-29045 are ability or magic
rows with flags `F,F,F`, for which the script returns no mode.

All `T,F,T` rows resolve to mode 0 because their classes are neither magic nor
ability classes.

## Range block

| Column | Script getter | Values over 1611 rows |
| ---: | --- | --- |
| 64 | `getRange` | -1 to 100. -1 on 279 rows, 0 on 157 |
| 65 | `getBestRange` | -1 on 1597 rows, 0 on 10, then 3, 5 and 8 |
| 66 | `getMinimumRange` | 0 on 1602 rows, 3 on 4, 12 on 1, 15 on 4 |
| 67 | `getEffectRange` | 0 to 20 |

Column 67 distribution:

| Value | 0 | 3 | 4 | 5 | 6 | 8 | 12 | 20 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Rows | 1415 | 2 | 2 | 160 | 2 | 28 | 1 | 1 |

Of the 196 rows with a nonzero value, 161 have flags `F,F,T`, 25 `T,T,F`,
7 `T,T,T` and 3 `T,F,F`. The flags are read only by the classes described
above, so this split is a row property and not a count of area target sets.

## Column 68

`processCanCommandForChangeActorStat` reads column 68 and passes a value other
than -1 to `_canChangeActorMainStat` on the actor it is given, which in the
sibling `processCanCommandFor*` methods is the user. No decoded script calls
this method. The column is -1 on 1602 rows. The other values are 30 on 3 rows,
50 on 4, 70 on 1 and 81 on 1.

[Battle parameter table by command](command-battle-params.md) labels column 68
a target life-state gate. The call site does not support reading it as a test
on the target.

Source: `command/game/gamecommandbaseclass` lines 244-266, script SHA-256
`75f366ca597f77a8e4b506fa8d7b214171cfdbb8d913fa12aa685d72a0b3256b`.

## Sources

Extraction `2012.09.19.0001`. `csv/gameCommand.csv` is 378889 bytes, SHA-256
`775aa8062aebc9f394c97cb634b3a75d687ff03063c849b95333a6bce8032811`, matching
[`tables.json`](../manifests/tables.json). Column N is the Nth value after the
row id. Class paths come from
[`staticactor_class_paths.json`](../manifests/staticactor_class_paths.json).
1610 of the 1611 rows have a class path.

## What is not established

- Server-side use of any of these columns.
- The unit of the range columns and the meaning of -1.
- Whether column 67 is a radius and what it is centred on.
- The class of the one row without a class path.
