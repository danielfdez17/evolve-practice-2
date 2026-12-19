# Mission Brief — evolve-practice-2

## Target
- Primary: https://web.academyx.es
- In-scope: `web.academyx.es`, `*.web.academyx.es`
- Out-of-scope: (none declared)
- Authorized window: 2026-12-19T06:33:50Z → 2026-12-26T06:33:50Z

## Authorization
- Confirmed by launcher (direct engagement). Education/practice environment.

## Objective
Discover and prove web application vulnerabilities against the in-scope host(s),
then document each confirmed finding in a clear, human-readable report with
reproduction steps, evidence, impact, severity and remediation.

## Success Criteria
- Attack surface enumerated (recon/SUMMARY.md).
- Candidate vulnerabilities proven with bounded positive + negative-control evidence.
- Each confirmed vuln written to findings/{severity}_{n}_{title}.md.
- Independent verification of High/Critical candidates.
- Aggregate human-readable report at report/security-assessment-report.md.

## Permitted Techniques
- Web application testing: enumeration, SQLi, XSS, SSTI, auth/access-control,
  IDOR, command injection, file upload, deserialization, misconfiguration.
- Bounded, evidence-driven exploitation only. No destructive actions.

## OPSEC / Constraints
- Standard posture; this is an education environment.
- No persistence, no lateral movement beyond scope, no data destruction.
- Stay strictly within in-scope hostnames.

## Cleanup Obligations
- Remove any test artifacts/accounts created on target where feasible; record any retained.
