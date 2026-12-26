# Claude Code execution adapter

This file contains Claude Code-specific execution instructions only. The design workflow, approval gates, quality rules and role responsibilities live in `SKILL.md` and must not be duplicated here.

## Installation

Install this repository as a Claude Code skill:

```bash
git clone https://github.com/Mina-Mikhail/handmade-design.git ~/.claude/skills/handmade-design
```

Invoke it with `/handmade-design`.

## Specialist roles

Claude Code does not automatically discover agent files stored inside a skill folder. When a specialist is needed, start a general subagent and provide:

1. The full path of the relevant file under `agents/`. Ask it to read that file first and work in that role.
2. The approved brief, approved visual direction and tokens.
3. The relevant reference files for the assigned step, including `references/signs.md` when reviewing design.
4. The exact task, expected deliverable and output path.
5. For the reviewer, screenshots or other review evidence and the explicit instruction not to edit files.

Subagents do not inherit the full conversation. Pass all context they need. The main session owns user communication and approvals.

If subagents are unavailable, perform the role in the main session using the role file as the checklist.

## Tools

Use the browser, Figma integrations and other tools actually available in the current Claude Code session. Do not assume optional integrations are installed. Ask before installing dependencies or downloading helper tools. Report inaccessible resources and unperformed checks honestly.
