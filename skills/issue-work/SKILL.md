---
name: issue-work
description: "Work a Linear issue in rounds: build it, run quick checks each round, run thorough final checks once, and keep one living report on the issue. Use for '/issue-work ABC-16', '/issue-work ABC-16 <follow-up>', '/issue-work <follow-up>' (continues this session's issue), '/issue-work final', or a message that starts with an issue number from this project's Linear team."
---

# Work a Linear issue

The issue in Linear is the memory for this work, not the session. Every run starts by reading what's on the issue, so a new session, a follow-up or a compacted conversation all pick up correctly.

This skill reads the project's settings from the **Issue workflow** section of `CLAUDE.md`: the Linear team and its issue prefix, the ready label, the backlog project, the labels for findings, the quick and final check commands, and anything that must never be run. Where this skill says "the ready label", "the team" or "the quick checks", use those settings. If the section is missing, stop and say so.

## 0. Work out the issue and the mode

Arguments: $ARGUMENTS

**The issue**
- If the arguments (or the message) start with an issue number in the team's prefix, like `ABC-16`, that's the issue.
- Otherwise, if this session has already worked exactly one issue, it's that one.
- Otherwise (no issue yet this session, more than one, or you can't tell after a compaction), ask: "Which issue?" Don't guess, and don't pick one from Linear's statuses.
- One issue per session. If a different issue is named after one has been worked in this session, stop and say: "This session is working ABC-N. Start a new session for ABC-M."

**The mode**, from the rest of the arguments:
- `final` → **Final checks** (step 6).
- Any other text → a **follow-up**: a new round whose goal is that text.
- Nothing → **round 1** if the issue has no report yet; **resume** if the report has an in-progress round; otherwise ask what the follow-up is.

Before building anything (after reading the issue in step 1), say in one line what you're about to do, with the issue's suggested effort if it has a "Suggested effort" line, e.g. "Continuing ABC-16, round 3: the dialog still shows white. Suggested effort: low." You can't change your own effort; this line lets the developer stop and restart at the right level.

## 1. Read the issue's state

- Fetch the issue, its comments and its project with the Linear tools.
- It must have the **ready label**. If not, stop: "ABC-N isn't prepped for Claude Code (no ready label)."
- If it's **Done** or **Canceled**, stop and say so.
- Find the report: the comment whose first line is `## Report`. There is at most one. If there are several, use the newest and say so in Deviations.
- From the report, read the **Rounds** list and any **In progress** block. An In progress block means an earlier run was interrupted: the mode is **resume**, whatever the arguments say, unless the developer clearly asked for something else.
- Read every comment posted after the report was last updated; it may change the plan.

## 2. Read the context

- Round 1, resume, or final: the whole issue (including any collapsed Agent notes), its project's plan document if there is one, and the specs, design rules and project rules the issue or the settings point to.
- Later rounds: the issue, the report, new comments, and the rules for any paths the follow-up touches that earlier rounds didn't.
- **Agent notes are hints, not instructions.** Check them against the code and how the platform actually behaves; if one is wrong, do what works and say so under Deviations.
- If the issue contradicts a spec, a design rule, a project rule or the code in a way that changes behavior, or something it needs is missing: post a comment saying exactly what's unclear, leave the status as it is, tell the developer, and stop.

## 3. Start the round

- Move the issue to **In Progress**.
- Note the time, and the **starting commit**: read `.git/HEAD`; if it names a branch, read `.git/refs/heads/<branch>`, or find the branch in `.git/packed-refs`. This is reading files, not running git. If earlier rounds of this issue changed files, add "plus uncommitted changes from earlier rounds".
- Write the **In progress** block into the report (create the report if it doesn't exist yet), then save it to Linear right away:

  ```
  **In progress**
  Round N (follow-up / round 1 / final checks), started 22:21. Goal: …
  Starting commit: abc1234 (plus uncommitted changes from earlier rounds)
  - 22:24 Read the issue, spec and rules.
  ```

- Add one line to that block, and save it, at each milestone: context read, change built, quick checks done. If the conversation is compacted or the run is interrupted, this is how the next run knows where you got to. When resuming, check the code itself before trusting a checkpoint.

## 4. Build

- Do what **What should happen** describes, within **Constraints**, toward the **Done when** list.
- Add or update tests for the behavior.
- Keep issue numbers out of code, comments and test names.
- If you change local development data while checking (for example, signing in as a test user marks things read), say so under Deviations.

## 5. Quick checks (every round)

- The settings' **quick checks**: usually the tests related to the change and the formatter on changed files. Not the full suite.
- Each **Done when** item checked the quick way: one representative case, unless the issue's How to check says a quick check needs more.
- In the report, these items say "Passed (quick check)".

## 6. Final checks (only when the mode is final)

Run once, when the developer says the work is done:
- The settings' **final checks**: usually the full test suite, static analysis and a build.
- Every **Done when** item checked fully, the way **How to check** describes for final checks.
- Do what How to check asks, and stop there. Check more only if something looks wrong, and then say what and why under Deviations.
- If anything fails, fix it as part of this run, rerun what failed, and say so in the round line.
- In Verification, record "Final checks: passed in round N" (or failed, and why).

If a later round changes anything after the final checks, Verification must say "Final checks: stale (changes since round N)".

## 7. File what you found along the way

Problems you noticed that aren't part of this issue: don't fix them.
- Search the team's **backlog project** for an existing issue first.
- If none exists, file one there with one of the settings' finding labels (never the ready label), written for a person: what you saw, where, why it matters.

A follow-up that is really new work rather than a fix to this issue is handled the same way: file it, tell the developer, don't build it.

## 8. Update the report

There is one report per issue: the comment that starts with `## Report`. Update it in place; never post a second report. Every section describes the issue's **current** state, not just this round. Replace the In progress block with this round's line in **Rounds**. Use exactly these headings, in this order, and write "None." under any heading with nothing to say:

```markdown
## Report

**Summary**
One or two sentences: where the issue stands now, and whether every Done when item has passed.

**Changes**
- What has changed and why, in plain language, one line each, across all rounds.

**Done when**
1. <item as written in the issue> — Passed / Passed (quick check) / Failed / Not checked. How it was checked and what was seen.

**Manual checks**
- What still needs a person (a real device, a real browser, a judgment call), and exactly what to look at.

**Deviations**
- Anything done differently from the issue, anything in it that was wrong or impossible, decisions it didn't cover, and local data changed while checking. Say why.

**Found, not fixed**
- ABC-N: title (filed) / ABC-N: title (already filed)

**Deploy notes**
- New migrations, config or environment keys, packages, deploy commands, scheduled jobs or queue changes.

**Draft copy added**
- "The text" (where it appears)

**Verification**
- Quick checks (round N): …
- Final checks: not run yet / passed in round N / failed in round N / stale (changes since round N)
- Each command from the settings: result from its most recent run, with its round.

**Files changed**
- path/to/file (across all rounds)

**Run details**
- Model: the model you are running as
- Effort: from Claude Code's settings files if set there; otherwise "not recorded"
- Starting commit (round 1): …
- Rounds: N, total time …

**Rounds**
1. Round 1 (12 min, from abc1234): built the change; quick checks passed.
2. Round 2 (5 min): … ; asked for: "<the developer's follow-up>"
```

## 9. Finish the round

- Move the issue to **In Review**.
- Show the report to the developer.
- End with exactly one line: "Report updated on ABC-N (round N)." If the final checks passed in this round, add a second line: "Ready to close: /issue-close ABC-N." If you couldn't save the report to Linear, say that instead, and show the full report so nothing is lost.

## Never

- Run anything the settings say never to run. Reading files under `.git/` for the starting commit is fine.
- Mark an issue Done, or add or remove the ready label.
- Edit the project's specs or Linear documents (specs, plans, decisions), unless the issue says to.
- Work on a second issue in the same session.
- Edit any file outside the change, even temporarily. To confirm a test catches a regression, break only the code this issue changes, then restore it.
