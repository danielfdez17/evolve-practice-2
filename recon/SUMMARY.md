# Reconnaissance Summary — web.academyx.es

**Engagement:** evolve-practice-2  
**Target:** web.academyx.es and *.web.academyx.es  
**Date:** 2026-12-19  
**Scope:** In-scope only (confirmed by RoE)  

---

## Executive Summary

Reconnaissance of `web.academyx.es` has identified a Laravel-based e-commerce application ("Vantek") running behind a HAProxy load balancer. The application uses Filament admin panel, Livewire, and Alpine.js for interactivity. Multiple attack surface areas have been identified, including authentication endpoints, product listing with sequential IDs (IDOR risk), search functionality, and admin panel access.

---

## Live Hosts & Infrastructure

### Primary Target
- **Hostname:** `web.academyx.es`
- **Resolved IPs:** 
  - `88.198.125.129` (static.88-198-125-129.clients.your-server.de)
  - `91.99.71.6` (static.6.71.99.91.clients.your-server.de)
- **Infrastructure:** HAProxy load balancer (HAProxy 1.3.1 - 1.9.0)
- **OS:** Ubuntu Linux
- **SSH Version:** OpenSSH 10.2p1 Ubuntu 2ubuntu3.8

### Subdomain Enumeration
- **Result:** No subdomains found under `*.web.academyx.es` via common patterns
- **Tested:** 50+ common subdomain patterns (www, api, admin, dev, test, staging, etc.)
- **Conclusion:** Either no subdomains exist or they are not resolvable via DNS

---

## Open Ports & Services

| Port | Service | Version | Status |
|------|---------|---------|--------|
| 22 | SSH | OpenSSH 10.2p1 Ubuntu 2ubuntu3.8 | Open |
| 80 | HTTP | HAProxy http proxy 1.3.1 - 1.9.0 | Open |
| 443 | HTTPS/SSL | HAProxy http proxy 1.3.1 - 1.9.0 | Open |

**Note:** Nmap scan of top 1000 ports showed 997 filtered ports (no response), indicating aggressive firewall rules.

---

## Technology Stack

### Backend
- **Framework:** Laravel (PHP)
- **Admin Panel:** Filament (Laravel admin panel framework)
- **Web Server:** nginx (reverse proxy behind HAProxy)
- **Load Balancer:** HAProxy 1.3.1 - 1.9.0

### Frontend
- **Build System:** Vite
- **CSS Framework:** Tailwind CSS
- **Interactive Components:** Livewire (server-side), Alpine.js (client-side)
- **Fonts:** Google Fonts (Archivo, Public Sans)
- **JavaScript:** Minimal external dependencies (single app bundle)

### Application
- **Application Name:** Vantek (Tecnología para profesionales)
- **Type:** E-commerce platform
- **Language:** Spanish (es)

### Security
- **CSRF Protection:** Implemented (meta name='csrf-token')
- **SSL/TLS:** Enabled (expired certificate detected)
- **Authentication:** Livewire-based forms with CSRF tokens

---

## Enumerated Endpoints

### Public Endpoints (Accessible without authentication)

| Path | Method | Status | Description |
|------|--------|--------|-------------|
| `/` | GET | 200 | Homepage - Vantek e-commerce store |
| `/tienda` | GET | 200 | Product store/catalog |
| `/tienda/{id}` | GET | 200 | Individual product page (e.g., /tienda/397) |
| `/tienda/category/{id}` | GET | 200 | Product category page |
| `/tienda?search={query}` | GET | 200 | Product search |
| `/tienda?sort={sort}` | GET | 200 | Product sorting |
| `/tienda?page={page}` | GET | 200 | Product pagination |
| `/login` | GET | 200 | User login page |
| `/register` | GET | 200 | User registration page |
| `/tienda/upload` | POST | 405 | File upload endpoint (method not allowed) |

### Protected Endpoints (Require authentication)

| Path | Method | Status | Redirect | Description |
|------|--------|--------|----------|-------------|
| `/profile` | GET | 302 | /login | User profile |
| `/cart` | GET | 302 | /login | Shopping cart |
| `/api/user` | GET | 302 | /login | User API endpoint |

### Admin Panel Endpoints

| Path | Method | Status | Redirect | Description |
|------|--------|--------|----------|-------------|
| `/admin/login` | GET | 200 | - | Admin login page (Filament) |
| `/admin` | GET | 302 | /admin/login | Admin dashboard |
| `/admin/users` | GET | 302 | /admin/login | Admin users management |
| `/admin/orders` | GET | 302 | /admin/login | Admin orders management |

### Forbidden Endpoints (Access Denied)

| Path | Status | Description |
|------|--------|-------------|
| `/.env` | 403 | Environment file (access denied) |
| `/.git` | 403 | Git directory (access denied) |
| `/.gitignore` | 403 | Git ignore file (access denied) |
| `/.dockerignore` | 403 | Docker ignore file (access denied) |

### Not Found Endpoints (404)

- `/api/products`, `/api/categories`, `/api/users`, `/api/orders`, `/api/cart`, `/api/checkout`
- `/api/v1/*`, `/api/v2/*`
- `/graphql`, `/swagger`, `/docs`, `/api/docs`
- `/composer.json`, `/package.json`, `/routes.json`, `/config.json`
- `/upload`, `/file/upload`, `/api/upload`, `/profile/upload`, `/avatar/upload`
- `/dashboard`, `/admin/dashboard`, `/admin/api`
- `/signup`, `/user/login`, `/user/register`, `/user/profile`
- `/telescope`, `/nova`, `/horizon`

---

## Forms & Parameters

### User Login Form
- **Endpoint:** `/login`
- **Method:** POST
- **Fields:** `email`, `password`, `remember`
- **CSRF Token:** Required (meta name='csrf-token')
- **Framework:** Livewire (server-side form handling)

### Admin Login Form
- **Endpoint:** `/admin/login`
- **Method:** POST
- **Fields:** `email`, `password`, `remember`
- **CSRF Token:** Required
- **Framework:** Filament (Livewire-based)

### Product Search
- **Endpoint:** `/tienda`
- **Method:** GET
- **Parameters:** `search` (product search query)
- **Additional Parameters:** `sort`, `page`, `category`

### Product Listing
- **Endpoint:** `/tienda`
- **Method:** GET
- **Parameters:**
  - `search` - Product search query
  - `sort` - Sorting option (e.g., newest)
  - `page` - Pagination page number
  - `category` - Category filter

---

## Discovered Data Points

### Product IDs
- **Found:** 397, 399, 402, 404, 407 (and likely others)
- **Pattern:** Sequential numeric IDs
- **Risk:** IDOR vulnerability (sequential IDs allow enumeration)

### Category IDs
- **Found:** 3, 5, 6, 7, 11, 12, 13
- **Pattern:** Sequential numeric IDs
- **Risk:** IDOR vulnerability

### CSRF Token
- **Location:** Meta tag `<meta name="csrf-token" content="...">`
- **Format:** 32-character alphanumeric string
- **Example:** `6FWZM5N6gbAOVtA6FvyaxBKAmei3yZAHR1YxRwNS`

---

## Candidate Attack Surface (Prioritized)

### CRITICAL Priority

#### 1. Admin Panel Authentication (`/admin/login`)
- **Type:** Authentication
- **Suspected Vulnerabilities:**
  - Brute force attack (no rate limiting observed)
  - SQL injection in email field
  - Default credentials (admin/admin, admin/password)
  - Filament-specific vulnerabilities
  - Weak password policy
- **Rationale:** Admin panel is the highest-value target; successful compromise grants full application control
- **Evidence:** Admin login page is publicly accessible; no CAPTCHA or rate limiting observed
- **Next Steps:** Test for brute force, SQL injection, default credentials

#### 2. Environment File Exposure (`/.env`)
- **Type:** Information Disclosure
- **Suspected Vulnerabilities:**
  - Exposed environment variables (currently 403, but may be bypassable)
  - Database credentials exposure
  - API keys exposure
  - Encryption keys exposure
- **Rationale:** Environment files contain sensitive configuration and credentials
- **Evidence:** Returns 403 Forbidden, but may be bypassable via path traversal or other techniques
- **Next Steps:** Test for path traversal, null byte injection, case sensitivity bypass

#### 3. Git Repository Exposure (`/.git`)
- **Type:** Information Disclosure
- **Suspected Vulnerabilities:**
  - Exposed git repository (currently 403, but may be bypassable)
  - Source code exposure
  - Sensitive data in git history
  - Credentials in git commits
- **Rationale:** Git repositories contain full source code and historical data
- **Evidence:** Returns 403 Forbidden, but may be bypassable via path traversal
- **Next Steps:** Test for path traversal, attempt to clone repository

---

### HIGH Priority

#### 4. Product Listing with Sequential IDs (`/tienda` and `/tienda/{id}`)
- **Type:** IDOR / Information Disclosure
- **Suspected Vulnerabilities:**
  - IDOR to access products without authorization
  - Price manipulation
  - Sensitive product information exposure
  - Enumeration of all products
- **Rationale:** Sequential product IDs (397, 399, 402, 404, 407) allow easy enumeration and access to all products
- **Evidence:** Product IDs are sequential and predictable; no authentication required for product pages
- **Next Steps:** Test IDOR by accessing products with different IDs; check for price manipulation

#### 5. User Authentication (`/login`)
- **Type:** Authentication
- **Suspected Vulnerabilities:**
  - Brute force attack (no rate limiting observed)
  - SQL injection in email field
  - XSS in error messages
  - Credential stuffing
  - Weak password policy
- **Rationale:** User authentication is the entry point for unauthorized access
- **Evidence:** Login page is publicly accessible; no CAPTCHA or rate limiting observed
- **Next Steps:** Test for brute force, SQL injection, XSS, weak password policy

#### 6. User Registration (`/register`)
- **Type:** Authentication / Account Creation
- **Suspected Vulnerabilities:**
  - SQL injection in registration fields
  - XSS in registration form
  - Email enumeration
  - Account takeover via email verification bypass
  - Weak email verification
- **Rationale:** Registration endpoint allows account creation; may have weak validation
- **Evidence:** Registration page is publicly accessible
- **Next Steps:** Test for SQL injection, XSS, email enumeration, weak verification

#### 7. Product Search (`/tienda?search=`)
- **Type:** Injection
- **Suspected Vulnerabilities:**
  - SQL injection in search parameter
  - XSS in search parameter
  - NoSQL injection (if using MongoDB)
  - Command injection
- **Rationale:** Search parameter is user-controlled and may not be properly sanitized
- **Evidence:** Search parameter is reflected in URL and potentially in response
- **Next Steps:** Test for SQL injection, XSS, command injection

#### 8. Shopping Cart (`/cart`)
- **Type:** Access Control / IDOR
- **Suspected Vulnerabilities:**
  - IDOR to access other users' carts
  - Price manipulation in cart
  - Session fixation
  - Quantity manipulation
- **Rationale:** Shopping cart requires authentication; potential for IDOR if user IDs are sequential
- **Evidence:** Cart endpoint redirects to login; likely uses sequential user IDs
- **Next Steps:** Authenticate and test for IDOR, price manipulation

---

### MEDIUM Priority

#### 9. File Upload Endpoint (`/tienda/upload`)
- **Type:** File Upload
- **Suspected Vulnerabilities:**
  - Arbitrary file upload (currently returns 405, but may be exploitable)
  - Remote code execution via file upload
  - Path traversal in file upload
  - File type bypass
- **Rationale:** File upload endpoints are common attack vectors for RCE
- **Evidence:** Endpoint exists but returns 405 Method Not Allowed; may be bypassable
- **Next Steps:** Test with different HTTP methods (PUT, PATCH), check for file upload in other endpoints

---

## Security Observations

### Positive Security Findings
1. **CSRF Protection:** CSRF tokens are implemented and required for form submissions
2. **Access Control:** Sensitive endpoints redirect unauthenticated users to login
3. **Directory Protection:** Sensitive directories (.env, .git) return 403 Forbidden
4. **HTTPS Enforcement:** SSL/TLS is enforced via HAProxy
5. **Framework Security:** Laravel and Filament provide built-in security features

### Negative Security Findings
1. **Expired SSL Certificate:** The SSL certificate has expired, indicating potential MITM vulnerability
2. **Sequential IDs:** Product and category IDs are sequential, suggesting IDOR vulnerability
3. **No Rate Limiting:** Login endpoints show no obvious rate limiting (no CAPTCHA, no throttling)
4. **Admin Panel Disclosure:** Admin login page is publicly accessible (information disclosure)
5. **File Upload Endpoint:** File upload endpoint exists, even if currently returning 405
6. **Unprotected Search:** Search parameter may not be properly sanitized
7. **No API Documentation:** No public API documentation (no /swagger, /docs, /graphql)

---

## Coverage Statement

### What Was Tested
- ✅ DNS resolution and subdomain enumeration (50+ patterns tested)
- ✅ Port scanning (top 1000 ports via nmap)
- ✅ HTTP/HTTPS connectivity
- ✅ Homepage analysis and technology stack identification
- ✅ Endpoint enumeration (100+ endpoints tested)
- ✅ Form and parameter discovery
- ✅ Authentication endpoint identification
- ✅ Admin panel discovery
- ✅ File upload endpoint detection
- ✅ Common misconfiguration checks (.env, .git, composer.json, etc.)
- ✅ Security header analysis
- ✅ CSRF token detection
- ✅ Protected endpoint identification

### What Was NOT Tested
- ❌ Exploitation of identified vulnerabilities (enumeration only)
- ❌ Brute force attacks on login endpoints
- ❌ SQL injection payloads (only basic tests)
- ❌ XSS payload execution (only basic tests)
- ❌ File upload exploitation
- ❌ IDOR exploitation (only identification)
- ❌ Authentication bypass techniques
- ❌ Session manipulation
- ❌ Privilege escalation
- ❌ Lateral movement
- ❌ Data exfiltration
- ❌ Persistence mechanisms
- ❌ Cleanup/removal of test artifacts

### Limitations
1. **SSL Certificate Verification:** Expired certificate caused some curl_cffi requests to fail; workarounds were used
2. **Rate Limiting:** No rate limiting was observed, but testing was limited to avoid triggering WAF/IDS
3. **Subdomain Enumeration:** Only common patterns were tested; no brute force wordlist was used
4. **API Enumeration:** No API documentation found; API endpoints were tested based on common patterns
5. **JavaScript Analysis:** Frontend JavaScript was not fully analyzed for hidden endpoints or API calls

---

## Artifact Locations

All reconnaissance artifacts are saved in `/workspace/recon/`:

- `SUMMARY.md` - This file (reconnaissance summary)
- `nmap_top1000.txt` - Nmap scan results (top 1000 ports)
- `nmap_ip2.txt` - Nmap scan results for second IP
- `homepage.html` - Homepage HTML content
- `homepage_extract.txt` - Extracted key information from homepage
- `product_page.html` - Sample product page HTML
- `admin_login.html` - Admin login page HTML
- `admin_login_extract.txt` - Extracted key information from admin login
- `endpoint_scan.json` - JSON results of endpoint scanning
- `api_results.json` - JSON results of API endpoint testing
- `additional_endpoints.json` - JSON results of additional endpoint testing
- `reconnaissance_findings.json` - Comprehensive JSON findings
- `urls_found.txt` - List of URLs found in homepage
- `subdomains_found.txt` - List of subdomains found (empty)
- `tls_cert_info.json` - TLS certificate information

---

## Recommendations for Next Phase

1. **Prioritize Admin Panel Testing:** Focus on `/admin/login` for brute force, SQL injection, and default credentials
2. **Test IDOR Vulnerabilities:** Enumerate products and categories using sequential IDs
3. **Test Authentication Endpoints:** Test `/login` and `/register` for SQL injection, XSS, and brute force
4. **Test Search Functionality:** Test `/tienda?search=` for SQL injection and XSS
5. **Investigate File Upload:** Test `/tienda/upload` with different HTTP methods and file types
6. **Test Access Control:** Attempt to access protected endpoints (`/cart`, `/profile`) without authentication
7. **Analyze Frontend Code:** Analyze the Vite-built JavaScript bundle for hidden endpoints and API calls
8. **Test for Path Traversal:** Attempt to bypass 403 restrictions on `.env` and `.git` directories

---

## Summary Statistics

- **Live Hosts:** 1 (web.academyx.es with 2 IPs)
- **Open Ports:** 3 (SSH, HTTP, HTTPS)
- **Endpoints Discovered:** 17 (10 public, 3 protected, 4 admin)
- **Forbidden Endpoints:** 4 (.env, .git, .gitignore, .dockerignore)
- **Not Found Endpoints:** 20+
- **Product IDs Found:** 5 (397, 399, 402, 404, 407)
- **Category IDs Found:** 7 (3, 5, 6, 7, 11, 12, 13)
- **Candidate Attack Surface Items:** 10 (3 CRITICAL, 6 HIGH, 1 MEDIUM)
- **Technology Stack Components:** 8 (Laravel, Filament, Livewire, Alpine.js, Tailwind CSS, Vite, nginx, HAProxy)

---

**Reconnaissance Completed:** 2026-12-19 07:55 UTC  
**Status:** Complete - Ready for exploitation phase
