# Squeeze screenshots into the smallest PNG, 27 November 2026

[![make.fun](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/sinker234/png-squeeze-01-run-20261127-entry-v3/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/sinker234/png-squeeze-01-run-20261127-entry-v3/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)

An entry for [make.fun's "Squeeze screenshots into the smallest PNG, 27 November 2026" bounty](https://make.fun/bounty/png-squeeze-01-run-20261127) ($100 in USDC, 50 paid places).

If you like make.fun, sign up with my referral link: https://make.fun/r/1c94brae (referral code `1c94brae`).

## What it does

`main.ts` (Node 22, no dependencies) reads each 1280×720 screenshot from
`/input/<id>/image.png` and writes a lossless re-encode to
`/output/<id>/image.png`, in as few bytes as it can:

- **Colour reduction**: palette (≤256 colours, transparent entries first),
  grey / grey+alpha, RGB / RGBA, and a tRNS transparent-key form — the form
  and per-row filter are picked by screening with zlib level 6, the scale
  compressor's own method, including per-row brute-force filter choice.
  The screen evaluates all filter choices for a form in a single row pass
  (the five trial rows are built once per row and shared).
- **Own deflate**: a DP optimal parser over a hash-chain matcher that keeps
  every (length-symbol, distance) option via segmented match records
  (a shorter-but-closer match inside a length symbol's range is no longer
  dropped), 4-byte match extension, a 131k-bucket hash table, one cheap lazy
  pass (chain 64) to learn the dynamic-Huffman cost model, DP chain depth
  768, and a block-size sweep (64K / 256K / 1M) at encode time, keeping the
  smallest actual stream. Once a match of length ≥ 64 is found the
  remaining chain is capped at 24 candidates: a 64+ match is already near
  optimal for the DP, and walking the rest of the chain costs ~1.4B steps
  a set for almost nothing.
- **Deterministic**: fixed work budgets, no clock reads, no randomness —
  two executions write byte-identical outputs. One run over the practice
  set of 8 takes ~37 s CPU (~36 s wall) on this VM (limit 60 s).

This is v3 of the entry. v2 (734,177) is at
[sinker234/png-squeeze-01-run-20261127-entry-v2](https://github.com/sinker234/png-squeeze-01-run-20261127-entry-v2);
v1 (722,636) is at
[sinker234/png-squeeze-01-run-20261127-entry](https://github.com/sinker234/png-squeeze-01-run-20261127-entry).
v3 trades 1,836 points vs v2 for a run that actually finishes: v2's
~45 s run timed out on the grader (`run_completes` failed), leaving no
live ranked entry, while v3 runs in ~36 s wall.

## Practice-set score (kit's official scorer)

| instance | theme | bytes | scale | points |
|----------|-------|------:|------:|-------:|
| i001 | flat | 12,101 | 13,547 | 737.8 |
| i002 | rich | 49,698 | 55,063 | 731.6 |
| i003 | alpha | 97,936 | 107,892 | 728.2 |
| i004 | grey | 97,817 | 110,521 | 743.3 |
| i005 | flat | 16,274 | 18,669 | 752.2 |
| i006 | rich | 172,419 | 185,295 | 713.0 |
| i007 | alpha | 59,366 | 64,285 | 717.7 |
| i008 | grey | 24,060 | 26,807 | 735.0 |

**Score: 732,341** (mean 732.3 points; every instance answered exactly and
below its scale size, which alone scores 666.7). The house baseline is
make.fun's own fixed-paeth 1.0.0.

## Run it

```sh
MAKEFUN_INPUT_DIR=<kit>/practice/input \
MAKEFUN_OUTPUT_DIR=/tmp/pngexp/out1 \
node main.ts
```

then score the outputs with the kit's official scorer:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/pngexp/out1 \
MAKEFUN_REFERENCE_DIR=<kit>/practice/reference \
MAKEFUN_SCORES_DIR=/tmp/pngexp/scores1 \
node <kit>/program/scorer/score.ts
```

## Verification (practice set, this commit)

- Official scorer: **732,341**, `passed: 1`, `answered: 8/8`, every
  instance exact.
- Determinism: two full runs write byte-identical outputs (checked with
  `cmp` on all 8 instances).
- Runtime: ~37 s CPU / ~36 s wall for the set of 8 on this VM (limit 60 s).
- vs v1: +9,705 points (722,636 → 732,341). vs v2: −1,836 points
  (734,177 → 732,341) in exchange for finishing inside the wall: v2 was
  rejected at grading for timing out, so its live score was 0.

## Parameter sweep (practice set, official scorer, same VM)

| config | score | CPU |
|--------|------:|----:|
| lazy only (no DP) | 681,853 | ~9 s |
| DP chain 128 | 719,991 | ~28 s |
| DP chain 256 | 725,818 | ~31 s |
| DP chain 384 | 728,798 | ~35 s |
| DP chain 768, lazy 256 (v2) | 734,177 | ~45 s |
| DP chain 768, lazy 64 | 735,355 | ~45 s |
| DP chain 768, lazy 64, 2nd cut at 96 | 733,600 | ~39 s |
| DP chain 768, lazy 64, 2nd cut at 64, cap 48 | 733,092 | ~38 s |
| **DP chain 768, lazy 64, 2nd cut at 64, cap 24 (v3)** | **732,341** | **~37 s** |

Rejected: per-instance chain caps by scale estimate (no time saved,
−1,357 pts); distance-1 run fast-path (no time saved, −500 pts);
chain cuts at good-length 8–32 (−8k to −15k pts); screen without
brute-force filter choice (−3,383 pts, the grey instance alone −23.7).
The second-tier cut is the only lever that bought real time: the
matcher walks ~1.4B chain steps a set, and capping the walk once a
64+ match exists removes the steps that cannot change the parse.
