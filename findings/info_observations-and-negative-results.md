# Observations & Negative Results — evolve-practice-2 (web.academyx.es)

**Specialist:** EXPLOIT
**Date:** 2026-12-19
**Scope:** web.academyx.es, *.web.academyx.es (confirmed, plan/roe.json)
All raw evidence under `/workspace/exploit/`.

---

## Baseline / oracle establishment
- `GET /tienda` baseline: HTTP 200, 38874 bytes, 25 product cards
  (`/tienda/<id>` links). Used as the differential oracle (card count + length).
- Empty/non-matching search returns a stable "no results" page: ~9470–9530
  bytes, 0 cards. Non-matching vs error vs boolean-true/false are all
  indistinguishable — the strongest single signal that search is parameterized.

---

## NEGATIVE RESULTS (ruled-out hypotheses)

### N1 — Search param SQLi: REFUTED
- Single quote `'` → 9470 bytes, 0 cards (NO SQL error; identical shape to a
  normal no-match search of 9490 bytes).
- Boolean: `test' OR '1'='1` (9528) and `test' AND '1'='2` (9530) both behaved
  as literal non-matching strings; OR-true did NOT return the full catalog.
- Time-based: `test' AND SLEEP(5)-- -`, `test') AND SLEEP(5)-- -`,
  `test' OR SLEEP(5)-- -` all returned in 0.13–0.14s = control (`test` 0.14s).
- sqlmap 1.10.9, `--level=3 --risk=2`, techniques BEUSTQ, random-agent:
  "GET parameter 'search' does not seem to be injectable" / "all tested
  parameters do not appear to be injectable."
- **Negative control:** benign term `test` behaved identically in timing to all
  SLEEP payloads, and the error-less `'` matched a plain no-result query.
- Evidence: `exploit/sqlmap_search.txt`.

### N2 — Search param reflected XSS: REFUTED
- Term reflected in two contexts: attribute `value="<term>"` and text node
  `Resultados para: <term>`.
- `<script>xsstest123</script>` → reflected ONLY as `&lt;script&gt;...` (HTML
  encoded); raw not present.
- `QX"AUTOFOCUS onfocus=Z QX` (attribute breakout attempt) → rendered as
  `value="QX&quot;AUTOFOCUS onfocus=Z QX"`; the `"` is `&quot;`, no breakout.
- **Negative control:** benign `abc123marker` reflected verbatim (no special
  chars to encode), proving reflection works but special chars are escaped.
- Blade auto-escaping is effective in both contexts. No XSS.

### N3 — IDOR on public product/category pages: NOT APPLICABLE
- `/tienda/{id}` enumerated 395–408: 200 for existing products, 404 for gaps
  (396, 401). These are the public catalog; no auth boundary to bypass.
- Product page content is public catalog data only (name, price, stock units).
  No user-owned / private object or sensitive field exposed.
- Not an authorization flaw. (Authed IDOR surface is blocked — see B1.)

### N4 — Login user/email enumeration: REFUTED
- nonexistent email, `admin@vantek.es`, `admin@academyx.es` (same wrong pass):
  all → 302 to /login with identical error "These credentials do not match our
  records." Timing 0.26–0.29s, no differential.
- **Negative control:** the known-nonexistent address returned the same
  response as the plausible-admin addresses.

### N5 — Missing login rate limiting: REFUTED (control present)
- 12 rapid failed logins (same session): statuses
  `[302,302,302,302,302,429,429,429,429,429,429,429]`. Laravel throttle fires
  429 after 5 failures. Lockout/throttle is implemented.

### N6 — Default credentials: REFUTED
- 6 common pairs on `/login` all failed (302 → /login). `/admin/login` POST →
  405 (Filament Livewire component, not a plain form). Evidence:
  `exploit/defaultcreds.py`.

### N7 — `/.env` & `/.git` exposure / 403 bypass: REFUTED
- 18 variants (`/.env`, `/.ENV`, trailing space/dot, `%20`, `%00`, `..%2f`,
  `/.git/config`, `/.git/HEAD`, `/.git/logs/HEAD`, `%2f` encoding, `./`
  tricks) → all 403 Forbidden, or 400 Bad Request for malformed. No content.

### N8 — Version disclosure: REFUTED (good hygiene)
- `Server: nginx` (no version); no `X-Powered-By`. No framework/server version
  leaked in headers.

### N9 — APP_DEBUG verbose errors: REFUTED (production mode)
- Forced errors: non-int product id, 24-digit id, bad route, `sort=;DROP`,
  `page=-1`, `page=99999999999999` → clean 404 (6603 bytes) or 200; no Whoops /
  Ignition / stack trace / `/var/www` path / SQLSTATE in any response.

---

## POSITIVE OBSERVATIONS (see finding files)
- **LOW-01** Expired TLS certificate (notAfter 2026-12-05; default verify fails
  with "certificate has expired"). `findings/low_01_expired-tls-certificate.md`.
- **LOW-02** Missing security headers (HSTS, CSP, Referrer-Policy,
  Permissions-Policy). `findings/low_02_missing-security-headers.md`.

## OTHER OBSERVATIONS (informational, not vulnerabilities)
- Registration (`/register`) is a standard POST form with fields `name, email,
  password, password_confirmation, codigo_acceso` and requires a correct access
  code ("El codigo de acceso no es correcto." on failure). Acts as an
  invite/gate on account creation.
- Cookies: `vantek_session` is `secure; httponly; samesite=lax`; `XSRF-TOKEN`
  is `secure; samesite=lax` (not httponly — expected, JS-readable by design).
  Laravel encrypted cookies.
- Admin panel is Filament (`/admin/login` 200, 41 KB Livewire page); `/admin`,
  `/admin/users`, `/admin/orders` → 302 to `/admin/login`.
- Livewire v3 upload endpoints present: `/livewire/upload-file` (POST→419 CSRF),
  `/livewire/update` (POST→419), `/livewire/preview-file/*` (401).

---

## BLOCKED / UNTESTED COVERAGE
- **B1 — Authenticated IDOR** (`/cart`, `/profile`, `/api/user`): blocked. No
  account could be created (registration access code not available; bounded
  guesses `vantek`, `VANTEK2026`, `academyx`, `2026`, `admin`, `demo` all
  rejected). Not pursued further — large brute force is out of scope.
- **B2 — Livewire file-upload control gap**: blocked by same auth wall; the
  temporary-upload flow needs an authenticated signed session.
- **B3 — Filament admin default/weak creds via Livewire protocol**: not
  exercised (plain POST → 405; would require crafting the Livewire component
  update payload). User-side default creds already negative; login throttled.

---

## Cleanup
No persistent artifacts created on target — no account registered, no file
uploaded. See `creds/test-accounts.md`. All probes were read-only or
failed-auth attempts.
