# Crash2Fix — agent experiments, current status

Last updated: 2026-11-29

## What we are doing

We built a benchmark of 20 real Firefox crash bugs. For each one we know the
commit that fixed it, the commit right before the fix (the parent), the files
the Mozilla developers changed, and the test they added or updated to prove
the fix worked.

We give an AI agent the bug report and the crash stack trace and ask it to do
two things:

1. name the file, function and line it thinks is the root cause
2. write a patch

Then we check both. For the first we compare what it named against what the
developers actually changed. For the second we apply its patch to the real
mozilla-central checkout at the parent commit, rebuild Firefox, and run the
developers' own test. That part is a real compile and a real test run, not a
model judging another model.

## The four arms

We ran 20 bugs through four configurations, so 80 runs total.

| arm | folder | harness | model | chain |
|---|---|---|---|---|
| `v4batch` | arm1_mini_no-chain | mini-swe-agent 2.4.6 | gpt-5.2 | no |
| `v4chain` | arm2_mini_with-chain | mini-swe-agent 2.4.6 | gpt-5.2 | yes |
| `ccfix1` | arm3_claude_no-chain | Claude Code 2.1.310 | sonnet-5-5 | no |
| `ccfixchain` | arm4_claude_with-chain | Claude Code 2.1.310 | sonnet-5-5 | yes |

The "chain" is a static analysis of the stack trace we compute ourselves. It
names the functions on the crashing path and is handed to the agent up front.
The two chain arms are identical to their no-chain partners except for that.

The two harnesses work differently:

- **mini** has a shell in a checkout of mozilla-central at the parent commit.
  It explores with bash and produces its patch with `diff`.
- **Claude Code** runs read-only — `Read`, `Grep`, `Glob`, no shell, no write
  access. We found that under `--restricted` it cannot write anywhere at all
  (`--add-dir` grants read access, not write), so we redesigned it: the agent
  returns its patch as SEARCH/REPLACE blocks in its final message and our
  runner applies them.

Both prompts forbid building the tree and running tests.

We also ran two earlier localization-only arms (`ccrun1`, `ccchain`). We left
them out of the final analysis because the fix arms produce everything they
did plus the patch.

## What we got

### Bugs fixed

| arm | fixed | localized (file) | build failed |
|---|---|---|---|
| ccfix1 | **13 / 20** (65%) | 13 / 20 | 0 |
| ccfixchain | **12 / 20** (60%) | 13 / 20 | 0 |
| v4batch | **10 / 20** (50%) | 12 / 20 | 1 |
| v4chain | **5 / 20** (25%) | 12 / 20 | 1 |

The per-arm `score_*.txt` files have the full breakdown (strict vs loose, file
vs function vs line).

Not every bug tells us something. 7 bugs no arm fixed, 5 bugs every arm fixed,
and only **8 bugs actually separate the arms**: 1928724, 1946461, 1953050,
1971670, 1975981, 1978487, 1982411, 2007774.

### Three things we found

**1. Claude fixed more while doing less.**

| arm | fixed | actions/run | files opened | $/run | $/fixed bug | sec/run |
|---|---|---|---|---|---|---|
| ccfix1 | 13 | 17.0 | 3.0 | $0.132 | $0.20 | 34 |
| ccfixchain | 12 | 16.0 | 2.8 | $0.148 | $0.25 | 30 |
| v4batch | 10 | 27.4 | 4.5 | $0.181 | $0.36 | 72 |
| v4chain | 5 | 22.9 | 4.2 | $0.161 | $0.64 | 66 |

It did this while being more restricted, not less — read-only, no shell. But
the two harnesses also used different models, so this is harness *and* model
together. We cannot separate them with this data.

**2. The chain does not help, and in mini it hurt.**

Within mini: localization stayed exactly the same (12 → 12) but repair halved
(10 → 5). Within Claude: 13 → 12, which is one bug and inside noise.

The agent did not ignore it. In both chain arms the chain was read in 20/20
runs and was the **first action** in 20/20 runs. So whatever happened, it is
not that the chain went unread.

Put directly: when v4batch named the right file it produced a working fix 75%
of the time; when v4chain named the right file it managed 42%. Same model,
same prompt, same bugs, one extra input.

**3. Finding the bug is necessary but nowhere near enough.**

| arm | fixed if localized | fixed if not localized |
|---|---|---|
| ccfix1 | 92% | 14% |
| ccfixchain | 85% | 14% |
| v4batch | 75% | 12% |
| v4chain | 42% | 0% |

That looks decisive, but the other half matters more: **half the runs that
failed had already opened a file the developers changed** (19 of 38). They got
to the right code and still wrote a patch that did not work.

Comparing all 40 successful runs against all 38 failed ones:

| | fixed | not fixed |
|---|---|---|
| actions | 18.1 | 23.1 |
| reads | 8.8 | 12.0 |
| searches | 8.1 | 6.4 |
| files opened | 3.6 | 3.4 |
| re-reads of a file already seen | 8.4 | 12.4 |
| opened a file the devs changed | 92% | 50% |
| patch touched a file the devs changed | 92% | 29% |

Failing runs did *more* work, not less, on the same small set of files. That
is thrashing. The one metric that goes the other way is searching — successful
runs search more and read less.

So for these bugs the bottleneck is not finding where the bug is. It is
writing a correct patch once you are there.

## How validation works

For each bug:

1. `hg update --clean -r <parent>`
2. copy the developers' tests in from the fixing commit
3. build the parent — the test must FAIL (the gate)
4. for each arm: apply `patch.diff`, rebuild, run the test
5. revert, so the next arm starts clean

FIXED means the test went from failing to passing.

**One caveat we need to be upfront about.** The fail-on-parent gate was not
re-measured in the final sweep. It was established in an earlier validation
run and carried forward (`SKIP_GATE=1`). Every record says so in
`baseline_source`. It is very likely fine, but if someone challenges it the
honest answer is that we assumed it rather than re-ran it.

All 80 reverts came back clean, so no arm built on another arm's patch.

## What exists now

Raw results and analysis:

```
agent_results/
  bug_<id>_v4batch/  bug_<id>_v4chain/
  claude_results/claude_fix_results/bug_<id>_ccfix1/
  claude_results/claude_fix_results/claude_fix_chain_results/bug_<id>_ccfixchain/
  fix_validation/        fix_validation_final.json + per-bug build/test logs
  trajectory_analysis/   per_run.json, summary.json
```

Packaged for sharing (22.6 MB, four clean arm folders with READMEs):

```
crash2fix_agent_results/
```

Scripts:

| script | what it does |
|---|---|
| `run_batch.sh`, `run_chain_batch.sh` | run the mini arms |
| `run_claude_fix_batch.sh` | run the Claude arms (`CHAIN=1` for the chain arm) |
| `score_localization.py` | score the claimed location against ground truth |
| `validate_fixes.py` | the build-and-test harness |
| `analyze_trajectories.py` | normalize both harnesses into one per-run record |
| `write_analyze_summry.py` | the results tables |
| `package_agent_results.py` | build the shareable folder |

## What we have not done yet

Listed roughly in the order I would tackle them.

1. **Nobody has read the patches.** Most of these tests are crashtests, which
   pass by *not crashing*. A patch that over-guards or disables a code path
   passes exactly like a real fix. `FIXED` means the crash stopped, not that
   Mozilla would have accepted the patch. Reading three or four FIXED patches
   by hand would mostly settle this, and it is the first thing a reviewer will
   ask about.

2. **One run per bug per arm.** Four identical runs of bug 1978487 once gave
   three different answers. So a gap of one or two bugs between arms is noise.
   The v4batch-vs-v4chain gap (5 bugs) is real; ccfix1-vs-ccfixchain (1 bug) is
   not. Repeating the 8 discriminating bugs 3–5 times each would turn the
   ranking from suggestive into supported.

3. **mini vs Claude is confounded** by the model. Only the chain comparison is
   clean, because it is within-model.

4. **We do not know whether agents would write their own tests**, because we
   forbade it. mini could have and complied (1 build, 0 test runs across all 80
   runs); Claude structurally could not. Answering this needs a new arm with
   the prohibition lifted.

5. **The baseline gate** should be re-run without `SKIP_GATE=1` so the claim is
   unconditional.

6. **Patch-hunk-to-enclosing-function is not measured.** We do have
   `localized_func`, but that compares the function the agent *named* against
   the developers' function — a different question from where the patch landed.
   `cpp_parser.py` already has the line-to-function mapping, so this is small.

## Build problems we hit (for whoever reproduces this)

These cost real time and are not obvious:

- `RUSTUP_TOOLCHAIN` in the environment **outranks** `rustup override set`, so
  pinning rust via the directory override alone silently does nothing.
- Rust 1.80 changed type inference and breaks vendored `time` < 0.3.36 (E0282).
- mozilla-central renamed `objdir/.cargo/config` to `config.toml`. If both
  exist cargo prefers the deprecated one and tries to fetch crates offline.
- `./mach build binaries` does not run the install tier, so tests never get
  staged into `objdir/_tests/`. The full `./mach build` is required.
- `AUTOCLOBBER` only fires on configure-option changes, not on build-rule
  changes between revisions, so a cold build can inherit the previous bug's
  objdir and fail on a missing target.
- mach virtualenvs live under `~/.mozbuild/srcdirs/<dir>-<hash>/_virtualenvs/`,
  keyed by source directory — not the path in the older docs.
