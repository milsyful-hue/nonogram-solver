# Nonogram solver — BP-guided exact line DP + deterministic DFS

[![bounty][b1]][bounty] [![rank][b2]][bounty] [![reward][b3]][bounty]

[b1]: https://make.fun/badge/nonogram-solver-01-run-20261202.svg
[b2]: https://make.fun/badge/nonogram-solver-01-run-20261202/milsyful-hue/nonogram-solver/rank.svg
[b3]: https://make.fun/badge/nonogram-solver-01-run-20261202/milsyful-hue/nonogram-solver/reward.svg
[bounty]: https://make.fun/bounty/nonogram-solver-01-run-20261202?utm_source=github&utm_medium=readme&utm_campaign=nonogram-solver-01-run-20261202

`node main.ts` (Node 22, no deps) answers 10 nonograms in one run. Exact
forward/backward line DP propagates forced cells; belief propagation scores
cells once at the root; a deterministic DFS branches on the most confident
unknown cell under a work-based node budget (no wall clock), so two runs are
byte-identical. Practice: 600,000/1,000,000 (6/10) in ~13 s; house baseline
`line-guess` scores 200,000.
