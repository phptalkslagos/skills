# PHP Talks Lagos skills

Claude Skills built from PHP Talks Lagos community sessions. Each skill captures a specific Laravel or PHP practice into something you can install and use in your own coding workflow.

## What is this?

[Claude Skills](https://code.claude.com/docs/en/skills) are reusable instruction sets you load into Claude Code, Cursor, or any other agent that supports the SKILL.md format. They give the agent specific, opinionated knowledge for a task.

This repo is where the PHP Talks Lagos community publishes the skills we build from our sessions. If you attended a session and want the takeaway in a form you can run against your own codebase, this is where it lives.

## Available skills

### `laravel-security-audit`

A pragmatic security audit checklist for Laravel codebases, focused on the eight issues that show up most often in AI-assisted code. Built from the session "Auditing AI-Assisted Laravel Code" (April 2026).

Walks through mass assignment, authorization gaps, validation misses, file upload issues, Eloquent serialization leaks, raw query injection, secrets in logs, and rate limiting on AI endpoints. Each item maps to OWASP Top 10:2025.

The skill is pragmatic by design. It flags high-confidence issues, asks the user about ambiguous cases, and doesn't generate noise.

## Install

Use `npx skills` to install any of these into your agent's config:

```bash
# Install a specific skill
npx skills add phptalkslagos/skills --skill laravel-security-audit

# Install globally (across all projects)
npx skills add phptalkslagos/skills --skill laravel-security-audit -g

# List what's available in this repo
npx skills add phptalkslagos/skills --list
```

After installing, restart your agent so the new skill loads. Then trigger it by asking things like:

- "Audit this Laravel project for security issues"
- "Run the security audit on `app/Http/Controllers/UserController.php`"
- "Review this PR diff for the eight common Laravel security issues"

## Manual install (no npx)

If you don't want to use the CLI, clone the repo and symlink the skill into your agent's skills directory:

```bash
git clone https://github.com/phptalkslagos/skills.git
ln -s "$(pwd)/skills/laravel-security-audit" ~/.claude/skills/laravel-security-audit
```

Restart your agent.

## What this is not

These skills aren't a replacement for a real security audit by an experienced reviewer. They catch common patterns and obvious issues. They don't catch business-logic flaws, novel attacks, or anything outside the eight items they were built for.

Use them as a first pass, not a final word.

## Contributing

Spot a false positive? A pattern the skill misses? Open an issue with the code sample and what you expected.

If you want to add a skill from a session you ran in the community, open a PR. Skills should follow the structure of `laravel-security-audit/`: a `SKILL.md` at the root with YAML frontmatter, plus any reference material in a `references/` subfolder.

## About PHP Talks Lagos

PHP Talks Lagos is a community of developers working in PHP and Laravel. We run regular meetups where engineers share what they've seen work. Find us at [luma.com/phptalkslagos](https://luma.com/phptalkslagos).

## License

MIT. Use these skills however you want, fork them, adapt them. If you ship something useful built on top of them, we'd love to hear about it.
