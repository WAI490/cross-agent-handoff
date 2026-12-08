# HANDOFF.md template

Copy this file as .handoff/HANDOFF.md for each project. Omit any section that has no real content.

```markdown
# Project Handoff — [project name]

Last updated: [date] by [agent name: Muse / ChatGPT / Claude]
Status: [one sentence on where the work stands]

## 1. Goal
[the final goal of the project in two or three lines]

## 2. Git State
Branch: [branch name]
Last commit: [sha and subject]
Uncommitted changes: [none, or a brief summary]

## 3. Done so far
- [x] [finished work, with date and result]

## 4. In Progress
- [partial work, what is done, what is missing, what blocks it]

## 5. Next steps (in order)
1. [next step, one concrete action with an exact command or absolute file path]
2. [the step after that]

## 6. Decisions made
- [decision] — [one short reason]

## 7. What Worked
- [approach that succeeded, with file path or command]

## 8. Tried and ruled out
- [approach that failed] — [why it failed, so the next agent does not repeat it]

## 9. Verification
- Ran: [command] — passed / failed / skipped with reason
- Unproven claims: [anything not yet verified]

## 10. Open questions / Waiting for user
- [a question only the user can answer]

## 11. Important files / links
- [file path or link, with one short note]

## 12. Do NOT do / Constraints
- [an action that must not happen, for example do not buy without approval]

## 13. Session log (latest first)
### [date] — [agent name]
- What was done:
- What changed:
- What the next agent should do:
```

Start prompt to give a new agent with this file:

> First read HANDOFF.md completely. Then reply in 3 lines: where we are, what is done, and what is the next step. Then continue from "Next steps" — do not repeat done work, do not guess what is already decided. If something in HANDOFF.md is unclear, ask before starting.

End prompt to give the agent before it finishes:

> Before finishing, update HANDOFF.md: move finished items from "Next steps" to "Done so far", update "Next steps" in order, add any new decisions to "Decisions made", and add a new entry at the top of "Session log" with today's date, what you did, and what the next agent should do. Give me the updated full file.
