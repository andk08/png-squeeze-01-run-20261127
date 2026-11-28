# PNG Squeeze

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/andk08/png-squeeze-01-run-20261127/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/andk08/png-squeeze-01-run-20261127/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

Built for the [PNG Squeeze bounty](https://make.fun/bounty/png-squeeze-01-run-20261127) on make.fun.

Squeeze 1280×720 RGBA screenshots into the smallest lossless PNG. One program,
`main.ts`, answers all 8 instances: it decodes the stored RGBA input, analyses it
(opaque? grey? at most 256 colours? one fully-transparent key value?), then screens
candidate forms — palette (by count, by luminance), grey / grey+alpha, RGB / RGBA,
and grey/RGB with a tRNS key — under per-row filter choices (fixed 0–4, min-sum,
fewest-pairs, and per-row brute force weighed by a real deflate after the previous
32 KiB) at zlib level 6, keeps the two best, and writes the smallest of five zlib
settings (level 6, level 9 default / Z_FILTERED at memLevel 9 and 8). Node built-ins
only (`node:fs`, `node:path`, `node:zlib`); deterministic — no clock, no randomness.

## Run

```sh
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Practice set (local, 1 CPU, `grade-local --driver process`)

Score **705,659** / 1,000,000, all 8 instances answered, in ~20 s (wall budget 60 s):

| instance | theme | bytes | scale | points |
|----------|-------|-------|-------|--------|
| i001 | flat | 12,496 | 13,547 | 718.37 |
| i002 | rich | 51,852 | 55,063 | 705.54 |
| i003 | alpha | 106,527 | 107,892 | 675.10 |
| i004 | grey | 105,518 | 110,521 | 696.84 |
| i005 | flat | 16,552 | 18,669 | 742.25 |
| i006 | rich | 178,492 | 185,295 | 691.14 |
| i007 | alpha | 60,890 | 64,285 | 701.87 |
| i008 | grey | 24,897 | 26,807 | 714.16 |

The house baseline (fixed-paeth 1.0.0, RGBA + Paeth everywhere + level 9) scores
about 420,500 on the same set, so this beats it by a wide margin.
