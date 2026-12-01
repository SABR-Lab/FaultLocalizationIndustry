# Validation

How every `FIXED` in this repository was decided.

## Arms

| arm | short id | what it was |
|---|---|---|
| [`arm1_mini_no-chain`](../arms/arm1_mini_no-chain/) | `v4batch` | mini-swe-agent, bug report + crash stack trace, openai/gpt-5.2 |
| [`arm2_mini_with-chain`](../arms/arm2_mini_with-chain/) | `v4chain` | mini-swe-agent, + static-analysis method chain, openai/gpt-5.2 |
| [`arm3_claude_no-chain`](../arms/arm3_claude_no-chain/) | `ccfix1` | Claude Code, bug report + crash stack trace, claude-sonnet-5-5 |
| [`arm4_claude_with-chain`](../arms/arm4_claude_with-chain/) | `ccfixchain` | Claude Code, + static-analysis method chain, claude-sonnet-5-5 |

The JSON files here use the readable arm name as the key and keep the short id in an `arm_id` field, because that id is what appears in `localization_scores_*.csv` and the scorer output. Every file also carries an `arm_legend` key with this mapping.

## Method

1. hg update --clean -r <parent>
2. copy the developers tests in from the fixing commit
3. build the parent; the test must FAIL (the gate)
4. for each arm: apply patch.diff, rebuild, run the test
5. FIXED means the test went from failing to passing

## The baseline gate

A test that passes on unpatched code proves nothing, so the test must
fail on the parent commit before an agent patch is applied. Every bug
here has `baseline: FAIL`.

**That baseline was not re-measured in this sweep.** `method.gate` records
it as: `assumed from a prior validation run (SKIP_GATE=1)`. It was established in an earlier validation
run and carried forward, which is what `SKIP_GATE=1` means. Each
`test_result.json` repeats this in `baseline_source` so the provenance
travels with the record.

## Files

| | |
|---|---|
| `fix_validation_final.json` | every bug and arm: outcome, test files, per-test result, patch sha256, build time |
| `fix_validation_final.csv` | the same, flat |
| `bug_<id>/result.json` | the toolchain and environment that bug was built with (rustc, clang, cbindgen, checkout) |

Per-arm patch and test logs live beside each patch, in
`arms/<arm>/bug_<id>/validation_logs/`.
