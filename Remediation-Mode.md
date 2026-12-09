# Remediation Mode

## Mode 1 - Audit only (default)

Reads files, analyzes configuration, runs authorized read-only checks, generates findings. Never modifies project files (enforced by an integration test that hashes the target tree before and after).

## Mode 2 - Approved remediation

```bash
python3 tools/audit.py --target ./app --mode remediate --output audit-out
# prints audit-out/remediation-plan.md and changes nothing

# after reviewing the plan, approve specific findings and fixers:
cat > approvals.json <<'JSON'
{"approved_by": "you", "approved_findings": ["F-0004"], "approved_fixers": ["FIX-ENV-GITIGNORE"]}
JSON
python3 tools/audit.py --target ./app --mode remediate --approve-file approvals.json
```

- Without an approval file, remediate mode prints the plan and touches nothing.
- Only findings listed in `approved_findings` are acted on, and only when the fixer is also listed in `approved_fixers`.
- Every change is logged in `remediation-log.json` (what was wrong, why dangerous, what changed).
- Re-run the audit and use `--compare` to verify each fix actually resolved the finding.

## Implemented fixers

| Fixer | Acts on | Change |
|---|---|---|
| FIX-ENV-GITIGNORE | check 01.04 (.env not ignored) | appends .env ignore rules to .gitignore |
| FIX-GITLEAKS-CI | checks 01.01/01.02 follow-up | adds a pinned gitleaks GitHub Actions workflow |

All other findings are plan-only: the plan gives the remediation steps, and a human applies them. Fixers never weaken authentication, validation, encryption, or authorization to make a check pass.