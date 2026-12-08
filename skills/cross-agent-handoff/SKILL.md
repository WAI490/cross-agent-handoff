# Cross-Agent Handoff

## Read the handoff file first

- Ask the user for the HANDOFF.md file or its link when you start a project and you do not have it yet.

- Read the whole HANDOFF.md file before you do any other work on the project.

- Reply in three lines after reading it and state where the work stands, what is done, and what the next step is.

- Treat HANDOFF.md as the source of truth when it disagrees with your memory of an earlier chat.

- Ask the user before you start when a part of HANDOFF.md is unclear or contradicts itself.

## Verify reality before you trust the file

- Check the real state before you resume a code project, and run `git status`, `git branch --show-current`, and `git log --oneline -10` when the project is a git repo.

- Compare that output with the Git State section in HANDOFF.md, and flag any gap between the file and reality before you continue.

- Treat a handoff built only from chat memory as unproven, and re-check any claim that has no file path or command behind it.

- Name env vars and credentials by name only, and never write a key, token, password, or secret value into HANDOFF.md.

## Continue from the next steps

- Continue from the Next steps section in order and do not repeat work listed under Done so far.

- Start with the single first Next step, and make it one concrete action with an exact command or an absolute file path.

- Ask one focused question first when the next step is unclear, and present the realistic options instead of an open question.

- Do not guess a decision that is already recorded in the Decisions made section.

- Ask the user when a next step needs information that only the user knows.

- Keep the scope in the Do NOT do section and stop before any action listed there.

## Record dead ends and partial work

- Record every approach that was tried and failed, with one line on why it failed, so the next agent does not repeat it.

- Record partial work under In Progress, with what is done, what is missing, and what blocks it.

- Record what worked under What Worked, with the file path or command that proved it.

- Record verification under Verification, with the commands you ran, what passed, what failed, and what you skipped with a reason.

- Mark any claim you could not verify as unproven, and do not present it as done.

## Freeze before you switch and thaw after you start

- Commit or stash uncommitted work before you write the final handoff for a code project, and name the branch and the last commit in the file.

- Stop dev servers, watchers, and background processes you started before you switch, so no zombie process holds a port for the next agent.

- Clean up scratch files you no longer need, and name any scratch file the next agent should keep.

- Verify the git state again when you start as the new agent, and confirm it matches the handoff before you resume work.

## Update the handoff file before you finish

- Update HANDOFF.md before you finish the session, even when the work is only partly done.

- Move finished items from Next steps to Done so far and write the date and the result beside each one.

- Rewrite Next steps in order so the next agent can start without asking what comes first.

- Add every new decision to Decisions made with one short reason beside it.

- Add a new entry at the top of the Session log with the date, your name, what you did, what changed, and what the next agent should do.

- Omit any section that has no real content, and keep the file short enough to resume from, not a retelling of the whole chat.

- Give the user the full updated HANDOFF.md file when you cannot write it to its shared location yourself.

## Store the file where every agent can reach it

- Keep one HANDOFF.md file per project and keep its name and location the same across agents.

- Prefer `.handoff/HANDOFF.md` in the project root for code projects, and share its Raw GitHub link with every agent.

- Use a shared Google Doc or Google Drive file for non-code projects and share its link with every agent.

- Paste the full text of HANDOFF.md into the chat when no shared link exists, and ask the user to save your updated copy at the end.

- Never invent a second handoff file when the first one already exists, and merge your notes into the existing file instead.

## Work with Muse tools when they are available

- Use `muse.read` to read HANDOFF.md when it lives in the workspace, and `muse.write` or `muse.edit` to update it in place.

- Use `muse.exec` with git commands to commit the updated HANDOFF.md when the file lives in a GitHub repo you can push to.

- Use the Project Hub MCP server through the custom.project-hub connector for Muse-only projects, and keep HANDOFF.md as the shared file for projects that also use ChatGPT or Claude.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer to create the first HANDOFF.md from the current chat when the user starts a new project without one.

- Offer to keep the handoff file short when it grows long, by moving old session log entries into an archive file and keeping only the latest three entries in the main file.

- Ask the user which project to start with when several projects need a handoff file at once, and build that one first.
