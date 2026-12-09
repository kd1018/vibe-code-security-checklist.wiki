# Tools Reference

All tools live in `tools/` and are read-only by default.

| Tool | Purpose | Key flags |
|---|---|---|
| `audit.py` | Orchestrator: discovery, selection, checks, score, reports, comparison, remediation | `--target`, `--url`, `--mode audit\|remediate`, `--approve-file`, `--compare`, `--offline`, `--i-am-authorized`, `--fail-on SEVERITY` |
| `project-discovery.py` | Print the detected technology profile with evidence | `--url` |
| `secrets-scan.py` | Builtin regex secret scan (redacted) + gitleaks when installed | `--target`, `--json` |
| `dependency-audit.py` | npm audit / pip-audit / osv-scanner, capability-aware | `--target`, `--json` |
| `api-security-check.py` | Benign live checks: headers, cookies, CORS, exposed files | `--url`, `--i-am-authorized` |
| `report-generator.py` | Markdown report / comparison from an audit-result JSON | `--input`, `--compare`, `--output` |
| `build-original-registry.py` | Regenerate or verify checks/original.json from checklists/*.md | `--verify` |
| `quick-check.sh` | Fast spot checks for a live URL and/or repo | `-u URL`, `-r PATH` |

Exit codes: `audit.py --fail-on` and the focused scanners exit 1 when failures at or above the threshold exist, for CI use. NOT VERIFIED results never fail a build.

## External tool integration

Detected automatically by presence on PATH, with version checks, timeouts, and malformed-output handling: gitleaks, pip-audit, osv-scanner, npm audit. Tools are never installed automatically.