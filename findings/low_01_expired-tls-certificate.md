---
verification_status: verified
report_status: draft
cvss_vector: "CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:L/I:L/A:N"
cvss_score: 4.2
cvss_severity: Medium
verification_rationale: >
  Independently re-reproduced on 2026-12-19 (sandbox clock confirmed via
  `date -u` = Sat Dec 19 08:08:12 UTC 2026). web.academyx.es resolves via
  round-robin DNS to TWO backing IPs: 91.99.71.6 and 88.198.125.129 (confirmed
  via getent/dig). Per-IP isolation shows 91.99.71.6 still serves the exact
  expired certificate cited in the original evidence (notAfter=Dec 5 10:55:05
  2026 GMT, sha256 fingerprint E8:9E:...:97:64) -- now ~14 days past expiry --
  while 88.198.125.129 serves a different, currently-valid, freshly issued
  cert (notAfter=Feb 3 23:04:31 2027 GMT). Five consecutive `openssl s_client`
  probes against the hostname alternated between the two certs, consistent
  with round-robin load balancing / in-progress cert rotation rather than a
  client-side artifact. POSITIVE: a default-validating Python ssl client
  (ssl.create_default_context()) against 91.99.71.6 fails with the
  discriminating error "certificate verify failed: certificate has expired",
  reproducing the original finding's exact failure signature and ruling out
  clock skew, self-signed, and hostname-mismatch as alternative causes.
  CONTROL: the same client against 88.198.125.129 completes the handshake
  cleanly (no error), confirming the failure is isolated to the specific
  backend/cert pair, not a generic TLS misconfiguration across the whole
  service. NEGATIVE/connectivity control: curl_cffi with verify=False
  against the hostname returns HTTP 200 (len 38965), confirming the service
  is fully up and serving content -- the only failure mode is certificate
  validity, not availability. Net effect: the vulnerability condition
  claimed in the original finding (expired cert reachable under the
  production hostname, default clients get a hard validation failure) is
  real and reproducible today, but only against ~50% of connections due to
  DNS round-robin across a 2-node pool mid-rotation; the original evidence
  file (exploit/tls_cert.txt) was a true, non-stale capture of one pool
  member, not a global/uniform expiry. No prior negative_result or
  overturned conclusion -- this confirms the original `unverified` draft as
  a genuine, currently-live misconfiguration. Scored manually against CVSS
  3.1 base metrics (no cvss_score tool was exposed in this session's
  toolset): AV:N (network-reachable TLS service), AC:H (requires an
  on-path/MITM position between a victim and this specific backend to
  exploit the broken trust anchor -- not simply reachable), PR:N, UI:R
  (modern clients hard-fail by default; practical exploitation needs a user
  to click through a security warning or use a non-validating client),
  S:U, C:L/I:L (MITM-enabled data exposure/tampering if a user overrides
  the warning), A:N (no availability impact -- service responds normally
  per the verify=False control). No direct compromise, credential theft,
  or MITM was performed or demonstrated; impact remains the standard
  transport-trust-degradation class for an expired cert, not an escalated
  claim. Fresh evidence saved at
  findings/evidence/low_01_fresh_repro_2026-12-19.txt.
---

# LOW-01 — Expired TLS Certificate on web.academyx.es

- **Asset / URL:** `https://web.academyx.es` (TCP 443)
- **Candidate:** #6 Misconfig — expired TLS cert
- **Date:** 2026-12-19
- **Suspected severity:** Low

## Summary
The TLS certificate presented by `web.academyx.es:443` is **expired**. The
Let's Encrypt certificate (CN=web.academyx.es) has `notAfter = Dec 5 10:55:05
2026 GMT`. The current date is 2026-12-19, so the certificate expired ~14 days
ago. Browsers and TLS clients that enforce validation now reject the connection
with a hard error, and any client that proceeds does so without a valid trust
anchor, degrading transport security and enabling MITM for users who click
through warnings.

## Mechanism vs. benign explanation
- **Claimed mechanism:** Certificate past its `notAfter` date → standard TLS
  path validation fails.
- **Benign alternative:** A client clock skew could make a valid cert look
  expired. Ruled out — the sandbox clock is 2026-12-19 and the cert `notAfter`
  is 2026-12-05; a 14-day gap is far beyond clock skew.
- **Distinguishing observable:** Default-verifying TLS client returns exactly
  `certificate has expired`, not `self-signed`, `hostname mismatch`, or
  `unable to get local issuer`.

## Reproduction steps
1. Inspect the certificate dates:
   ```
   echo | openssl s_client -connect web.academyx.es:443 -servername web.academyx.es 2>/dev/null \
     | openssl x509 -noout -subject -issuer -dates
   ```
2. Confirm default validation fails:
   ```
   python3 -c "import ssl,socket; \
   ctx=ssl.create_default_context(); \
   ctx.wrap_socket(socket.create_connection(('web.academyx.es',443),timeout=10), \
   server_hostname='web.academyx.es')"
   ```

## Evidence excerpt (POSITIVE)
`exploit/tls_cert.txt`:
```
subject=CN=web.academyx.es
issuer=C=US, O=Let's Encrypt, CN=YE1
notBefore=Sep  6 10:55:06 2026 GMT
notAfter=Dec  5 10:55:05 2026 GMT
```
Independent default-verification result:
```
VERIFY FAILED (expected, cert invalid): [SSL: CERTIFICATE_VERIFY_FAILED]
certificate verify failed: certificate has expired (_ssl.c:1127)
```

## Negative control
A TLS client that **disables** verification (`verify=False`) completes the
handshake and returns HTTP 200 for the same host/port — proving the service
itself is up and the failure is specifically certificate-validity, not a
connectivity or protocol fault:
```
curl_cffi r.get('https://web.academyx.es/tienda', verify=False) -> STATUS 200 LEN 38874
```

## Supported impact
- Users see browser security warnings; trained-to-click-through users are
  exposed to MITM on this host.
- Automated clients/integrations with strict verification break.
- No direct data compromise demonstrated; impact is transport-trust degradation.

## Severity rationale
Low. Objectively confirmed misconfiguration with real but limited security
impact (warning fatigue / MITM-if-ignored). Not independently scored with a
CVSS tool; suggested Low pending verifier scoring.

## Remediation
Renew/reissue the Let's Encrypt certificate and enable automated renewal
(certbot/acme auto-renew) so it does not lapse again. Add monitoring/alerting
on certificate expiry (e.g. 21-day warning).
