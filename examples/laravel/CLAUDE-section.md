## Issue workflow

Work is tracked in Linear. To work an issue, use the `issue-work` skill; to close one, use `issue-close`.

**Settings**
- Linear team: Acme (issue prefix ACME)
- Ready label: Claude Code. Only issues with this label are prepped for Claude Code.
- Backlog project: Backlog
- Finding labels: Bug, Improvement, Idea
- Quick checks: the Pest test files for the code you touched (`php artisan test --filter=…` or the file paths) and any tests you added; `vendor/bin/pint --dirty`
- Final checks: `php artisan test`, `vendor/bin/phpstan analyse`, `npm run build` when anything under `resources/` changed
- Specs: `docs/spec/`. Read the relevant spec before changing behavior; never edit it unless an issue says to.
- Never run: git commands, unless asked in this session. Never start Sail or Docker; the app runs on Laravel Herd at its `.test` domain.

**Rules**
- Activate the `laravel-best-practices` and `testing-best-practices` skills at the start of any issue that changes application code or tests.
- If code and a spec disagree, say so; don't change either to match.
- Problems you notice that aren't part of the task: don't fix them. File them in the backlog project (search first) and mention them.
- Don't edit Linear documents (specs, plans, decisions).
- Issue numbers never appear in code, comments or test names.
- If you were working an issue and the conversation was compacted, re-read the `issue-work` skill and the issue's report before doing anything else.
