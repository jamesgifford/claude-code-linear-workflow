<!--
Paste this section into your project's CLAUDE.md and fill in every <placeholder>.
Both skills read their settings from here. Keep it outside any block another
tool regenerates (for example Laravel Boost's guidelines block).
-->

## Issue workflow

Work is tracked in Linear. To work an issue, use the `issue-work` skill; to close one, use `issue-close`.

**Settings**
- Linear team: <Team name> (issue prefix <ABC>)
- Ready label: <Claude Code>. Only issues with this label are prepped for Claude Code.
- Backlog project: <Backlog>
- Finding labels: <Bug>, <Improvement>, <Idea>
- Quick checks: <the tests related to the change>, <formatter on changed files>
- Final checks: <full test suite>, <static analysis>, <build, when front-end files changed>
- Specs: <docs/spec/>. Read the relevant spec before changing behavior; never edit it unless an issue says to.
- Never run: <git commands, unless asked in this session>

**Rules**
- If code and a spec disagree, say so; don't change either to match.
- Problems you notice that aren't part of the task: don't fix them. File them in the backlog project (search first) and mention them.
- Don't edit Linear documents (specs, plans, decisions).
- Issue numbers never appear in code, comments or test names.
- If you were working an issue and the conversation was compacted, re-read the `issue-work` skill and the issue's report before doing anything else.
