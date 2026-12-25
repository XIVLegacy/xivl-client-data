# Movie subtitle columns

The `_movie` sheet holds the subtitles of the title screen movie. Columns 4
and 5 are the start and end time of each line. This `client_extraction` finding
records the columns for build `2012.09.19.0001`. The player, its start and its
end are in
[xivl-decomp:docs/resource/vfx-qix-remainder-and-movie-player.md](https://github.com/XIVLegacy/xivl-decomp/blob/main/docs/resource/vfx-qix-remainder-and-movie-player.md#subtitles-and-pause).

## Columns

The extraction `_movie.csv` has 22 data rows below a header row and a type row.
Each row has its key, 1 to 22, in the first cell and logical columns 0 to 6. No
cell is empty.

| Column | Type | Content |
| ---: | --- | --- |
| 0 | `str` | Japanese text |
| 1 | `str` | English text |
| 2 | `str` | German text |
| 3 | `str` | French text |
| 4 | `u32` | Start time |
| 5 | `u32` | End time |
| 6 | `str` | Chinese text |

The languages are read from the text itself. MEASURED for the types and counts.

## Client use

STATIC. The `PhaseDemo` update `0x006A8250` takes the rows in order. It
multiplies the playback position by 0.001 and by 0.01 and truncates the result
to an integer `t`.

- The line is shown once `t` is above column 4 (`0x006A83BD..0x006A83C6`).
- The next row is taken once `t` is above column 5 (`0x006A8360..0x006A839B`).

INFERRED: the unit of both columns is a tenth of a second, because the player
reports microseconds. The values fit that unit. They run from 418 to 4234, or
41.8 to 423.4 seconds, and the header of the installed movie
`data/8A/D0/00/00.DAT` declares a play duration of 442.5 seconds with its
preroll.

## Row times

MEASURED. Column 5 is above column 4 in every row, and column 4 rises from row
to row. One pair overlaps: row 20 ends at 4125 and row 21 starts at 4124. The
client holds one row at a time, so row 21 appears after row 20 has ended.

## Reproduction

Run `xivl extract <install> --output <dir>` from
[xivl-tools](https://github.com/XIVLegacy/xivl-tools) and read `_movie.csv`,
SHA-256
`eb6777d30ce0e0c1fd32ade8b5304a51b897555284045abf2b9a4e49d5fd3c82`. Skip the
first two rows and compare the integers of logical columns 4 and 5. The sheet
text is not reproduced here.
