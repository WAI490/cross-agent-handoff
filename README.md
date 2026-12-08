# Cross-Agent Handoff

Continue work across different AI agents — Muse, ChatGPT, Claude, Gemini, Claude Code, Codex — with one shared `HANDOFF.md` file that every agent reads first and updates last.

No MCP server, no deployment, no shared account needed. The file is the shared memory.

## The idea in 30 seconds

1. One file per project: `.handoff/HANDOFF.md`
2. Every agent reads it first, continues from **Next steps**, and updates it before finishing
3. The file records the goal, what is done, what is in progress, dead ends, decisions, verification, and the next concrete step

## Install

### Claude Code / Codex / Cursor and other CLI agents

```bash
npx skills add WAI490/cross-agent-handoff --skill cross-agent-handoff
```

Or copy the skill folder into your agent's skills directory:

```bash
# Claude Code
cp -r skills/cross-agent-handoff ~/.claude/skills/

# Codex
cp -r skills/cross-agent-handoff ~/.codex/skills/
```

### Muse

The skill is already a Muse custom skill (`cross_agent_handoff`). It reads and updates `HANDOFF.md` in the workspace with `muse.read`, `muse.write`, and `muse.edit`.

### ChatGPT / Claude web (no install)

Copy `skills/cross-agent-handoff/SKILL.md` into the chat at the start of a project, or paste it into Project Instructions. The portable start and end prompts are in `skills/cross-agent-handoff/references/handoff-template.md`.

## Use

**Starting with a new agent, send this with the file (or its Raw GitHub link):**

> First read HANDOFF.md completely. Then reply in 3 lines: where we are, what is done, and what is the next step. Then continue from "Next steps" — do not repeat done work, do not guess what is already decided. If something in HANDOFF.md is unclear, ask before starting.

**Before the agent finishes, send this:**

> Before finishing, update HANDOFF.md: move finished items from "Next steps" to "Done so far", update "Next steps" in order, add any new decisions to "Decisions made", and add a new entry at the top of "Session log" with today's date, what you did, and what the next agent should do. Give me the updated full file.

## What a good handoff contains

- **Goal** — the final goal in two or three lines
- **Git State** — branch, last commit, uncommitted changes, verified with `git status`, not from chat memory
- **Done so far** — finished work, with date and result
- **In Progress** — partial work, what is missing, what blocks it
- **Next steps** — in order, each one a concrete action with an exact command or absolute file path
- **Decisions made** — with one short reason each
- **What Worked** — approaches that succeeded, with proof
- **Tried and ruled out** — dead ends, with why each failed, so the next agent does not repeat them
- **Verification** — commands run, what passed, failed, or was skipped, and what is still unproven
- **Open questions** — only the user can answer these
- **Do NOT do** — actions that must not happen

## Rules

1. No agent starts without reading `HANDOFF.md`.
2. No agent finishes without updating `HANDOFF.md`.
3. When two agents say different things, `HANDOFF.md` is right, not chat memory.
4. A handoff built only from chat memory is worse than no handoff — verify with `git status`, `git branch --show-current`, and `git log --oneline -10` for code projects.
5. Never write a secret value into `HANDOFF.md`. Environment variable and credential names only.
6. Omit any section with no real content.

## راهنمای فارسی

این اسکیل کار را بین ایجنت‌های مختلف ادامه می‌دهد — Muse ،ChatGPT ،Claude ،Gemini ،Claude Code ،Codex — با یک فایل مشترک `HANDOFF.md` که هر ایجنت اول آن را می‌خواند و آخر آن را آپدیت می‌کند. بدون MCP، بدون سرور و بدون اکانت مشترک.

### نصب به فارسی

برای Claude Code و Codex و بقیه ایجنت‌های ترمینالی، با یک دستور نصب می‌شود:

```bash
npx skills add WAI490/cross-agent-handoff --skill cross-agent-handoff
```

برای ChatGPT و Claude وب نصب لازم نیست: متن فایل `skills/cross-agent-handoff/SKILL.md` را در ابتدای پروژه در چت بفرست، یا آن را در Project Instructions بچسبان.

برای Muse هم نصب لازم نیست: اسکیل از قبل به اسم `cross_agent_handoff` نصب شده است.

### استفاده به فارسی

**وقتی با یک ایجنت جدید شروع می‌کنی، این متن را همراه فایل `HANDOFF.md` بفرست:**

> اول فایل HANDOFF.md را کامل بخوان. بعد در ۳ خط بگو: کجای کاریم، چی انجام شده، قدم بعدی چیست. بعد از قسمت Next steps ادامه بده — کارهای انجام‌شده را تکرار نکن و چیزی را که قبلاً تصمیم گرفته شده حدس نزن. اگر چیزی در فایل نامشخص بود، قبل از شروع بپرس.

**قبل از اینکه ایجنت تمام کند، این متن را بفرست:**

> قبل از تمام کردن، فایل HANDOFF.md را آپدیت کن: کارهای تمام‌شده را از Next steps به Done so far ببر، Next steps را به‌ترتیب آپدیت کن، تصمیم‌های جدید را به Decisions made اضافه کن، و یک ورودی جدید بالای Session log با تاریخ امروز، کاری که کردی و کاری که ایجنت بعدی باید بکند اضافه کن. فایل کامل آپدیت‌شده را بهم بده.

### سه قانون طلایی

1. هیچ ایجنتی بدون خواندن `HANDOFF.md` شروع نمی‌کند.
2. هیچ ایجنتی بدون آپدیت کردن `HANDOFF.md` تمام نمی‌کند.
3. اگر دو ایجنت حرف متفاوت زدند، حرف `HANDOFF.md` درست است، نه حافظه چت.

## Files

```
skills/cross-agent-handoff/
  SKILL.md                  # the skill
  skill.yaml                # name, title, description
  references/
    handoff-template.md     # HANDOFF.md template + start/end prompts
```

## License

MIT — see [LICENSE](LICENSE).
