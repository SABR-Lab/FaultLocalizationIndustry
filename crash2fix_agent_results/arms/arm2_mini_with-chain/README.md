# arm2_mini_with-chain

**mini-swe-agent, + static-analysis method chain**

| | |
|---|---|
| arm id in the data | `v4chain` |
| harness | mini-swe-agent 2.4.6 |
| model | openai/gpt-5.2 |
| static-analysis chain | yes |
| bugs | 20 |
| fixed | **5 / 20** |
| localized (file) | 12 / 20 |

## What the agent was given

The Bugzilla report and the crash stack trace, plus a pre-computed static analysis of the stack trace (the "method chain") naming the functions on the crashing path.

The agent had a **shell** in a checkout of mozilla-central at the parent commit, and produced its patch with `diff`. The prompt forbade building the tree and running tests.

## How a bug was scored

`FIXED` means the Mozilla developers' own test from the fixing commit **passed** after this agent's patch was applied to the parent commit and Firefox was rebuilt. A real compile and a real test run, not a judgement. The per-test results are in each bug's `test_result.json`.

That test is known to **fail** on the unpatched parent — otherwise passing it would prove nothing. That baseline was established in an earlier validation run and carried into this one rather than re-measured per bug; see `validation/README.md`.

`localized` means the file the agent named as the root cause is one of the files the developers actually changed.

## Results

| bug | result | localized file | localized function | patch touched a dev file |
|---|---|---|---|---|
| [1836801](bug_1836801/) | not fixed | no | no | no |
| [1870415](bug_1870415/) | not fixed | no | no | no |
| [1870958](bug_1870958/) | not fixed | no | no | no |
| [1914853](bug_1914853/) | not fixed | yes | yes | yes |
| [1917201](bug_1917201/) | not fixed | no | no | no |
| [1918454](bug_1918454/) | **FIXED** | yes | no | yes |
| [1925331](bug_1925331/) | **FIXED** | yes | yes | yes |
| [1928724](bug_1928724/) | not fixed | yes | yes | yes |
| [1942517](bug_1942517/) | not fixed | no | no | no |
| [1946461](bug_1946461/) | BUILD FAILED | yes | yes | yes |
| [1953050](bug_1953050/) | not fixed | yes | yes | yes |
| [1956453](bug_1956453/) | not fixed | no | no | no |
| [1965664](bug_1965664/) | **FIXED** | yes | yes | yes |
| [1971670](bug_1971670/) | not fixed | yes | yes | yes |
| [1975981](bug_1975981/) | not fixed | yes | no | yes |
| [1975995](bug_1975995/) | **FIXED** | yes | yes | yes |
| [1978487](bug_1978487/) | not fixed | no | no | no |
| [1981495](bug_1981495/) | **FIXED** | yes | yes | yes |
| [1982411](bug_1982411/) | not fixed | no | no | no |
| [2007774](bug_2007774/) | not fixed | yes | yes | yes |

## What is in each bug folder

| file | |
|---|---|
| `answer.md` | the agent's stated root cause: file, function, line, reasoning |
| `patch.diff` | the patch it produced |
| `summary.json` | outcome, claimed location, files patched, files the developers changed |
| `test_result.json` | the validation record: parent and fixing commit, the developers' test files, each test's pass/fail, build time, patch hash |
| `validation_logs/` | the patch application and test logs from that run |
| `task.txt` | the exact prompt the agent was given |
| `trajectory.json` | every step: the bash command and its output |

Also in this folder: `localization_scores_*.csv` and `score_*.txt` (the localization scorer's output for this arm) and `run_logs/` (the batch driver logs).

Note that the scorer and the test results answer different questions and can disagree on the same bug. The scorer compares the file and function the agent *named* against the developers' fix; `test_result.json` reports whether the patch *worked*. A patch can stop the crash somewhere other than where Mozilla fixed it, which scores as a miss and still passes the test.

---

Source of truth for these files: `agent_results/` in the research tree. Regenerate this folder with `package_results.py`.
