# Safety and Limitations

## Safety rules enforced by the tool

- Test only systems you own or have written permission to test. Live URL checks require `--i-am-authorized` and send only benign GET/HEAD/OPTIONS requests - no payloads, no fuzzing, no load.
- Audit mode never modifies the target (test-enforced).
- Remediation requires an explicit approval file naming findings and fixers.
- Secret values are redacted everywhere: scanners, evidence, and reports never display a complete secret (regression-tested).
- External scanners are never installed automatically and source is never uploaded anywhere.

## Honest-result rules enforced by tests

- A command completing is never, by itself, a PASS.
- N/A and NOT VERIFIED are never counted as PASS.
- A prior FAIL reclassified to NOT VERIFIED shows as unchanged in comparisons, never as resolved.

## What the audit cannot prove

- Absence of vulnerabilities: most registry checks are manual by design and show as NOT VERIFIED until a person performs them.
- Server-side deployed state (RLS policies, IAM, runtime config) from the repo alone.
- Completeness of secret scanning beyond known formats; install gitleaks/trufflehog for depth.
- Live checks observe only the URL given, unauthenticated.

See `docs/limitations.md` in the repo for the full list. This toolkit does not replace a professional penetration test for high-value systems.