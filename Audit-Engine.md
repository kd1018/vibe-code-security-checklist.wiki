# Audit Engine

Pure-stdlib Python package in `engine/`. No third-party dependencies; runs the same on Windows, Linux, and macOS.

## Pipeline

1. **Discovery** (`engine/discovery.py`): scans the target tree (skipping node_modules, .venv, etc.) and detects languages, frameworks (Flask, Django, FastAPI, Next.js, React, Vue), databases (Supabase, Firebase, PostgreSQL, MySQL, MongoDB, Redis), auth (JWT, OAuth), payments (Stripe), AI components (OpenAI, Anthropic, LangChain), and infrastructure (Docker, Kubernetes, GitHub Actions, Terraform, Vercel). Every detection lists its evidence files.
2. **Check selection** (`engine/core.py`): checks with no technology requirement apply universally; others apply when a detected technology matches. Skipped checks are recorded with the reason.
3. **Safe verification** (`engine/scanners.py`, `engine/httpchecks.py`): static scanners (secrets with redaction, TLS-validation bypass, debug mode, eval/pickle/shell patterns, NEXT_PUBLIC_* secrets, unpinned CI actions, dependency audits) and, with `--i-am-authorized`, benign live probes (security headers, cookie flags, CORS reflection, exposed files). Missing tools are reported NOT VERIFIED with install guidance - never silently skipped, never counted as PASS.
4. **Reporting** (`engine/report.py`): one finding per applicable check with ID, severity, confidence, evidence, impact, remediation, and retest steps; executive summary; severity-weighted score; remediation roadmap.

## Scoring

`score = 100 x (weight of PASS results) / (weight of all applicable non-informational checks)`, weights CRITICAL=10, HIGH=5, MEDIUM=2, LOW=1. FAIL and NOT VERIFIED both count in the denominator, so unverified checks lower the score instead of being excluded. The formula and limitations print in every report. A score is not a guarantee of security.

## Comparison

`--compare previous.json` reports new, resolved, reopened, and unchanged findings by check ID. A FAIL that becomes NOT VERIFIED or N/A is reported as unchanged, never as resolved.