# livybolt-surveys — Agent Skill

An [Agent Skill](https://agentskills.io) that teaches AI coding agents to run
accountless, end-to-end-encrypted surveys paid over Lightning with the
[`livybolt`](https://www.npmjs.com/package/livybolt) CLI.

Works with any agent that supports the SKILL.md standard (Claude Code, Codex,
Cursor, Gemini CLI, Copilot, …).

## Install

```bash
npx skills add cozzyland/livybolt-skill
```

Or copy `SKILL.md` into your agent's skills directory (e.g.
`.claude/skills/livybolt-surveys/SKILL.md`).

## What it covers

- Minting a self-custody survey identity (`livybolt id new --keychain`)
- The two-phase create → pay invoice → resume flow
- Checking prepaid balances, reading + decrypting responses locally
- Unlocking overage responses
- The `survey.json` format and every question type
- Safety rails: keys never leave the machine, seed words never enter
  transcripts, `seed_backup=pending` is always surfaced to the user

## Links

- Site + docs: https://livybolt.com
- CLI package: https://www.npmjs.com/package/livybolt
