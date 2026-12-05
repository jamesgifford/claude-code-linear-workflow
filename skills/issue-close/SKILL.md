---
name: issue-close
description: "Close a Linear issue that the issue-work skill has finished: check the final checks passed and aren't stale, confirm manual checks with the developer, move deploy notes into the description, flag any spec or decision updates, add a closing note to the report, and mark it Done. Use for '/issue-close ABC-16' or '/issue-close' (this session's issue)."
---

# Close a Linear issue

Arguments: $ARGUMENTS

This skill reads the same **Issue workflow** settings in `CLAUDE.md` as `issue-work`.

## 1. Work out the issue

- If the arguments start with an issue number in the team's prefix, like `ABC-16`, that's the issue.
- Otherwise, if this session has worked exactly one issue, it's that one. Say which: "Closing ABC-16."
- Otherwise ask: "Which issue?" Don't guess.

## 2. Check it's ready to close

Fetch the issue and its comments with the Linear tools, and find the report (the comment whose first line is `## Report`). Stop, and say exactly why, if any of these is true:

- The issue isn't **In Review**. (Done or Canceled: already closed. Todo or In Progress: not finished.)
- There's no report, or the report still has an **In progress** block.
- Verification doesn't say "Final checks: passed in round N", or says they're stale or failed.
- Any **Done when** item is Failed or Not checked.
- A comment was posted after the report's last update that asks for a change. Point to it; that's a follow-up round (`/issue-work ABC-N <follow-up>`), not a close.

## 3. Confirm the manual checks

If the report's **Manual checks** section lists anything other than "None.", show the list to the developer and ask: "Have you done these, and did they look right?"
- Yes: continue, and note it.
- No, or something looked wrong: stop. Suggest `/issue-work ABC-N <what was wrong>` for a fix, and close nothing.

Never close on a manual check the developer hasn't confirmed in this session.

## 4. Move deploy notes up

If **Deploy notes** isn't "None.", add a section at the very top of the issue's description:

```markdown
## Deploy notes
- … (copied from the report)
```

Change nothing else in the description.

## 5. Flag spec and decision updates

Read the issue, the report's Changes and Deviations, and the specs the settings point to. If the finished work changed behavior that a spec or decision record describes, or made a decision those don't yet record, post one comment on the issue:

```markdown
**Doc updates needed**
- Spec (<area>): … what's now different
- Decisions: … the decision to record
```

Don't make those edits yourself: specs and decision records are kept outside Claude Code, and the comment is how they get picked up. If nothing needs updating, post nothing and say so in the closing note.

## 6. Add the closing note

Edit the report comment in place (never a new comment) and add, at the very end:

```markdown
**Closed**
<date and time>, after the final checks in round N. Manual checks: confirmed by the developer / none. Deploy notes: moved to the description / none. Doc updates: flagged in a comment / none needed.
```

Change nothing else in the report.

## 7. Mark it Done

- Move the issue to **Done**.
- End with exactly one line: "Closed ABC-N." Add "Doc updates flagged." if you posted that comment.

## Never

- Run anything the settings say never to run.
- Edit specs, Linear documents or decision records.
- Change code. Anything that needs changing means the issue isn't ready to close.
- Add or remove the ready label.
- Close more than one issue per run.
