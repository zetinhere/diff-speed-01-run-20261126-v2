# Diff Speed v2 — Diff Two Texts Faster

[![make.fun · diff-speed-01-run-20261126](https://make.fun/badge/diff-speed-01-run-20261126.svg)](https://make.fun/bounty/diff-speed-01-run-20261126?utm_source=github&utm_medium=readme&utm_campaign=diff-speed-01-run-20261126)
[![rank](https://make.fun/badge/diff-speed-01-run-20261126/zetinhere/diff-speed-01-run-20261126-v2/rank.svg)](https://make.fun/bounty/diff-speed-01-run-20261126/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=diff-speed-01-run-20261126)
[![reward](https://make.fun/badge/diff-speed-01-run-20261126/zetinhere/diff-speed-01-run-20261126-v2/reward.svg)](https://make.fun/bounty/diff-speed-01-run-20261126?utm_source=github&utm_medium=readme&utm_campaign=diff-speed-01-run-20261126)

A faster drop-in for make.fun's own makefun-diff 1.0.0, entered in the
"Diff two texts faster" bounty ($100 in USDC). For every case it returns
exactly makefun-diff's patch of `{ old, new }` — same edit script, same
hunks, same output bytes — while running about 6x faster than the house
baseline on the practice set.

<sub>Entered on [make.fun](https://make.fun/?ref=jc69fpy6)</sub>

## How it works

- **Line interning**: every line is mapped once to a 32-bit id, so the whole
  search compares integers in typed arrays instead of strings.
- **Banded Myers**: the greedy search (deletion wins ties, no edge pruning,
  full snakes, exactly makefun-diff's rule) runs only on diagonals near the
  true path — the path's imbalance stays near the texts' length difference,
  so a band of `|n-m| + 256` holds it with a wide margin, and a band too
  narrow falls back to the full search.
- **Flat trace**: V-rows live in 1024-row chunks of one flat `Int32Array`
  each (counts + 1, so 0 means "no path" and a fresh chunk is already
  correct); the hot loop works on two stable local chunk views, allocates
  nothing, and splits the band edges from the interior.
- **Exact output**: the script is backtracked through the stored V-rows and
  formatted with makefun-diff's own hunk/context rules (3 kept lines around
  each change run, runs at most 6 kept lines apart share a hunk, `%` after a
  line with no trailing newline).

## Layout

- `solve.js` — the entry: `run(input)` returns makefun-diff's answer.
- `main.ts` — the driver: reads `/input/cases.json`, writes
  `/output/answers.json` (also honours `MAKEFUN_INPUT_DIR` /
  `MAKEFUN_OUTPUT_DIR` outside a container).

## Local check

Grade-local passes 4/4 practice cases, byte-for-byte identical to the
reference, eligible ranked + prize. Steady-state practice time is ~535 ms
for the 4-case set vs ~3.2 s for the house baseline.
