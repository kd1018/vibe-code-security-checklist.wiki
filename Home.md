<p align="center">
  <img src="https://raw.githubusercontent.com/kd1018/vibe-code-security-checklist/main/assets/brand/banner.png" alt="Vibe Code Security Checklist" width="100%" />
</p>

# Vibe Code Security Checklist Wiki

A security audit skill and engine for vibe-coded websites, AI-built web apps, APIs, and SaaS MVPs: 199 original checklist checks (18 parts, unchanged) plus 207 technology-aware checks across 13 domains, with a stdlib-only Python engine that discovers your stack, selects applicable checks, runs safe verification, and reports with evidence.

## Pages

- [[Getting-Started]] - install, requirements, first audit
- [[Audit-Engine]] - discovery, check selection, scoring, reports
- [[Tools-Reference]] - audit.py and the helper CLIs
- [[Check-Registry]] - the 406 checks and their schema
- [[Remediation-Mode]] - approval-gated fixes and before/after comparison
- [[CI-Integration]] - GitHub Actions template and severity gates
- [[Safety-and-Limitations]] - what the audit can and cannot prove

## Status

Everything documented here is implemented and tested (30 unit/integration/security-regression tests). Planned or manual-only work is labeled as such in each page.

---

<p align="center">
  <img src="https://img.shields.io/badge/checks-406-34D399?style=for-the-badge" alt="Checks: 406" />
  <img src="https://img.shields.io/badge/license-MIT-F5B544?style=for-the-badge" alt="License: MIT" />
</p>