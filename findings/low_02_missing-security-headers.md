---
verification_status: verified
report_status: draft
cvss_vector: "CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:N/I:L/A:N"
cvss_score: 3.1
verification_rationale: >
  Independently reproduced against https://web.academyx.es/ fresh (2026-12-19,
  see findings/evidence/low02_fresh_default.txt) and separately against both
  DNS round-robin backend IPs (88.198.125.129 and 91.99.71.6, connected
  directly with Host: web.academyx.es, see
  findings/evidence/low02_fresh_per_ip.txt) to rule out a single-node
  misconfiguration. All three captures (original exploit/headers.txt plus
  both fresh re-tests) show an identical header set: Strict-Transport-Security,
  Content-Security-Policy, Referrer-Policy, and Permissions-Policy are
  consistently ABSENT, while X-Frame-Options: SAMEORIGIN and
  X-Content-Type-Options: nosniff are consistently PRESENT on both backends.
  This satisfies the negative-control requirement — the two present headers
  prove the capture tooling reads headers correctly, so the four absences are
  genuine server-side omissions, not a scraping artifact. Additional headers
  observed in the fresh full dump but not in the original finding's checklist:
  X-XSS-Protection: 1; mode=block (present — a further positive-hygiene note,
  does not change the absence list) and Set-Cookie flags include `secure` on
  both session cookies (positive hygiene, consistent with the finding's
  existing note about unversioned Server/no X-Powered-By). Plain-HTTP root
  does 301-redirect to HTTPS, but without HSTS this redirect is itself
  exploitable via SSL-stripping on a hostile network (reinforces rather than
  refutes the claimed HSTS gap). No scope/claim changes were needed: the
  original finding's absent-header list and present-header list both matched
  the fresh re-test exactly, so this is a confirmed true positive, not an
  overturned negative. CVSS 3.1 scored independently (not inferred from vuln
  class): AV:N (reachable at the TLS edge) / AC:H (exploiting the HSTS gap
  needs an active on-path/MITM position for SSL-stripping, and exploiting the
  missing CSP needs a separate, undemonstrated injection primitive — no XSS
  was found in this engagement) / PR:N / UI:R (victim must traverse a hostile
  network or follow a crafted link) / S:U / C:N (no confidentiality loss is
  independently demonstrated) / I:L (possible content/downgrade tampering
  under the MITM precondition) / A:N = 3.1 (Low), consistent with the
  finding's own "Low" severity classification. Evidence:
  findings/evidence/low02_fresh_default.txt,
  findings/evidence/low02_fresh_per_ip.txt.
---

# LOW-02 — Missing HTTP Security Headers

- **Asset / URL:** `https://web.academyx.es/` (and application-wide responses)
- **Candidate:** #6 Misconfig — missing security headers
- **Date:** 2026-12-19
- **Suspected severity:** Low

## Summary
Application HTTP responses omit several recommended security headers:
`Strict-Transport-Security` (HSTS), `Content-Security-Policy` (CSP),
`Referrer-Policy`, and `Permissions-Policy`. Present and correct are
`X-Frame-Options: SAMEORIGIN` and `X-Content-Type-Options: nosniff`.

## Mechanism vs. benign explanation
- **Claimed mechanism:** Response headers do not include the listed defensive
  headers, so browsers apply weaker defaults (no forced HTTPS pinning, no CSP
  injection mitigation, full referrer leakage).
- **Benign alternative:** Headers could be added by an upstream layer only on
  certain paths. Ruled out for the root/app responses observed — the live
  response header set was captured directly.
- **Distinguishing observable:** Direct read of the `Response.headers` map
  shows the keys absent.

## Reproduction steps
```
python3 -c "from curl_cffi import requests as r; \
resp=r.get('https://web.academyx.es/', impersonate='chrome', verify=False, timeout=15); \
print({h:resp.headers.get(h) for h in ['strict-transport-security','content-security-policy','referrer-policy','permissions-policy','x-frame-options','x-content-type-options']})"
```

## Evidence excerpt (POSITIVE)
`exploit/headers.txt`:
```
strict-transport-security       : <MISSING>
content-security-policy         : <MISSING>
x-frame-options                 : SAMEORIGIN
x-content-type-options          : nosniff
referrer-policy                 : <MISSING>
permissions-policy              : <MISSING>
server                          : nginx
x-powered-by                    : <MISSING>
```

## Negative control
Two headers that *are* configured (`X-Frame-Options: SAMEORIGIN`,
`X-Content-Type-Options: nosniff`) appear in the same response, confirming the
tooling reads headers correctly and the absences are genuine omissions, not a
capture artifact. Also note positive hygiene: `Server` is unversioned (`nginx`)
and `X-Powered-By` is absent — no version disclosure.

## Supported impact
- No HSTS: first-visit / downgrade MITM window (compounded by LOW-01).
- No CSP: no defense-in-depth against injected script (note: no reflected XSS
  was found — see negative results — so CSP is defense-in-depth here).
- No Referrer-Policy: full URL may leak in `Referer` to third parties.
- Hardening gap only; no direct exploit demonstrated.

## Severity rationale
Low. Confirmed configuration gaps with defense-in-depth / best-practice impact.
CVSS 3.1 independently scored: `AV:N/AC:H/PR:N/UI:R/S:U/C:N/I:L/A:N` = **3.1
(Low)**. AC:H reflects that exploiting the HSTS gap requires an active
on-path/MITM position, and no concrete XSS/injection primitive exists in this
engagement to exercise the missing CSP — these are hardening gaps, not a
standalone exploit chain.

## Remediation
Add at the nginx/app layer: `Strict-Transport-Security: max-age=31536000;
includeSubDomains`, a restrictive `Content-Security-Policy`,
`Referrer-Policy: strict-origin-when-cross-origin`, and a `Permissions-Policy`
disabling unused features.

## Independent re-verification (2026-12-19)
Fresh reproduction against `https://web.academyx.es/` and directly against
both DNS round-robin backend IPs (`88.198.125.129`, `91.99.71.6`, via
`Host: web.academyx.es`) confirms the exact same header set reported above:
HSTS, CSP, Referrer-Policy, and Permissions-Policy absent on **both**
backends; X-Frame-Options and X-Content-Type-Options present on **both**
backends (negative control holds, ruling out a capture artifact or a
single-node config drift). Plain-HTTP root 301-redirects to HTTPS, which
without HSTS remains strippable on a hostile network — this reinforces
rather than weakens the claimed gap. No claimed-absent header was found to
actually be present; no correction to the header list was required.
Evidence: `findings/evidence/low02_fresh_default.txt`,
`findings/evidence/low02_fresh_per_ip.txt`.
