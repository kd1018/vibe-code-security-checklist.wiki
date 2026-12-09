# Check Registry

406 checks total, all validated against `schemas/schemas.json` with unique IDs.

## Original 18 parts (199 checks)

`checklists/*.md` is the human-readable source of truth and is unchanged.
`checks/original.json` is generated from it by `tools/build-original-registry.py`;
a test proves every ID, title, verification method, and pass condition matches
the Markdown verbatim.

## New domains (207 checks)

| Domain | File | Checks |
|---|---|---|
| A. Application architecture and attack surface | checks/domains/architecture.json | 12 |
| B. Authentication and authorization (expanded) | checks/domains/authentication.json | 16 |
| C. API security | checks/domains/api-security.json | 19 |
| D. SSRF and custom API providers | checks/domains/ssrf-custom-providers.json | 18 |
| E. Secrets and credential vaults | checks/domains/secrets-vault.json | 16 |
| F. Database and data security | checks/domains/database.json | 17 |
| G. File upload and processing | checks/domains/file-upload.json | 14 |
| H. Python and Flask | checks/domains/python-flask.json | 18 |
| I. JavaScript, Node.js, Next.js, frontend | checks/domains/javascript-nextjs.json | 19 |
| J. AI and LLM (expanded) | checks/domains/ai-llm.json | 18 |
| K. Payments and business logic | checks/domains/payments.json | 14 |
| L. Infrastructure, deployment, DevSecOps | checks/domains/infrastructure.json | 16 |
| M. Privacy and data protection | checks/domains/privacy.json | 10 |

## Check schema

Every check has: unique ID, category, title, description, applicable technologies, severity (CRITICAL/HIGH/MEDIUM/LOW/INFORMATIONAL), automation class (automated, semi-automated, external-tool, manual, documentation-only, not-automatable), verification (method, tools, preconditions, expected secure behavior, fail conditions), evidence requirements, remediation, and retest procedure.