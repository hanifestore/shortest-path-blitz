# Shortest Path Blitz — Fastest Solver

[![make.fun · u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6](https://make.fun/badge/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6.svg)](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)
[![rank](https://make.fun/badge/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6/hanifestore/shortest-path-blitz/rank.svg)](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)
[![reward](https://make.fun/badge/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6/hanifestore/shortest-path-blitz/reward.svg)](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)

Entry for the make.fun bounty
**[Shortest Path Blitz: Fastest Solver Wins](https://make.fun/competitions/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)**
— $2 total prize (1st $1.30 / 2nd $0.40 / 3rd $0.30), free entry.
Deadline: 13 Dec 2026, 06:00 WIB (12 Dec 2026, 23:00 UTC).

## What it does

`main.py` (Python 3.13, standard library only) reads one case from
`/input/<id>.in` and writes one answer per query to `/output/<id>.out`:
the exact minimum total weight from `s` to `t`, or `-1` if unreachable.
Input: `N M Q`, then `M` directed edges `u v w` (non-negative integer
weights, parallel edges and self-loops allowed), then `Q` queries `s t`.
Answers are exact integers (they can pass 2^53).

## Method

One shortest-path search per distinct query source, with early stop once
every target of that source is settled:

- **Dial's bucket algorithm** when every edge weight is ≤ 64 — a circular
  array of `max_w + 1` deques replaces the heap (~2× faster than heapq on
  the small-weight case).
- **heapq Dijkstra** with a fresh `[inf]*N` per source when there are few
  sources (lean inner loop: one comparison per edge).
- **heapq Dijkstra** with versioned `dist`/`seen` arrays when there are
  many sources, so a source costs O(reached), never O(N).

## Local verification

- All 4 public kit examples pass byte-identical to the kit references
  (`ex1-brief`, `ex2-edges`, `ex3-single`, `p1-practice`).
- 90 random cross-checks vs an independent naive Dijkstra reference
  (self-loops, parallel edges, zero weights, unreachable, `s == t`,
  weights up to 10^12): 0 mismatches; two runs byte-identical.
- Practice test (`p1-practice`, 13,003 nodes / 27,207 edges / 10,000
  queries, 3 sources): ~125 ms CPU per run on this VM (Python 3.12),
  vs ~125 ms for the plain heapq reference — see `../bench.py` for the
  full synthetic hidden-like stress suite (chain, fan-out, repeated
  pairs, small weights, many sources, no edges, sparse random).
