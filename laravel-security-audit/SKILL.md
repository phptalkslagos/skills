---
name: laravel-security-audit
description: Audit a Laravel codebase for the eight most common security issues that show up in AI-assisted code. Use this skill when a user asks to "audit", "review", "security check", or "scan" a Laravel project, controller, model, request class, or PR for vulnerabilities. Also use when the user mentions OWASP, mass assignment, authorization gaps, IDOR, validation issues, file upload security, Eloquent serialization leaks, SQL injection via whereRaw, secrets in logs, or rate limiting on AI/LLM endpoints. The skill is pragmatic — it flags high-confidence issues, asks the user before making judgments on ambiguous cases, and won't generate noise. Originally built from the PHP Talks Lagos session "Auditing AI-Assisted Laravel Code".
---

# Laravel security audit

A pragmatic checklist Claude runs against Laravel codebases to catch the eight most common security issues that show up in AI-assisted code. Each item maps to OWASP Top 10:2025.

## How this skill works

When triggered, Claude:

1. Identifies the scope. If the user gives a single file, audit just that file. If they give a folder or repo, walk it. If they give a PR diff, audit only the changed lines plus their surrounding context (the function the change lives in).
2. Walks through the eight checks below, in order. For each, scans the relevant file types, applies the detection rules, and decides if the result is a high-confidence flag, an ambiguous case, or clean.
3. Reports findings in a structured format (see "Output format" at the bottom). One section per item. Counts at the top.
4. For ambiguous cases, asks the user before flagging. Does not flood the report with maybes.

## The pragmatic stance

Flag things only when the evidence is strong. When in doubt, ask. The signal that matters: would a Laravel security reviewer with five years of experience flag this on a PR? If yes, flag it. If they'd ask "what's this for?" before deciding, ask the user the same question before flagging.

False positives kill skills. People stop using them. The cost of missing one issue is usually lower than the cost of the user losing trust in the audit.

## The eight checks

### 1. Mass assignment

**What to look for:**
- Calls to `->update($request->all())`, `->fill($request->all())`, `->create($request->all())`, or `new Model($request->all())`
- Models that don't define `$fillable` or `$guarded` (run `grep -r "extends Model" app/Models/` and check each one)
- Models with `$guarded = []` (which disables protection entirely)

**High-confidence flag:**
- `$request->all()` passed directly to any mass-assignment method, in any controller method that handles a public route

**Ambiguous (ask user):**
- The model has `$fillable` set but it includes fields like `is_admin`, `role_id`, `permissions`, `verified_at`, `email_verified_at` — could be intentional in admin contexts. Ask: "Is this controller behind admin-only middleware?"
- Use of `$request->only([...])` with an explicit allowlist — usually fine, but flag if the allowlist contains sensitive-sounding fields

**Clean:**
- `$request->validated()` from a Form Request
- Explicit `$request->only(['name', 'email'])` with non-sensitive fields
- Models with properly scoped `$fillable` that excludes privileged fields

**OWASP mapping:** A04:2025 (Cryptographic Failures — for privilege escalation paths), A06:2025 (Insecure Design)

### 2. Authorization gaps

**What to look for:**
- Controller methods that accept a model via route binding (`update(User $user)`, `destroy(Post $post)`) but never call `$this->authorize()`, `Gate::allows()`, or check ownership manually
- Routes that have `auth` middleware but no policy enforcement in the controller
- Resource controllers (`Route::resource(...)`) without corresponding policies

**High-confidence flag:**
- Any controller method that mutates a resource (`update`, `destroy`, `store`) on a model the user could own (Post, Comment, Order, User, Document, etc) and does not call `$this->authorize()` or equivalent. Especially flag `destroy` methods.

**Ambiguous (ask user):**
- Controller with no auth check, but the route appears to be admin-only based on route prefix (`/admin/*`). Ask: "Is this protected by an admin middleware in routes/web.php or routes/api.php?"
- The model doesn't have an obvious owner field (`user_id`, `team_id`, etc). Ask: "Should every authenticated user be able to access this resource, or is there ownership logic that should be enforced?"

**Clean:**
- `$this->authorize('action', $model)` called before mutation
- `Gate::allows(...)` check
- Manual ownership check like `if ($post->user_id !== auth()->id()) abort(403)`
- Route group with both `auth` and an authorization middleware (like `can:`)

**OWASP mapping:** A01:2025 (Broken Access Control)

### 3. Validation that misses the attack

**What to look for:**
- Form Request rules or inline `$request->validate()` calls that only check types, not bounds or domain constraints
- Numeric fields with no `min` / `max`
- Foreign-key-like fields (`user_id`, `team_id`, `parent_id`) without `exists:` rule
- Free-text fields with no `max` length (DoS vector)

**High-confidence flag:**
- Field named `*_id` validated only as `integer` or `numeric`, no `exists:table,column`
- Field named `amount`, `quantity`, `price`, `count`, validated only as `numeric` with no `min` or `max`
- String fields with no `max` rule — especially `description`, `content`, `notes`, `bio`

**Ambiguous (ask user):**
- A custom Rule class is in use. Don't try to read its behavior. Ask: "Does the custom rule X enforce bounds beyond type?"

**Clean:**
- Bounded validation: `['integer', 'min:1', 'exists:users,id']` style
- Custom rules with clear semantic enforcement

**OWASP mapping:** A03:2025 (Software Supply Chain — for the indirect attacks), A05:2025 (Injection — for the validation bypass cases), A06:2025 (Insecure Design)

### 4. File upload

**What to look for:**
- `$request->file()` calls without corresponding validation rules covering `file`, `mimes:`, and `max:`
- `storeAs()` calls where the second argument is user-controlled (from `$request`)
- `getClientOriginalName()` used as the storage filename
- Storage disks set to `public` for sensitive uploads

**High-confidence flag:**
- `$file->storeAs($path, $request->input('filename'))` or any pattern where the user controls the filename
- `$file->getClientOriginalName()` passed to a storage method
- Upload route that accepts files with no `mimes:` validation

**Ambiguous (ask user):**
- Upload uses `store()` (server-named) but no MIME validation. Ask: "Is this upload meant to be public or private? Should we add MIME and size validation?"

**Clean:**
- `validate(['file' => ['required', 'file', 'mimes:pdf,docx', 'max:10240']])` plus `$file->store('uploads', 'private')`
- Use of `hashName()` or `extension()` from Laravel's UploadedFile

**OWASP mapping:** A01:2025 (Broken Access Control — path traversal), A03:2025 (Supply Chain), A06:2025 (Insecure Design)

### 5. Eloquent serialization leaks

**What to look for:**
- Models without `$hidden` defined that have sensitive columns (`password`, `remember_token`, `two_factor_secret`, `api_token`, anything with `secret`, `token`, `key` in the name)
- Controllers returning models directly: `return User::find($id)`, `return $user`, `return $user->toArray()`
- API endpoints returning raw models without API Resource classes
- Use of `with()` to eager-load relationships, then returning the model — risk of leaking related data

**High-confidence flag:**
- A model has columns matching the sensitive-name pattern AND the model class has no `$hidden` array AND any controller returns instances of this model in a JSON response
- `User` model's `$hidden` doesn't include `password` and `remember_token` (these are Laravel defaults but check)

**Ambiguous (ask user):**
- A controller returns a model with `$hidden` set, but you can't tell if all sensitive fields are covered. Ask: "Should I check the $hidden array on Model X against its migration?"
- Use of `makeVisible()` — could be deliberately exposing a field. Ask before flagging.

**Clean:**
- Returns wrapped in API Resource classes (`new UserResource($user)`)
- Models with thorough `$hidden` arrays
- Explicit `->only(['id', 'name'])` projections

**OWASP mapping:** A01:2025 (Broken Access Control), A04:2025 (Cryptographic Failures — for credential exposure)

### 6. Raw queries with interpolation

**What to look for:**
- `whereRaw()`, `selectRaw()`, `havingRaw()`, `orderByRaw()`, `DB::raw()`, `DB::statement()`, `DB::select()` calls
- String concatenation or interpolation inside the SQL string of any of the above
- Variables from `$request` reaching any raw SQL string

**High-confidence flag:**
- `whereRaw("column = '$variable'")` or `whereRaw("column = " . $variable)`
- `DB::select("SELECT * FROM users WHERE id = $id")`
- Any raw SQL string containing `$request`, `$_GET`, `$_POST`, or any variable not from a hardcoded constant

**Ambiguous (ask user):**
- `whereRaw('column = ?', [$variable])` — this is the *correct* pattern with bindings. Don't flag. Confirm if anything looks weird about the binding count.

**Clean:**
- Eloquent query builder methods (`where()`, `whereIn()`, `whereBetween()`)
- `whereRaw('column = ?', [$value])` with bindings array
- `DB::select('... WHERE id = ?', [$id])` with bindings

**OWASP mapping:** A05:2025 (Injection)

### 7. Secrets in logs

**What to look for:**
- `Log::*` calls that include `config()`, `env()`, `$request->all()`, `$request->input()`, or full request objects in the context array
- Job classes that don't redact prompt content or API responses before serializing
- Horizon dashboard exposed publicly (check `config/horizon.php` and `routes/web.php`)
- Telescope enabled in production (check `config/telescope.php` for enabled => env('TELESCOPE_ENABLED'))

**High-confidence flag:**
- `Log::info('...', ['config' => config('services.openai')])` or any pattern logging entire config sections
- `Log::*('...', ['request' => $request->all()])` in any controller
- Job class that has `$prompt` or `$apiKey` as a public property without redaction

**Ambiguous (ask user):**
- Log call with a generic context array. Ask: "Does the array passed to Log::X contain any sensitive fields? Specifically, does it include user content, API responses, or config values?"

**Clean:**
- Log calls with metadata only: user_id, prompt_length, model_name, timestamp
- Use of Laravel's redaction features or a custom log formatter

**OWASP mapping:** A02:2025 (Security Misconfiguration), A09:2025 (Security Logging and Alerting Failures)

### 8. Rate limiting on AI / LLM endpoints

**What to look for:**
- Routes that call OpenAI, Anthropic, or other LLM providers without `throttle:` middleware
- Controllers that make LLM calls without per-user budget checks
- Queue jobs that retry indefinitely on LLM call failures (potential cost amplification)

**High-confidence flag:**
- A route that contains `/ai`, `/chat`, `/generate`, `/summarize`, `/embed`, or imports an LLM SDK in its controller, and has no `throttle:` middleware in the route definition or controller constructor
- A queue job that calls an LLM API with no `$tries` limit set or `$tries` greater than 3

**Ambiguous (ask user):**
- A throttle exists but seems generous (e.g., `throttle:60,1`). Ask: "Is 60 requests per minute per user the intended budget for this AI endpoint?"

**Clean:**
- `throttle:10,1` or stricter on AI routes
- Per-user token budget checks before the LLM call
- Jobs with `$tries = 3` or fewer

**OWASP mapping:** A06:2025 (Insecure Design)

## Output format

Claude reports findings in this structure. Use Markdown for readability.

```
# Laravel security audit

Scope: <path or files audited>
Items checked: 8 of 8
Findings: <count> high-confidence, <count> needing user input, <count> clean

---

## 1. Mass assignment — <STATUS>

<status options: FLAGGED, NEEDS INPUT, CLEAN>

<For FLAGGED items, list each with file:line and the offending pattern>
<For NEEDS INPUT items, ask the user the disambiguation questions>
<For CLEAN, just say "No issues found.">

[... repeat for items 2–8]

---

## Summary

<2-3 sentences calling out the most important findings, in priority order>
<If everything was clean, say so plainly>
```

## What this skill does NOT do

Be honest about scope:
- Doesn't run live exploits or active scanning
- Doesn't audit JavaScript, frontend code, or non-Laravel PHP
- Doesn't check for CSRF protection (Laravel handles this by default; flagging it would be noise)
- Doesn't check for XSS in Blade templates (separate concern, different skill)
- Doesn't check infrastructure (`.env` exposure, server config, TLS)
- Doesn't replace a real security audit by a human reviewer

If a user asks for any of these, point them at OWASP's Laravel Cheat Sheet (`cheatsheetseries.owasp.org/cheatsheets/Laravel_Cheat_Sheet.html`) and the OWASP Top 10:2025 list (`owasp.org/Top10/2025`).

## Reference files

- `references/detection-patterns.md` — concrete code patterns and grep commands for each check (load when running an audit on a real codebase)
- `references/owasp-mapping.md` — full mapping of each item to OWASP Top 10:2025 categories with citations
