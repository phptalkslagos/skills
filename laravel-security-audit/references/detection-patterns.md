# Detection patterns

Concrete patterns Claude uses when running the audit on a real codebase. Each section gives the grep commands or code patterns to search for, plus the false-positive guards.

## 1. Mass assignment

**Grep patterns:**

```bash
# Direct $request->all() into mass assignment
grep -rn "->update(\$request->all())" app/Http/
grep -rn "->fill(\$request->all())" app/Http/
grep -rn "->create(\$request->all())" app/Http/
grep -rn "new \w\+(\$request->all())" app/Http/

# Models without $fillable or $guarded
grep -L "\$fillable\|\$guarded" app/Models/*.php

# $guarded = [] (disabled protection)
grep -rn '\$guarded\s*=\s*\[\]' app/Models/
```

**False-positive guards:**
- Skip controllers in `app/Http/Controllers/Admin/` if they're behind `auth.admin` middleware (verify in routes)
- Skip seeders, factories, and console commands

## 2. Authorization gaps

**Grep patterns:**

```bash
# Find controllers with mutation methods
grep -rn "public function \(update\|destroy\|store\)" app/Http/Controllers/

# In each match, check if $this->authorize, Gate::, or can() is present in the same method
# This requires reading the file, not just grep — ask Claude to open and inspect
```

**Heuristic:**
For every controller method that takes a route-bound model and does not include any of:
- `$this->authorize(`
- `Gate::allows(`
- `Gate::denies(`
- `auth()->user()->can(`
- `->user_id !== auth()->id()` (manual ownership check)

...flag it, unless the route is in an admin-only group.

**Routes to cross-reference:**

```bash
# Pull all route definitions and their middleware
grep -rn "Route::" routes/
```

Look for `->middleware(['auth', 'can:...'])` patterns — those substitute for in-controller checks.

## 3. Validation

**Grep patterns:**

```bash
# Find all FormRequest classes
find app/Http/Requests -name "*.php"

# Find all inline validate() calls
grep -rn "->validate(\[" app/Http/Controllers/
grep -rn "Validator::make(" app/
```

**For each validation rules array, check:**
- Every `*_id` field has `exists:` rule
- Every `numeric|integer` field has `min:` (and probably `max:`)
- Every `string` field has `max:`

**Regex patterns to flag:**

```regex
'\w+_id'\s*=>\s*\[?'?integer'?\]?,?$         # ID without exists rule
'amount|quantity|price|count'\s*=>\s*\[?'?numeric'?\]?,?$   # money/count without bounds
'string'(?!.*max:)                            # string without max
```

## 4. File upload

**Grep patterns:**

```bash
# Storage calls
grep -rn "->storeAs(" app/Http/
grep -rn "->store(" app/Http/
grep -rn "getClientOriginalName" app/

# Routes with file uploads
grep -rn "\$request->file(" app/Http/
```

**For each match:**
- If `storeAs(` and the second arg references `$request`, flag immediately
- If `getClientOriginalName()` is used as a filename, flag immediately
- If `$request->file(...)` exists in a controller method, check the corresponding FormRequest or inline validate for `mimes:` and `max:` rules

## 5. Eloquent serialization leaks

**Detection workflow:**

1. List all models in `app/Models/`
2. For each model, read its migration file from `database/migrations/`
3. Identify columns matching the sensitive pattern: `password|secret|token|key|api_|2fa|two_factor|remember`
4. Check if the model has `$hidden` set and includes those columns
5. If not, search controllers for any return statement using this model

**Sensitive column regex:**

```regex
\b(password|.*_secret|.*_token|.*_key|api_\w+|2fa_\w+|two_factor_\w+|remember_token|recovery_codes)\b
```

**Controller return patterns to find:**

```bash
grep -rn "return.*::find" app/Http/Controllers/
grep -rn "return \$\w*->toArray()" app/Http/Controllers/
grep -rn "return response()->json(\$\w*)" app/Http/Controllers/
```

## 6. Raw queries

**Grep patterns:**

```bash
grep -rn "whereRaw\|selectRaw\|havingRaw\|orderByRaw" app/
grep -rn "DB::raw\|DB::select\|DB::statement\|DB::unprepared" app/
```

**For each match, check the SQL string:**

Flag if the string contains:
- A `$variable` interpolated directly: `whereRaw("col = '$x'")`
- String concatenation with a variable: `whereRaw("col = " . $x)`

Don't flag if:
- The SQL string is a literal with `?` placeholders and bindings array follows: `whereRaw('col = ?', [$x])`
- All interpolated values are hardcoded constants

**Regex:**

```regex
(whereRaw|selectRaw|DB::(raw|select|statement))\s*\(\s*["'][^"']*\$\w+[^"']*["']
```

## 7. Secrets in logs

**Grep patterns:**

```bash
# Log calls with potentially sensitive context
grep -rn "Log::" app/ | grep -E "config\(|env\(|\\\$request->all|\\\$request->input"

# Job classes
find app/Jobs -name "*.php"

# Telescope/Horizon production config
grep -n "TELESCOPE_ENABLED\|TELESCOPE_DRIVER" .env.example
grep -rn "Horizon::auth" app/Providers/
```

**For each `Log::*` call:**
- If the context array contains `config(...)`, flag
- If the context array contains `$request->all()` or `$request->input()` (without specific safe field names), flag
- If the context array references a property containing `password`, `token`, `secret`, `key`, `api`, flag

**For Job classes:**
- Read the public properties
- If any property name matches the sensitive pattern, flag — public properties on jobs are serialized

## 8. Rate limiting

**Grep patterns:**

```bash
# Find routes with AI/LLM keywords
grep -rn "Route::" routes/ | grep -iE "ai|chat|generate|summari[sz]e|embed|complet|prompt"

# Find LLM SDK imports in controllers
grep -rn "use OpenAI\|use Anthropic\|use Laravel\\\\Ai\\\\" app/Http/Controllers/
grep -rn "use OpenAI\|use Anthropic\|use Laravel\\\\Ai\\\\" app/Services/

# Queue jobs that call LLMs
grep -rln "OpenAI\|Anthropic\|->prompt(" app/Jobs/
```

**For each matched route:**
- Check if `->middleware(...)` includes `throttle:` 
- If no throttle, flag

**For matched jobs:**
- Check `public $tries` value
- If `$tries` is unset (defaults to no limit) or > 3, flag
- Check for `public $backoff` — exponential backoff helps but doesn't replace `$tries` cap

## General workflow

When running the full audit:

1. Identify the project root by looking for `composer.json` and `artisan`
2. Confirm it's a Laravel project (check `composer.json` for `laravel/framework`)
3. Note the Laravel version (informs which docs URLs apply)
4. Walk the eight checks in order
5. Aggregate findings into the output format from SKILL.md
6. Don't run scripts that modify files. Read-only audit.

If `app/` doesn't exist or the structure looks non-standard, ask the user to confirm the project layout before proceeding.
