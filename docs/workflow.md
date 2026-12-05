# How the workflow works

This kit turns Linear issues into the unit of work for Claude Code. A person (with an AI assistant, if they like) plans the issue; Claude Code builds it from the issue alone; the issue holds the record of what happened.

## Roles

| Who | Does | Never does |
|---|---|---|
| Developer | Decides what's ready, runs the skills, does manual checks, approves closing | |
| Planner (the developer, or an AI assistant in chat) | Writes issues to the template, keeps specs and decision records current | Writes code |
| Claude Code | Builds, checks, reports, files unrelated findings | Edits specs or decisions, marks issues Done, adds the ready label |

Keeping specs and decision records out of Claude Code's hands is deliberate: what "correct" means shouldn't change as a side effect of building something.

## Statuses and the ready label

| Status | Meaning |
|---|---|
| Backlog | Not planned yet: an idea, a bug report, something still being discussed |
| Todo | Planned |
| In Progress | Claude Code is working a round |
| In Review | A round is finished; the developer is reviewing |
| Done | Closed by `issue-close` after final checks and manual checks |

The **ready label** (for example "Claude Code") is separate from status and opt-in. It means the issue holds everything needed to build it from its number alone. Issues without it are the developer's own, or not ready, and Claude Code won't touch them.

## The loop

```mermaid
flowchart LR
    A[Plan the issue] --> B[Add ready label]
    B --> C["/issue-work ABC-16"]
    C --> D{Review}
    D -- needs changes --> E["/issue-work ABC-16 &lt;what's wrong&gt;"]
    E --> D
    D -- looks right --> F["/issue-work ABC-16 final"]
    F --> G{Final checks pass?}
    G -- no --> E
    G -- yes --> H[Manual checks]
    H --> I["/issue-close ABC-16"]
```

1. **Plan.** Write the issue with the template: context, what should happen, constraints, Done when, How to check (quick and final), and agent notes. Add a suggested effort.
2. **Run** `/issue-work ABC-16` in a new Claude Code session, at the suggested effort.
3. **Follow up** with `/issue-work ABC-16 <what's wrong>`, or just `/issue-work <what's wrong>` in the same session. Each follow-up is a round.
4. **Finish** with `/issue-work ABC-16 final`, which runs the thorough checks once.
5. **Check by hand** whatever the report lists under Manual checks.
6. **Close** with `/issue-close ABC-16`.

## One living report

Every issue has exactly one report: a comment that starts with `## Report`. Each round rewrites it in place to describe the issue's current state, and adds one line to its **Rounds** list. After five rounds there's still one report, plus a five-line history.

Sections, in order: Summary, Changes, Done when, Manual checks, Deviations, Found not fixed, Deploy notes, Draft copy added, Verification, Files changed, Run details, Rounds (and Closed, once closed).

## Quick checks every round, final checks once

Each round runs only quick checks: the related tests, the formatter, and each Done when item checked the cheap way. The full suite, static analysis, the build and any thorough comparisons run once, in `final`. The report says "Final checks: not run yet" until then, and "stale" if anything changes afterward, and `issue-close` refuses to close without them. A typical issue runs its expensive checks once instead of once per round.

## Surviving new sessions and compaction

The skill never trusts the session's memory. Every run starts by reading the issue, its report and newer comments. While a round runs, an **In progress** block in the report records a checkpoint at each milestone. If the conversation is compacted or the run is interrupted, the next `/issue-work` finds that block and resumes the round instead of starting over. A line in `CLAUDE.md` tells Claude Code to re-read the skill and the report after a compaction.

## Findings go to the backlog, not into the work

Problems Claude Code notices that aren't part of the issue are filed in the backlog project (after searching for an existing issue) and listed under "Found, not fixed". This is the main defense against an issue turning into a chain of unrelated follow-ups. Fix immediately only what a user would see, what risks data or money, or what the issue itself got wrong.

## Suggested effort

Claude Code can't change its own effort mid-run, so the issue suggests one and the skill repeats it in its first line. Low for small, well-understood changes; medium for most features; high for tricky work (data changes, security, anything touching many files). Running a one-line change at the highest effort mostly buys extra, unrequested checking.

## Starting commit without git

The report records the commit a round started from, read from `.git/HEAD` and the branch ref files. That's reading files, not running git, so it works even in projects where Claude Code is told never to run git commands.
