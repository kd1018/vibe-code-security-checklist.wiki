# Getting Started

## Requirements

- Python 3.8+ (standard library only - no pip installs needed for the engine)
- bash + curl for `tools/quick-check.sh` (Git Bash or WSL on Windows)
- Optional, auto-detected: gitleaks, pip-audit, osv-scanner, npm

## Install

```bash
git clone https://github.com/kd1018/vibe-code-security-checklist.git
cd vibe-code-security-checklist
```

## First audit (read-only, offline)

```bash
python3 tools/audit.py --target /path/to/your/project --offline
```

Outputs in `audit-output/`:

- `audit-result.json` - machine-readable findings (CI-ready)
- `audit-report.md` - executive summary, findings with evidence, score, roadmap

## Fast spot check

```bash
./tools/quick-check.sh -r /path/to/your/project -u https://yourapp.example
```

Reports PASS / FAIL / NOT VERIFIED per check. Nothing is skipped silently.

## Authorized live checks

Live URL checks send benign GET/HEAD/OPTIONS requests only and require an explicit flag:

```bash
python3 tools/audit.py --target ./app --url https://yourapp.example --i-am-authorized
```

Run them only on systems you own or have written permission to test.