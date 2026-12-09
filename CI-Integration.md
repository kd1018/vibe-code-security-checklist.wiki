# CI Integration

See `examples/ci/github-actions.yml` for a complete workflow:

- gitleaks secret scanning on every PR
- pip-audit dependency audit
- static audit via `tools/audit.py --offline --fail-on $FAIL_ON`
- report artifacts uploaded on every run (redacted - reports never contain complete secret values)

## Severity gates

`--fail-on CRITICAL|HIGH|MEDIUM|LOW` makes the audit exit 1 when failures at or above that severity exist. NOT VERIFIED and informational findings never fail the build. Start with `HIGH` and tighten over time.

## Baseline comparisons

Store `audit-result.json` as a baseline artifact and pass it to `--compare` on later runs to report new/resolved/reopened findings in CI logs.

## Notes

- Actions in the example are pinned to commit SHAs (check 10.06).
- The workflow requests `contents: read` only and uploads no secrets: the engine redacts evidence before writing reports.
- Other CI systems: run the same two commands (gitleaks + audit.py) in any runner with Python 3.8+.