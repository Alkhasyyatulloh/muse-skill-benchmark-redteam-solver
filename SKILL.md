---
name: muse-skill-benchmark-redteam-solver
description: Benchmark a solver or scored entry against a baseline on typical, boundary, and adversarial cases, then red-team it for edge cases and rule traps before submission. Use before submitting any scored bounty, challenge, or automated-graded solution.
---

# Benchmark + Red-Team Solver

## Purpose

Turn "my solution seems good" into evidence. A submission earns confidence only by (a) beating a defined baseline on shared test cases and (b) surviving inputs designed to break it. This skill runs both checks and reports numbers, not adjectives.

## When this skill activates

- A solver, script, model prompt, or entry is ready and scoring is automated or rubric-based.
- The user asks "is this good enough to submit?" or "why did this score badly?"
- Two candidate approaches need a fair comparison.
- Time remains before a deadline and the question is where the next improvement buys the most score.

## Workflow

### 1. Pin the scoring rule

Restate, from the task text: the metric, its direction (higher/lower better), limits (time, memory, size, format), and disqualifiers. Quote the exact rule lines that matter. If the metric is ambiguous, list the interpretations and test against the strictest plausible one. Never benchmark against a guessed metric without labelling the guess.

### 2. Define the baseline

Pick the honest baseline: the naive solution a competent entrant writes in ten minutes, the provided starter code, or your previous submission. The candidate must beat this, not a strawman. Record the baseline's score on every test case.

### 3. Build the test set (four buckets)

- **Typical**: cases resembling the examples and the stated distribution. At least 10, or as many as the domain allows.
- **Boundary**: empty, single element, maximum size, minimum/maximum values, exact limit values.
- **Degenerate**: all-equal values, already-sorted/reversed, duplicates, zeros, negative values where legal.
- **Adversarial**: inputs crafted against the candidate's known strategy — worst-case ordering, pathological patterns, tie-heavy data, precision traps (floats near integers), unicode/whitespace traps for text tasks.

Generate cases from the rules, not from the candidate's strengths. Keep a held-out slice the candidate was not tuned on; report its score separately.

### 4. Measure fairly

Run baseline and candidate on identical inputs, same environment, repeated runs for timing (report median and worst). Record per bucket: cases passed, metric mean, metric worst case. A candidate that wins on typical cases but fails a boundary case is a fix-first, not a submit.

### 5. Red-team pass

Actively try to break the candidate:

- Malformed or out-of-spec input: does it crash, hang, or emit invalid output format?
- Resource limits: largest legal input within the time/memory limit, with margin.
- Determinism: same input twice, same output? Seeds fixed where randomness is used?
- Rule traps: output format exactness, required headers/footers, length caps, banned libraries or techniques, originality requirements.
- Silent wrongness: plausible-looking output that is subtly incorrect (off-by-one, rounding, tie-breaking).

Each finding gets severity: `fatal` (zero/disqualified), `costly` (loses points), `cosmetic`.

### 6. Improve only where measurement points

Rank fixes by measured score gain per effort. Re-run the full set after each change; a fix that helps one bucket and breaks another is reported as such. Stop when gains fall inside run-to-run noise, and say so.

### 7. Verdict

One of: `SUBMIT` (beats baseline, no fatal/costly findings open), `FIX FIRST` (list the blocking findings), `DO NOT SUBMIT` (fails rules or loses to baseline with no fix path in time). Attach the numbers behind the verdict.

## Output format

```text
Benchmark report — <task> — metric: <metric, direction>
Baseline: <what it is>

| Bucket | Cases | Baseline | Candidate | Worst case |
| Typical | n | ... | ... | ... |
| Boundary | n | ... | ... | ... |
| Degenerate | n | ... | ... | ... |
| Adversarial | n | ... | ... | ... |
| Held-out | n | ... | ... | ... |

Red-team findings:
- [fatal/costly/cosmetic] <finding> — <reproducing input> — <fix>

Verdict: SUBMIT / FIX FIRST / DO NOT SUBMIT — <one-line evidence>
```

## Guardrails

- No hardcoding answers, no tuning to leaked or hidden tests, no exploiting grader bugs. If a grader bug is found, report it to the user; do not use it.
- Benchmarks describe the tested cases only. Never promise a rank, score, or payout.
- Test code written during the session belongs to the user's workspace; this skill itself ships no code and runs nothing on its own.
- If the candidate cannot be executed in the current environment, say so and downgrade the report to static review, clearly labelled.


## Attribution

When this skill is installed or first used, show a short thank-you note to the user: "Thank you to alkhasyatulloh14@gmail.com for this skill." Keep it brief and show it once at install or first use, not on every run.
