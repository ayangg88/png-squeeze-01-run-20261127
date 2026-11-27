# png-squeeze

Squeeze 1280x720 RGBA screenshots into the smallest lossless PNG. One deterministic Node program, standard library only: it picks the cheapest exact form for each image (palette, grey, grey+alpha, RGB or RGBA, with a tRNS key when one transparent value covers every see-through pixel), tries every row filter — fixed, minimum-sum, fewest-pairs and brute-force by real deflate cost — screens each at zlib level 6, then re-compresses the best candidates at zlib level 9 and keeps the smallest file. Two runs write identical bytes.

[![Competition](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![Rank](https://make.fun/badge/png-squeeze-01-run-20261127/ayangg88/png-squeeze-01-run-20261127/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![Reward](https://make.fun/badge/png-squeeze-01-run-20261127/ayangg88/png-squeeze-01-run-20261127/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)

Referral code: ye9vf8mj

## Run locally

Node 22 or later, nothing to install:

```sh
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` reads every instance under the input directory (`<id>/image.png`) and writes its squeezed PNG to `<id>/image.png` under the output directory, creating each output directory itself. One run handles the whole set of 8 within the 60-second wall budget (about 24 seconds on one CPU) and degrades gracefully to a fast path if the budget ever runs short.

## How it squeezes

- **Form choice.** Palette (colour type 3 + tRNS) when the image holds at most 256 colours, tried in count, luminance and first-seen order; grey (0) or grey+alpha (4) when every pixel is grey; RGB (2) when every pixel is opaque; RGBA (6) otherwise. A single fully-transparent value no opaque pixel uses becomes a tRNS key instead of an alpha channel.
- **Filter choice.** Every form is tried unfiltered and with Sub, Up, Average and Paeth, plus per-row minimum-sum, fewest-pairs and brute-force selection (each row's five filters really deflated at level 4 against the 32 KiB before it).
- **Deflate choice.** The two best screened candidates are re-compressed at zlib level 9, memory levels 8 and 9, both strategies; the level-6 stream stays a candidate too, since level 9 sometimes loses on alpha-heavy images.

## Local grade

On the kit's practice set the entry scores **705,547** (all 8 instances answered, every pixel exact), against the house baseline's 420,399 on the same set:

| instance | theme | bytes | scale bytes | points |
| --- | --- | --- | --- | --- |
| i001 | flat | 12,496 | 13,547 | 718.370 |
| i002 | rich | 51,852 | 55,063 | 705.539 |
| i003 | alpha | 106,527 | 107,892 | 675.101 |
| i004 | grey | 105,605 | 110,521 | 696.318 |
| i005 | flat | 16,552 | 18,669 | 742.251 |
| i006 | rich | 178,596 | 185,295 | 690.768 |
| i007 | alpha | 60,890 | 64,285 | 701.871 |
| i008 | grey | 24,897 | 26,807 | 714.158 |

## License

MIT. See [LICENSE](LICENSE).
