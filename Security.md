# Security

AdExcellence was hardened from a typical student project into a security-clean app.
**CodeQL code scanning currently reports 0 open alerts** (down from 30).

## What was fixed

- **SQL injection** - every query is now **parameterized** (`SqlParameter`); no
  string-concatenated SQL anywhere.
- **Password hashing** - passwords are stored as **PBKDF2** hashes
  (`App_Code/SecurityHelper.cs`, 100k iterations, per-password salt) with a
  backward-compatible fallback for legacy plain-text values.
- **Password disclosure** - "Forgot Password" no longer reveals the stored
  password/hash by email.
- **Exception leakage** - errors no longer echo exception details to the page.
- **Global error handling** - a custom `Error.aspx` + `customErrors` redirect.
- **Security headers** - `X-Frame-Options: SAMEORIGIN`, `X-Content-Type-Options: nosniff`.
- **ViewState integrity** - a fixed `machineKey` (injected from secrets) so ViewState
  validation survives app-pool recycles on shared hosting.

## Secrets management

No secrets are committed. `Web.config` keeps placeholders; the real values (DB
password, Web Deploy password, machineKey) are injected at deploy time from
**GitHub Secrets**. Connection strings use SQL auth on the host.

## Scanning & monitoring

- **CodeQL** (`.github/workflows/codeql.yml`) scans C# on every push + weekly.
- **Dependabot alerts** and **secret scanning / push protection** are enabled.
- **Branch**: `main` is the deploy branch; CI builds on every push.

## Reporting

See [SECURITY.md](https://github.com/laveshparyani/AdExcellence/blob/main/SECURITY.md)
for private vulnerability reporting.

## Known limitations (academic scope)

- Self-service password reset is not implemented (would need email/OTP).
- Payment is illustrative (no real gateway integration).
