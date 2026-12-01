# tiny-checkers-engine

A checkers engine in under 4 KB of Python, entered in the
[make.fun tiny-checkers bounty](https://make.fun/c/tiny-checkers-01-run-20261201).

![bounty](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)
![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/HMJ1992/tiny-checkers-engine/rank.svg)
![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/HMJ1992/tiny-checkers-engine/reward.svg)

`main.py` is the whole engine: negamax with alpha-beta and a principal-variation
search, a transposition table, quiescence over the captures the rules force, and a
material-plus-position evaluation (advancement, back rank, edges, mobility).
Standard library only, budgeted by nodes, deterministic.

MIT licensed.
