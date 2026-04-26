# OWASP Top 10:2025 mapping

How each of the eight checks maps back to OWASP. Use this when explaining findings to teams who want the standards-based justification.

OWASP Top 10:2025 categories (full list):
- A01: Broken Access Control
- A02: Security Misconfiguration
- A03: Software Supply Chain Failures
- A04: Cryptographic Failures
- A05: Injection
- A06: Insecure Design
- A07: Authentication Failures
- A08: Software or Data Integrity Failures
- A09: Security Logging and Alerting Failures
- A10: Mishandling of Exceptional Conditions

## Check-to-OWASP mapping

| Check | Primary OWASP category | Secondary | Notes |
|---|---|---|---|
| 1. Mass assignment | A06: Insecure Design | A04: Cryptographic Failures | Mass assignment is design-level. Crypto category applies when the privilege escalation exposes credentials. |
| 2. Authorization gaps | A01: Broken Access Control | — | This is the literal #1 OWASP item. Most consequential category. |
| 3. Validation that misses | A06: Insecure Design | A05: Injection | Insecure design when bounds aren't thought through. Injection when validation gaps lead to downstream injection attacks. |
| 4. File upload | A01: Broken Access Control | A06: Insecure Design | Path traversal is access control. Missing MIME validation is design. |
| 5. Eloquent serialization leaks | A01: Broken Access Control | A04: Cryptographic Failures | Returning credentials/tokens in API responses is access control failure plus crypto exposure. |
| 6. Raw queries | A05: Injection | — | Textbook SQL injection. |
| 7. Secrets in logs | A09: Logging Failures | A02: Misconfiguration | A09 was renamed to "Security Logging and Alerting Failures" in 2025. |
| 8. Rate limiting on AI endpoints | A06: Insecure Design | — | Lack of abuse modeling is the design failure. Some argue this should also map to A02 (misconfig). |

## How to phrase findings to teams

When reporting an issue, use both the framework-level description and the OWASP reference.

Good:
> Mass assignment in `UserController@update`. The controller passes `$request->all()` to `User::update()`, and the User model's `$fillable` array includes `is_admin`. This maps to OWASP A06:2025 (Insecure Design). Fix: switch to `$request->validated()` from a Form Request that excludes admin fields.

Less useful:
> Mass assignment vulnerability detected.

The OWASP reference matters for:
- Compliance documentation
- Convincing leadership the issue is real
- Connecting to broader security training

It doesn't matter for:
- The actual fix (which is Laravel-specific, not OWASP-specific)
- Quick scans where speed is more useful than provenance

## Citing OWASP in writing

The 2025 OWASP Top 10 lives at `https://owasp.org/Top10/2025/`. Each category has its own page, e.g. `https://owasp.org/Top10/2025/A01_2025-Broken_Access_Control/`.

The OWASP Laravel Cheat Sheet is at `https://cheatsheetseries.owasp.org/cheatsheets/Laravel_Cheat_Sheet.html`. It's framework-specific and more practical than the Top 10 for Laravel developers.

When linking in reports, prefer the Cheat Sheet URL for Laravel-specific guidance and the Top 10 URL for the broader risk category.
