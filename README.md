# Minimum Spanning Tree Blitz — Fastest Solver

Entry for [Minimum Spanning Tree Blitz](https://make.fun/c/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa)
on make.fun.

## Problem

For every `/input/<id>.in`, write `/output/<id>.out` with the exact total
weight of a minimum spanning tree, or `-1` if the graph is disconnected.
Input: first line `n m`, then `m` lines `u v w` with 0-based vertices and
`0 <= w < 2^62` (tests: `n <= 50000`, `m <= 100000`, `m` may be 0;
`n = 1, m = 0` answers `0`). Self-loops and parallel edges are handled;
the total can exceed 64 bits and is printed exactly (Python int).

## Design

Kruskal, with every edge packed into a single integer
`(w << 2b) | (u << b) | v`, where `b` is the bit length of `n - 1`.
Sorting plain ints is far cheaper than sorting `(w, u, v)` tuples, and
unpacking inside the union-find scan is just two shifts and a mask.
Union-find uses path halving + union by size, and the scan stops the
moment `n - 1` edges are taken (big win on dense and equal-weight
graphs). Parsing is `map(int, data.split())`, the fastest stdlib option;
a cheap header peek answers `n <= 1` and `m < n - 1` without parsing.

Heap Prim and tuple Kruskal were benchmarked against this design on
sparse, dense, equal-weight and disconnected graphs at the size limits;
packed Kruskal won every case, so no density-based hybrid is used.

Standard library only, per competition rules.

## Timing

Local, Python 3.12, end-to-end parse + solve, interleaved A/B medians at
`n = 50000, m = 100000` unless noted (shared CPU, so treat as relative):

| Case | Packed Kruskal (this) | Tuple Kruskal | Heap Prim |
| --- | ---: | ---: | ---: |
| Sparse, `w < 2^62` | ~195–240 ms | ~272–326 ms | ~417–480 ms |
| Dense `n = 450, m = 100000` | ~124–214 ms | ~206–317 ms | ~192–306 ms |
| Equal weights | ~137–198 ms | ~252–296 ms | ~352–517 ms |
| Disconnected | ~178–193 ms | ~277–296 ms | ~288–321 ms |

## Verification

Checked against an independent O(n^2) Prim reference (adjacency matrix,
no heap): 600 random small graphs plus edge cases (`n = 1, m = 0`;
`m = 0` disconnected; zero weights; self-loops only; parallel edges;
weights at `2^62 - 1` with a sum beyond 64 bits), and end-to-end
multi-file `/input` → `/output` runs. All matched.

Complexity: `O(m log m)` dominated by the C-level int sort; the
union-find scan is near-linear and usually exits early. Memory is a few
lists of at most `3m` ints.

## Run

```sh
python3 main.py            # processes every /input/*.in
python3 main.py <id>       # optional: process a single /input/<id>.in
```

## License

MIT — see `LICENSE`.

[![make.fun · u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa](https://make.fun/badge/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa.svg)](https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa)
[![rank](https://make.fun/badge/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa/Siriusbounty/mst-solverbatch14-20261214/rank.svg)](https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa)
[![reward](https://make.fun/badge/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa/Siriusbounty/mst-solverbatch14-20261214/reward.svg)](https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa)
