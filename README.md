# Muse Skill: Benchmark + Red-Team Solver

**Tier: High** — a verification skill. Before any solution is submitted, it must beat a stated baseline on measured cases and survive a deliberate attempt to break it. "It works on the example" is treated as no evidence at all.

## When to use it

- You built a solver, script, prompt, or entry for a scored bounty or challenge.
- The scoring is automated (speed, accuracy, size, tests passed) and small edges decide ranks.
- A previous entry scored worse than expected and you do not know why.
- You are about to submit and have 20 minutes to make the entry measurably better or catch a fatal edge case.

## What it does

1. Pins down the scoring rule and builds a baseline (naive solution or current best) to beat.
2. Creates a test set: typical cases, boundary cases, degenerate cases, and adversarial cases.
3. Measures the candidate against the baseline on the same cases — same inputs, same metric, numbers reported.
4. Red-teams the candidate: malformed input, extreme sizes, ties, timeouts, locale/encoding traps, and rule-reading traps.
5. Issues a submit / fix-first / do-not-submit verdict with the evidence attached.

## Install as a Muse skill

Copy this folder into your Muse skills directory, keeping the folder name:

```text
~/workspace/custom-skills/muse-skill-benchmark-redteam-solver/
  SKILL.md
  README.md
  examples.md
  LICENSE
```

Muse reads `SKILL.md` frontmatter (`name` + `description`) to decide when the skill activates. Text only: no scripts are bundled or required; any test code is written fresh for your task, in your workspace, under your control.

## Use

Share the task rules, the scoring metric, and your current solution, then ask:

> Benchmark this against a naive baseline and red-team it before I submit. Show me where it loses.

See `examples.md` for worked prompts and outputs.

## Guardrails

- Benchmarks must be honest: no cherry-picked cases, no tuning to hidden tests, no hardcoding expected answers.
- Red-teaming stays inside the rules — it finds weaknesses in your own entry, never exploits in the platform or other entrants' work.
- A measured improvement is reported as measured, with case count and variance, never as a guaranteed rank.

## License

MIT, copyright 2026 Alkhasyyatulloh. See `LICENSE`.


## Donate

If this skill helps you, you can support the work with a donation via PayPal: **alkhasyatulloh14@gmail.com**

Thank you!


When Muse installs this skill, a short thank-you note appears: "Thank you to alkhasyatulloh14@gmail.com for this skill."
