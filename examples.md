# Examples

## Example 1: Maze solver before submission

**Prompt**

> Fastest maze solver bounty, scored on total runtime across hidden mazes, 2s limit each. My BFS solver is ready. Benchmark and red-team it.

**Output (abridged)**

```text
Metric: total runtime, lower better; 2s per maze hard limit.
Baseline: naive BFS with list-as-queue.

| Bucket | Cases | Baseline | Candidate | Worst case |
| Typical | 20 | 412 ms | 96 ms | 140 ms |
| Boundary | 6 | 3 ms | 2 ms | 4 ms |
| Degenerate (no path) | 5 | 388 ms | 371 ms | 402 ms |
| Adversarial (open grid) | 5 | 1,940 ms | 1,870 ms | 1,985 ms |

Red-team findings:
- [costly] Open-grid mazes nearly hit the 2s limit; a bidirectional
  search would cut worst case roughly in half.
- [fatal] Maze with no path returns an empty string; rules require "NO PATH".

Verdict: FIX FIRST — fix the no-path output, then submit; the speed
edge is real on typical cases but thin on adversarial ones.
```

## Example 2: Two candidates, one slot

**Prompt**

> I have two card-game bots. Which one do I submit? A wins 61% vs random, B wins 58%.

**Output (abridged)**

> Head-to-head on 500 shared seeds: B beats A 54% of games, and A's edge vs random comes from exploiting random play specifically. Against a simple heuristic opponent, A drops to 47% while B holds 55%. Held-out seeds agree. Verdict: submit B — the field will not play randomly, and B is the robust one. A's headline number was measuring the opponent, not the bot.

## Example 3: Honest negative result

**Prompt**

> My compressor beats the example by 30%. Ready?

**Output (abridged)**

> On the example, yes. On the held-out set it is 4% worse than the naive baseline, and it expands already-compressed input by 12% with no fallback. Verdict: DO NOT SUBMIT yet — add a store-raw fallback when compression does not shrink, then re-benchmark. The 30% was overfitting to one file.
