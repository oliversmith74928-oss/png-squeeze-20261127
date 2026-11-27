# PNG Squeeze

Lossless PNG recompressor for screenshots — a make.fun `png-squeeze-01` entry.

It decodes each 1280×720 RGBA screenshot, picks the smallest exact representation
(palette, grey, grey+alpha, RGB or RGBA, with a tRNS key when possible), chooses
per-row PNG filters by minimum-sum and brute-force trial compression, and deflates
at level 9 with Node's built-in zlib. One run answers all 8 instances of a set.

[![make.fun](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/oliversmith74928-oss/png-squeeze-20261127/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/oliversmith74928-oss/png-squeeze-20261127/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
