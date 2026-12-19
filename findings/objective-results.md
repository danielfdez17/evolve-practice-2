# Objective Results — evolve-practice-2 (web.academyx.es)

**Specialist:** EXPLOIT
**Date:** 2026-12-19
**Scope:** web.academyx.es and *.web.academyx.es (confirmed in plan/roe.json)
**Method:** Each recon hit treated as a hypothesis; bounded positive proof + an
equivalent negative control per candidate. Raw evidence under `/workspace/exploit/`.

| # | Candidate | Verdict | Severity | Evidence |
|---|-----------|---------|----------|----------|
| 1 | Search param SQLi | **NOT PROVEN (negative)** | — | `exploit/sqlmap_search.txt`, manual boolean/time tests below |
| 1 | Search param reflected XSS | **NOT PROVEN (negative)** | — | reflection-context tests below |
| 2 | IDOR `/tienda/{id}`, `/category/{id}` | **NOT PROVEN (not IDOR — public catalog)** | — | ID enumeration below |
| 2 | IDOR `/cart`, `/profile` (authed) | **INCONCLUSIVE / BLOCKED** | — | registration blocked by access code |
| 3 | Auth SQLi (login) | **NOT PROVEN (negative)** | — | login differential below |
| 3 | User/email enumeration | **NOT PROVEN (negative)** | — | identical generic error + timing |
| 3 | Missing rate limiting / lockout | **NOT PROVEN (control present)** | — | 429 after 5 attempts |
| 3 | Default credentials | **NOT PROVEN (negative)** | — | `exploit/defaultcreds.py` run |
| 4 | `/.env` / `/.git` exposure + 403 bypass | **NOT PROVEN (negative)** | — | 18 bypass variants all 403/400 |
| 5 | File upload control gap `/tienda/upload` | **INCONCLUSIVE / BLOCKED** | — | Livewire upload gated behind auth |
| 6 | Expired TLS certificate | **PROVEN** | Low | `findings/low_01_*`, `exploit/tls_cert.txt` |
| 6 | Missing security headers | **PROVEN** | Low | `findings/low_02_*`, `exploit/headers.txt` |
| 6 | Version disclosure | **NOT PROVEN (negative)** | — | `Server: nginx` unversioned, no `X-Powered-By` |
| 6 | APP_DEBUG verbose errors | **NOT PROVEN (negative)** | — | forced-error tests clean (prod mode) |

## Confirmed findings (finding files created)
- `findings/low_01_expired-tls-certificate.md` — expired Let's Encrypt cert
  (notAfter 2026-12-05), default TLS verification fails. Severity: Low.
- `findings/low_02_missing-security-headers.md` — HSTS/CSP/Referrer-Policy/
  Permissions-Policy missing. Severity: Low.

## Per-candidate detail

### 1. Search param (GET /tienda?search=) — SQLi & XSS: NOT PROVEN
- **SQLi:** `'` produced NO SQL error — response identical to a non-matching
  search (9470 vs 9490 bytes, 0 product cards). Boolean payloads (`' OR '1'='1`,
  `' AND '1'='2`) behaved as literal non-matching strings, NOT as logic. Time
  payloads (`' AND SLEEP(5)-- -`, paren/or variants) all returned in ~0.14s,
  identical to control. sqlmap (level 3 / risk 2, BEUSTQ) independently:
  "GET parameter 'search' does not seem to be injectable." Parameter is
  parameterized/escaped. **Negative.**
- **XSS:** Search term reflected in two contexts (attribute `value="..."` and
  text node `Resultados para: ...`), but Blade HTML-escapes it — `<script>` →
  `&lt;script&gt;`, `"` → `&quot;` even inside the attribute value. No raw
  break-out possible. **Negative.**
- Evidence: `exploit/sqlmap_search.txt`, `exploit/tienda_baseline.html`.

### 2. IDOR: NOT PROVEN for public products / BLOCKED for authed objects
- `/tienda/{id}` and `/tienda/category/{id}` are the **public product catalog**
  by design — no authentication boundary exists on them; a 200 vs 404 only
  reflects product existence. Product pages expose only public catalog data
  (name, price, "En stock · N unidades"); no private/user-owned object or
  sensitive field was found. Not an authorization bypass.
- The true IDOR surface (`/cart`, `/profile`, `/api/user`) requires an
  authenticated session. Registration is gated by a `codigo_acceso` access code
  that was not available (see Blocked). **Could not be tested — INCONCLUSIVE.**

### 3. Auth: mostly NOT PROVEN (good controls observed)
- **SQLi / enumeration:** nonexistent email, `admin@vantek.es`, and
  `admin@academyx.es` all returned the identical generic error "These
  credentials do not match our records." with near-identical timing
  (0.26–0.29s). No differential. **Negative.**
- **Rate limiting:** 12 rapid failed logins → first 5 = 302, then **429 Too
  Many Requests** from attempt 6 onward. Laravel throttle is ACTIVE — the
  "missing rate limiting" hypothesis is refuted. **Control present.**
- **Default credentials:** 6 common pairs on `/login` all failed (302 back to
  login). `/admin/login` is a Filament/Livewire component (plain POST → 405);
  it is not a plain form, and user-side default creds already failed. **Negative.**

### 4. Sensitive file / 403 bypass: NOT PROVEN
- 18 bypass variants against `/.env` and `/.git/*` (case, trailing chars,
  encoding, null byte, path tricks, `/.git/config`, `/.git/HEAD`,
  `/.git/logs/HEAD`) all returned 403 Forbidden (or 400 for malformed). No
  content disclosed. **Negative.**

### 5. File upload `/tienda/upload`: INCONCLUSIVE / BLOCKED
- Recon labeled `/tienda/upload` as a POST upload (405). Observed: POST → 405
  `Allow: GET, HEAD`; GET → 404. This is a route quirk, not an upload endpoint.
- The real upload path is Livewire temporary upload: `/livewire/upload-file`
  (exists; POST → 419 CSRF, GET → 405) and `/livewire/preview-file/*` (401).
  Exercising the upload flow requires an authenticated session + signed URL,
  blocked by the registration access code. **Could not be tested.**

### 6. Misconfig: 2 PROVEN (TLS, headers), 2 NEGATIVE (version, APP_DEBUG)
- See LOW-01 and LOW-02. Version disclosure negative (`Server: nginx`
  unversioned, no `X-Powered-By`). APP_DEBUG negative: forced errors (non-int
  product id, huge id, bad route, `sort=;DROP`, `page=-1`, `page=huge`) all
  returned clean 404/200 with no stack traces or filesystem paths — production
  mode.

## Blocked / untested coverage
- Authenticated IDOR (`/cart`, `/profile`, `/api/user`) — blocked by registration
  access code (`codigo_acceso`), not obtainable within bounded, non-brute-force
  testing.
- Livewire file-upload control gap — blocked by same auth wall.
- Filament `/admin/login` default/weak creds via Livewire protocol — not
  exercised (plain POST returns 405; would require crafting the Livewire
  component update payload; user-side default creds already negative and login
  is throttled).
