# Claude Code + Linear issue workflow

Two Claude Code skills and a few templates that let you hand Claude Code a Linear issue by its number and get back working code, a verified result, and a written record on the issue itself.

```
/issue-work ABC-16                    build it (round 1)
/issue-work ABC-16 <what's wrong>     a follow-up round
/issue-work ABC-16 final              the thorough checks, once
/issue-close ABC-16                   close it
```

It grew out of building a production Laravel app with Claude Code, where every finished task turned up three more, follow-up prompts piled up in chat, and nothing survived a cleared session. The fix was to make the issue tracker the memory instead of the conversation.

## What you get

- **Issues as prompts.** A ready issue holds everything needed to build it: context, behavior, constraints, observable "Done when" checks, and how to check them. You type the issue number, not a prompt.
- **One living report per issue.** Claude Code writes its report as a comment on the issue and rewrites it each round, so after five rounds there's one up-to-date report and a five-line history, not five reports.
- **Rounds that survive anything.** Every run starts by reading the issue and its report, not the session. Checkpoints during a round mean a compacted or interrupted session resumes where it left off.
- **Cheap rounds, thorough finish.** Each round runs only the related tests and quick checks; the full suite, static analysis and build run once, at the end. Closing is refused until they've passed on the final code.
- **Scope discipline.** Problems unrelated to the issue are filed in a backlog project instead of fixed, so one issue doesn't turn into a chain of follow-ups.
- **A clean close.** `/issue-close` checks the final checks passed, confirms manual checks with you, moves deploy notes to the top of the issue, flags spec updates instead of making them, and marks it Done.

## What's in this repo

```
skills/
  issue-work/SKILL.md      build an issue in rounds and keep its report
  issue-close/SKILL.md     verify and close a finished issue
templates/
  CLAUDE-section.md        the settings both skills read (paste into CLAUDE.md)
  issue.md                 the shape of a ready issue
examples/
  laravel/CLAUDE-section.md   the settings filled in for a Laravel project
  laravel/issue.md            a real ready issue
  report.md                   a finished report
docs/
  workflow.md              how the pieces fit, and why
```

## Setup

You need [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) and a [Linear](https://linear.app) workspace.

1. **Connect Linear to Claude Code**, using Linear's MCP server:

   ```bash
   claude mcp add --transport http linear-server https://mcp.linear.app/mcp
   ```

   Then run `/mcp` in a Claude Code session and sign in.

2. **Install the skills** in your project:

   ```bash
   mkdir -p .claude/skills
   cp -r skills/issue-work skills/issue-close .claude/skills/
   ```

3. **Add the settings.** Paste `templates/CLAUDE-section.md` into your project's `CLAUDE.md` and fill in your Linear team and prefix, your labels, and your quick and final check commands. `examples/laravel/CLAUDE-section.md` shows a filled-in version.

4. **In Linear**, create:
   - a ready label (for example "Claude Code")
   - finding labels (for example Bug, Improvement, Idea)
   - a Backlog project for anything that isn't part of a planned piece of work

5. **Start a new Claude Code session** so it loads the skills and settings.

## Using it

1. **Write an issue** with `templates/issue.md`. The parts that matter most: "Done when" (checks you could observe), and "How to check" split into quick (every round) and final (once).
2. **Add the ready label** when it's complete. Issues without the label are yours, or not ready, and Claude Code won't touch them.
3. **Run** `/issue-work ABC-16` at the issue's suggested effort.
4. **Review the report** on the issue. Follow up with `/issue-work ABC-16 <what's wrong>` as many times as needed.
5. **Finish** with `/issue-work ABC-16 final`, do any manual checks the report lists, then `/issue-close ABC-16`.

See [docs/workflow.md](docs/workflow.md) for the statuses, the report format, and the reasoning behind each rule.

## Design choices

- **The tracker is the memory.** Nothing important lives only in a conversation, so you can clear or compact sessions freely.
- **Planning and building are separate.** Claude Code never edits specs, decision records or the ready label, and never marks an issue Done. What "correct" means shouldn't change as a side effect of building something.
- **Agent notes are hints.** Technical pointers in an issue are verified against the code before they're followed. In practice this catches wrong assumptions in the plan.
- **No git required.** The report records the starting commit by reading `.git` files, so the workflow fits projects where Claude Code isn't allowed to run git.
- **Opt-in, per issue.** The ready label means you can use this for some issues and work on others yourself.

## Limitations

- Claude Code can't see or change its own effort level during a run. The issue suggests one, and the skill repeats it in its first line, so the developer can restart at the right level.
- Token usage isn't recorded in the report yet.
- Visual checks run in a headless browser. Anything that needs a real device or a real trackpad is listed under Manual checks for a person to do.

## License

MIT. See [LICENSE](LICENSE).
