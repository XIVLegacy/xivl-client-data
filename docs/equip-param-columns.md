# EquipParam columns

`EquipParam` is a packed table with one row per gear model number. The client
uses it to hide parts of worn gear and to select morph shapes. It is not an SSD
sheet and `xivl extract` does not write it. This `client_extraction` finding
records the block and the values of the columns the client reads, for build
`2012.09.19.0001`. The reader and the full rule are in
[xivl-decomp:docs/actor/equipment-part-hiding.md](https://github.com/XIVLegacy/xivl-decomp/blob/main/docs/actor/equipment-part-hiding.md).

## Block

MEASURED. The block is in `client/chara/pc/cmn/0001`, 113264 bytes, SHA-256
`3f71c608e46d616e78883acd262190366085ef2bc587b8ae48cc4538f573c929`, at file
offset `0x2AE8`. It has 94212 bytes. Multi-byte fields are big-endian.

| Offset | Field | Value |
| ---: | --- | ---: |
| `0x00` | version byte | 2 |
| `0x04` | u16 row count | 999 |
| `0x06` | u16 row stride in bytes | 94 |
| `0x08` | u16 column count | 296 |
| `0x0A` | one byte per column, its width in bits | |
| `0x132` | rows | |

231 columns are 1 bit wide and 65 are 8 bits wide. A row is a bit stream, most
significant bit first, with no padding between columns. It uses 751 of its 752
bits. Header, widths and rows fill the block exactly.

Columns 0 to 3 hold the text `e001` to `e999` in row order. Row `i`, from 0,
belongs to gear model number `i + 1`. The model number is bits 19:10 of the gear
word.

## Columns the rule reads

The slot is the gear slot whose row the client reads the column from. Bit offset
counts from the start of the row. The value counts cover all 999 rows, and a
range counts all its columns together. Column names are INFERRED labels, because
the block holds none. Values are MEASURED.

| Column | Width | Bit offset | Slot | Use | Value counts |
| --- | ---: | ---: | --- | --- | --- |
| `0x04` | 1 | 32 | `top` | Admits the overlap and cover rules | 0: 928, 1: 71 |
| `0x05` | 8 | 33 | `top` | Lower edge mode | 0: 938, 1: 25, 2: 12, 3: 24 |
| `0x09..0x0B` | 8 | 65 | `top` | Limit for glove mode 1, 2, 3 | 0: 2830, 2: 124, 4: 43 |
| `0x0C` | 8 | 89 | `top` | Limit for headgear | 0: 943, 2: 40, 4: 16 |
| `0x0D` | 8 | 97 | `top` | Limit for the `dwn` skirt | 0: 942, 2: 6, 4: 51 |
| `0x13..0x15` | 1 | 145 | `top` | Shapes `pcb`, `pcr`, `pcl` | 0: 2980, 1: 17 |
| `0x16` | 1 | 148 | `top` | Shape `blt`, with column `0x5C` | 0: 992, 1: 7 |
| `0x25..0x2C` | 1 | 163 | `top` | 0 hides object `dwn`, `glv`, `pch`, `met`, `inr`, `nek`, `wrl`, `wrr` | 0: 198, 1: 7794 |
| `0x35..0x39` | 1 | 179 | `top` | 0 hides attribute `lpd`, `pcb`, `pcr`, `pcl`, `blt` | 0: 40, 1: 4955 |
| `0x4E` | 1 | 204 | `dwn` | Admits the `dwn` rules | 0: 955, 1: 44 |
| `0x4F` | 8 | 205 | `dwn` | Skirt mode | 0: 993, 1: 4, 2: 1, 3: 1 |
| `0x53..0x55` | 8 | 237 | `dwn` | Limit for boot mode 1, 2, and 3 or 4 | 0: 2940, 2: 51, 4: 6 |
| `0x56` | 8 | 261 | `dwn` | Skirt height | 1: 995, 3: 4 |
| `0x5C` | 1 | 309 | `dwn` | Admits shape `blt` | 0: 974, 1: 25 |
| `0x61` | 1 | 314 | `dwn` | 0 hides object `sho` | 0: 4, 1: 995 |
| `0x71` | 1 | 330 | `glv` | Admits the `glv` rules | 0: 946, 1: 53 |
| `0x72` | 8 | 331 | `glv` | Glove length mode | 0: 954, 1: 20, 2: 15, 3: 10 |
| `0x76` | 8 | 363 | `glv` | Glove height | 1: 967, 3: 32 |
| `0x7F..0x80` | 1 | 414 | `glv` | 0 hides object `wrl`, `wrr` | 0: 73, 1: 1925 |
| `0x81..0x84` | 1 | 416 | `glv` | 0 hides object `idl`, `idr`, `ril`, `rir` | 0: 129, 1: 3867 |
| `0x8D..0x8E` | 1 | 428 | `glv` | 0 disables `b_top_sode_l`, `b_top_sode_r` | 0: 18, 1: 1980 |
| `0x92` | 1 | 433 | `sho` | Admits the `sho` rules | 0: 945, 1: 54 |
| `0x93` | 8 | 434 | `sho` | Boot length mode | 0: 945, 1: 22, 2: 14, 3: 10, 4: 8 |
| `0x97` | 8 | 466 | `sho` | Boot height | 0: 1, 1: 959, 3: 39 |
| `0xAF` | 1 | 532 | `pch` | Admits the `pch` rule | 0: 813, 1: 186 |
| `0xC6` | 1 | 583 | `met` | Admits the `met` rules | 0: 917, 1: 82 |
| `0xC7` | 8 | 584 | `met` | Hair mode | 0: 936, 1: 2, 2: 35, 3: 1, 4: 23, 5: 2 |
| `0xC8` | 8 | 592 | `met` | Neck cover | 0: 984, 1: 15 |
| `0xCB` | 8 | 616 | `met` | Headgear height | 0: 3, 1: 980, 3: 16 |
| `0xD1` | 1 | 664 | `met` | Shape `eri` | 0: 994, 1: 5 |
| `0xEC` | 1 | 691 | `met` | 0 hides object `nek` | 0: 20, 1: 979 |
| `0xED..0xF2` | 1 | 692 | `met` | 0 hides object `eal`, `ear`, three model variants in turn | 0: 184, 1: 5810 |
| `0x104` | 1 | 715 | `met` | 0 hides attribute `mim` | 0: 22, 1: 977 |
| `0x105` | 1 | 716 | `met` | 0 hides attribute `top` | 0: 40, 1: 959 |
| `0x111..0x11E` | 1 | 728 | `met` | 0 disables a `b_hir_ke_` group | 0: 612, 1: 13374 |

The table covers 75 columns. The rule does not read the other 217 columns after
the row text. 11 of those vary between rows, and no reader of them is recorded.

## Reproduction

Read the file, check its SHA-256 and take 94212 bytes at `0x2AE8`. Unpack each
row with the width bytes and count the values by column. The rows themselves are
not reproduced here.
