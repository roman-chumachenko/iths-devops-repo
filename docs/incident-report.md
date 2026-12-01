# Incident report

## Timeline
- 2026-10-07 12:02:23 +02:00 — Pushed commit `0b9b6fe` (`ci: run the build script`) updating `Build and Test Pipeline` to execute `./scripts/build.sh`.
- 2026-10-07 12:03:06 +02:00 (10:03:06Z) — GitHub Actions workflow run `37604788631` started on `ubuntu-24.04` (`build-and-test`).
- 2026-10-07 12:03:10 +02:00 (10:03:10Z) — Step `Run ./scripts/build.sh` failed with exit code 127 (`No such file or directory`).
- 2026-10-07 12:03:13 +02:00 (10:03:13Z) — Workflow run `37604788631` finished with status `failure` after 7s; no application deployment was affected because the failure occurred in CI before deploy.
- 2026-10-07 (subsequent commits/runs, e.g. `37609900283`) — Required build/test scripts and steps were in place and `Build and Test Pipeline` returned to green (`success`).

## Cause
The `build-and-test` job in `Build and Test Pipeline` attempted to run `./scripts/build.sh` on a fresh `ubuntu-24.04` runner when `scripts/build.sh` was not present in the repository at commit `0b9b6fe`. The workflow step invoked `./scripts/build.sh` directly without verifying that the script existed or was executable beforehand, allowing the change to reach CI and fail immediately.

Log evidence from run `37604788631`:
```text
2026-10-07T10:03:10.0713287Z /home/runner/work/_temp/8d4ac28e-9e5f-467f-853b-a15738104ba6.sh: line 1: ./scripts/build.sh: No such file or directory
2026-10-07T10:03:10.0725362Z ##[error]Process completed with exit code 127.
```

## What I am doing about it
- Add and maintain build/test/deploy scripts under scripts/ in version control alongside workflow updates that invoke them (done).
- Keep workflow steps self-contained or guarded with an explicit existence/permission check before running repository scripts so missing files fail clearly rather than ambiguously (planned for next workflow edit).
- Run workflow/script changes in a feature branch/PR before merging into main so broken CI steps do not land directly on main (in progress).

## AI support
- Asked for help sorting failed GitHub Actions log lines, drafting the post-mortem structure, and checking hypotheses against the error output.
- Helped pinpoint the exact failing line (./scripts/build.sh: No such file or directory) and exit code 127 among the runner setup logs, and organize the timeline cleanly under the report headings.
- What AI got wrong: initial assumptions about timezone offsets (Z vs local +02:00 timestamps) and inferring commit order without checking git log / gh run view output directly required verification against the actual CLI timestamps.

## Explanations ruled out
- Hypothesis 1: Missing GitHub Actions secrets or Azure credentials caused the failure. Tested via gh run view 37604788631 --log-failed — the job failed at 10:03:10Z during a local shell step (./scripts/build.sh) before any cloud/auth step ran, with No such file or directory (exit code 127). Ruled out.
- Hypothesis 2: ubuntu-24.04 runner image lacked bash or sh. Tested against the runner log (shell: /usr/bin/bash -e {0} and prior step echo "Hello from the pipeline" succeeding). Ruled out.
- Hypothesis 3: The script existed in scripts/build.sh without execute (+x) permission. Tested against the exact error message: missing execute permission typically yields Permission denied (exit code 126), whereas the log explicitly reported No such file or directory (exit code 127). Ruled out.

## Improvement, measured
- Metric: CI pipeline outcome on Build and Test Pipeline when ./scripts/build.sh is missing or broken.
- Before: workflow step ran ./scripts/build.sh unconditionally against a missing file (exit code 127, run 37604788631 failed in 7s).
- After: ensuring scripts exist in scripts/ and guarding script execution in CI restores green pipeline runs (e.g. run 37609900283 passed).
