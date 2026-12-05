# makefun-tiny-checkers

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/lllaaa999/makefun-tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/lllaaa999/makefun-tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A deterministic English draughts (8x8 checkers) engine in <= 4,096 bytes of standard-library Python 3.13, using 36-bit ghost-square bitboards, a quantized 12-hidden-unit 3-bucket dual-perspective Hybrid Pair-NNUE with SWAR accumulators and 2D spatial weight decoding, and iterative-deepening PVS with aspiration windows, transposition tables, capture quiescence, safe ProbCut, RFP3, razoring, futility pruning, IIR, LMR, killer/history-malus ordering, 2-fold repetition, and asymmetric 40-ply draw steering.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 -P -s main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=aa909deh&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
