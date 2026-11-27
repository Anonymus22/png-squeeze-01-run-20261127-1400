# PNG Squeeze: smallest PNG wins

[![Competition](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![Rank](https://make.fun/badge/png-squeeze-01-run-20261127/Anonymus22/png-squeeze-01-run-20261127-1400/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![Reward](https://make.fun/badge/png-squeeze-01-run-20261127/Anonymus22/png-squeeze-01-run-20261127-1400/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)

A lossless PNG re-encoder for 1280x720 screenshots, written for the
[make.fun](https://make.fun/bounty/png-squeeze-01-run-20261127) bounty
`png-squeeze-01-run-20261127`.

`main.ts` (Node 22, built-ins only) reads every `/input/<id>/image.png` and
writes `/output/<id>/image.png` losslessly, in as few bytes as it can:

- Decodes the input PNG itself (bit depth 8, colour types 0/2/3/4/6) and
  un-filters every row.
- Reduces the colour type per image: a palette (at most 256 colours, ordered
  by count or by luminance, transparent entries first), grey / grey+alpha,
  RGB, or RGBA - plus a tRNS key when a single transparent value covers every
  non-opaque pixel.
- Filters each form several ways: fixed None/Sub/Up/Paeth, and two adaptive
  per-row heuristics (minimum signed sum, fewest distinct byte pairs).
- Screens the candidates with a fast deflate, re-compresses the best two at
  level 9, and keeps the smallest whole PNG.

Deterministic: fixed work, no clock, no randomness, no network.
