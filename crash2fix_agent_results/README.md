# Crash2Fix — can AI agents fix real Firefox crash bugs?

20 real crash bugs from Mozilla Firefox. Four agent configurations. 80 runs.

Each agent was given a bug report and a crash stack trace and asked to name the root cause and write a patch. Every patch was then applied to a real mozilla-central checkout at the commit before the official fix, Firefox was rebuilt, and the developers' own test from the fixing commit was run.

## Results

| arm | what changed | fixed | localized |
|---|---|---|---|
| [`arm1_mini_no-chain`](arms/arm1_mini_no-chain/) | mini-swe-agent, bug report + crash stack trace | **10/20** | 12/20 |
| [`arm2_mini_with-chain`](arms/arm2_mini_with-chain/) | mini-swe-agent, + static-analysis method chain | **5/20** | 12/20 |
| [`arm3_claude_no-chain`](arms/arm3_claude_no-chain/) | Claude Code, bug report + crash stack trace | **13/20** | 13/20 |
| [`arm4_claude_with-chain`](arms/arm4_claude_with-chain/) | Claude Code, + static-analysis method chain | **12/20** | 13/20 |

`fixed` = the developers' test went from failing to passing. `localized` = the file the agent named is one the developers changed.

## The arms

| arm | harness | model | chain | short id |
|---|---|---|---|---|
| [`arm1_mini_no-chain`](arms/arm1_mini_no-chain/) | mini-swe-agent 2.4.6 | openai/gpt-5.2 | no | `v4batch` |
| [`arm2_mini_with-chain`](arms/arm2_mini_with-chain/) | mini-swe-agent 2.4.6 | openai/gpt-5.2 | yes | `v4chain` |
| [`arm3_claude_no-chain`](arms/arm3_claude_no-chain/) | Claude Code 2.1.310 (headless, read-only) | claude-sonnet-5-5 | no | `ccfix1` |
| [`arm4_claude_with-chain`](arms/arm4_claude_with-chain/) | Claude Code 2.1.310 (headless, read-only) | claude-sonnet-5-5 | yes | `ccfixchain` |

The short id is what appears in `localization_scores_*.csv` and the scorer output; JSON records keep it in an `arm_id` field.

## Layout

```
crash2fix_agent_results/
  README.md                 this file
  RESULTS_SUMMARY.txt       all result tables
  arms/
    arm1_mini_no-chain/
      README.md             what this arm was, and its 20 results
      bug_<id>/             answer.md, patch.diff, summary.json, trajectory
    arm2_mini_with-chain/      (same layout)
    arm3_claude_no-chain/      (same layout)
    arm4_claude_with-chain/      (same layout)
  analysis/
    per_run.json            one record per (bug, arm) — every metric
    summary.json            aggregates
  validation/
    fix_validation_final.json   how every FIXED was decided
    bug_<id>/result.json        toolchain that bug was built with
```

## Reading the results

- **`FIXED` means the crash stopped, not that the fix is correct.** Most of these tests are crashtests, which pass by not crashing. A patch that over-guards or disables a code path passes exactly like a real fix.
- **Only 8 of the 20 bugs separate the arms.** The rest were fixed by every arm or by none, so the arm ranking rests on a small number of bugs.
- **One run per bug per arm.** Repeat runs of the same configuration have produced different answers, so a gap of one or two bugs is inside noise.
- **The two harnesses used different models**, so a mini-vs-Claude difference is harness and model together. Only the chain-vs-no-chain comparison is within-model and therefore clean.
- **The fail-on-parent baseline was carried over from an earlier validation run, not re-measured here.** See `validation/README.md`.

## Bugs

1836801 1870415 1870958 1914853 1917201 1918454 1925331 1928724 1942517 1946461 1953050 1956453 1965664 1971670 1975981 1975995 1978487 1981495 1982411 2007774

---
Generated 2026-11-25 by `package_results.py`.
