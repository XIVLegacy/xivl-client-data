# Materia sheet fit columns

Columns `42` to `79` of `materia.csv` are booleans that say which equipment a
materia row suits. [`derived/materia.csv`](../derived/materia.csv) exports them
as `materia_col_42` to `materia_col_79`. [Materia](materia.md) owns the other
columns.

The meanings come from the client's `isMateriaFitItemEquipPoint` method,
recorded in `xivl-client-scripts:docs/materia-meld-fit-and-fee.md`. They
describe the client test, not server admission.

## Sources

| Member | SHA-256 |
|---|---|
| `csv/materia.csv` | `1DD9AF2B7A8C2C2F63221AAEEFF412C8050E0941A6C530317C3C644F36D91675` |
| `csv/equipment.csv` | `ACB958EF75422726F84DE5A087B5F335EBE148AA5C3C754E7F8B8E26F6084B9B` |
| `csv/itemData.csv` | `F17193D832B375761CD01A37B25FF7D2C2947967DDC5BA4C2B16C0507D422912` |
| `csv/xtx_itemKind.csv` | `FC5025B6C227F03C57D503717798649CE5BCC7A03ED6D34AC273479E96D68937` |
| `csv/xtx_text_paramName.csv` | `AEBCA8A881055ECF060A03347300A3107294951B8D11F7B0C2EAF5BA4D60C0BA` |

All are pinned by [tables.json](../manifests/tables.json), extraction
`2012.09.19.0001`. Column numbers are zero-based after the row ID.

## Column meanings

A weapon column is selected by item-data column `40` (item kind). An armor
column is selected by equipment column `69` (equip point).

| Column | Label used below | Selector | Equipment |
|---:|---|---|---|
| 42 | head | point `9` | head armor |
| 43 | body | points `11, 42, 43` | body armor |
| 44 | hands | point `14` | hand armor |
| 45 | legs | points `13, 44` | leg armor |
| 46 | feet | point `15` | foot armor |
| 47 | waist | point `16` | waist armor |
| 48 | PUG | kind `5005` | pugilist arm |
| 49 | GLA | kind `5006` | gladiator arm |
| 50 | MRD | kind `5009` | marauder arm |
| 51 | LNC | kind `5014` | lancer arm |
| 52 | ARC | kind `5013` | archer arm |
| 53 | SHD | kind `5003` | shield |
| 54 | CNJ1 | kind `5107` | conjurer arm |
| 55 | CNJ2 | kind `5108` | two-handed conjurer arm |
| 56 | THM1 | kind `5105` | thaumaturge arm |
| 57 | THM2 | kind `5106` | two-handed thaumaturge arm |
| 58 | CRP-P | kind `6003` | carpenter primary tool |
| 59 | BSM-P | kind `6005` | blacksmith primary tool |
| 60 | ARM-P | kind `6007` | armorer primary tool |
| 61 | GSM-P | kind `6009` | goldsmith primary tool |
| 62 | LTW-P | kind `6011` | leatherworker primary tool |
| 63 | WVR-P | kind `6013` | weaver primary tool |
| 64 | ALC-P | kind `6015` | alchemist primary tool |
| 65 | CUL-P | kind `6017` | culinarian primary tool |
| 66 | MIN-P | kind `6103` | miner primary tool |
| 67 | BTN-P | kind `6105` | botanist primary tool |
| 68 | FSH-P | kind `6107` | fisher primary tool |
| 69 | CRP-S | kind `6004` | carpenter secondary tool |
| 70 | BSM-S | kind `6006` | blacksmith secondary tool |
| 71 | ARM-S | kind `6008` | armorer secondary tool |
| 72 | GSM-S | kind `6010` | goldsmith secondary tool |
| 73 | LTW-S | kind `6012` | leatherworker secondary tool |
| 74 | WVR-S | kind `6014` | weaver secondary tool |
| 75 | ALC-S | kind `6016` | alchemist secondary tool |
| 76 | CUL-S | kind `6018` | culinarian secondary tool |
| 77 | MIN-S | kind `6104` | miner secondary tool |
| 78 | BTN-S | kind `6106` | botanist secondary tool |
| 79 | FSH-S | kind `6108` | fisher secondary tool |

The craft primaries are columns `58` to `65`, the gathering primaries `66` to
`68` and the secondary tools `69` to `79`. No column names an accessory.

## Fit by materia row

Rows with identical columns are grouped. Parameter names follow the order of
the rows, from materia columns `4` and `21`. Rows `0` and `57` have no true
column.

| Materia rows | Parameters | Suits |
|---|---|---|
| 1 | HP | body, hands, legs, feet, waist, SHD |
| 2 | MP | head, body, legs, waist, PUG, ARC, CNJ1, THM1 |
| 3 | HP + MP | legs, SHD |
| 4 | Strength | hands, PUG, GLA, MRD, LNC, BSM-P, ARM-P, BTN-P |
| 5 | Vitality | body, GLA, MRD, ARC, CNJ1, CNJ2, CRP-P, ARM-P, LTW-P, MIN-P |
| 6 | Dexterity | hands, PUG, GLA, MRD, LNC, ARC, CRP-P, GSM-P, WVR-P, FSH-P |
| 7 | Intelligence | head, PUG, THM1, THM2, GSM-P, LTW-P, ALC-P, BTN-P |
| 8 | Mind | head, GLA, ARC, CNJ1, CNJ2, THM1, THM2, BSM-P, WVR-P, CUL-P, MIN-P |
| 9 | Piety | body, LNC, ARC, CNJ1, CNJ2, THM1, THM2, ALC-P, CUL-P, FSH-P |
| 10 to 15, 32, 52 to 54 | Strength + Vitality, Strength + Dexterity, Vitality + Dexterity, Intelligence + Mind, Intelligence + Piety, Mind + Piety, Critical Hit Rating, Poison Resistance, Stun Resistance, Sleep Resistance | legs |
| 16 to 21 | Fire Magic Potency, Ice Magic Potency, Wind Magic Potency, Earth Magic Potency, Lightning Magic Potency, Water Magic Potency | feet, PUG, CNJ2, THM2 |
| 22 to 27 | Fire Resistance, Ice Resistance, Wind Resistance, Earth Resistance, Lightning Resistance, Water Resistance | body, waist, SHD, all secondary tools |
| 28 | Attack Power | hands, MRD, LNC |
| 29 | Accuracy | hands, PUG, GLA, MRD, LNC, ARC |
| 30 | Attack Magic Potency | feet, CNJ2, THM2 |
| 31, 68 | Magic Accuracy, Healing Magic Potency | head, CNJ1, THM1 |
| 33 | Critical Hit Attack Power | body, MRD, LNC, ARC |
| 35 | Magic Critical Hit Potency | hands, CNJ2, THM2 |
| 36 | Parry | hands, GLA, MRD, LNC, CNJ2, THM2 |
| 37 to 39 | Gathering, Perception, Output | all gathering primaries |
| 40 to 42 | Craftsmanship, Magic Craftsmanship, Control | all craft primaries |
| 43 | Evasion | body, feet |
| 44 | Magic Evasion | head, feet |
| 45 | Defense | body, SHD |
| 47, 55, 56, 84 | Slow Resistance, Bind Resistance, Heavy Resistance, Healing Magic Potency + MP | feet |
| 48, 49, 86 to 88 | Petrification Resistance, Paralysis Resistance, Enfeebling Magic Potency, Block Rate, Store TP + Accuracy | hands |
| 50, 51, 85 | Silence Resistance, Blind Resistance, Enhancement Magic Potency | head |
| 61 | Enmity | waist, GLA, MRD |
| 62 | Enmity | waist, CNJ1, THM1 |
| 82, 83 | Critical Hit Attack Power + HP, Magic Critical Hit Potency + MP | waist |

## Materia item levels

The client also refuses a materia whose item level is above the equipment's
item level (item-data column `47`). The catalog items named by materia columns
`0` to `3` have these levels in every row that names items.

| Materia column | Quality range | Item level | Lowest equipment item level |
|---:|---|---:|---:|
| 0 | 0 to 3 | 1 | 1 |
| 1 | 4 to 7 | 31 | 31 |
| 2 | 8 to 11 | 41 | 41 |
| 3 | 12 to 15 | 41 | 41 |

Item-data column `140` of each named item equals its materia row ID, except
that the four items of row `57` hold `56`.

## Equipment coverage

Equipment column `138` is the bind permission that the client also requires.
It is true for 1683 rows: 282 weapon-range rows and 1401 armor-range rows.
Each of them selects a fit column above.

A further 2238 rows select a fit column but have bind permission false.

## Not established

- Whether the server uses these columns.
- Any success rate, catalyst or stacking rule. The booleans encode fit only.
