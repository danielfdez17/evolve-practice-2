# Test Accounts / Artifacts — evolve-practice-2

Date: 2026-12-19

## No persistent test account was created
Registration at `/register` requires a valid `codigo_acceso` (access code)
which was not available. All registration attempts (invalid codes and a
small bounded set of obvious guesses) were REJECTED with
"El codigo de acceso no es correcto." No account was created.

## Transient probe sessions (no cleanup needed)
- Login throttle probe generated failed login attempts for the fictitious
  email `ratelimit_probe@example.com` (no such account; nothing created).
- Login differential/default-cred probes used fictitious emails
  (`qa_test_decepticon@example.com`, `admin@*`, `test@test.com`) — all failed,
  no accounts created.

## Cleanup
None required — no accounts, uploads, or persistent artifacts were created on
the target. All testing was read-only / failed-auth probes.
