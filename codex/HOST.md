# OpenAI Codex execution adapter

This file contains Codex-specific execution instructions only. The canonical design workflow, approval gates, quality rules and role responsibilities live in `SKILL.md`. Do not fork or rewrite that workflow here.

## Installation

Install this directory as a Codex skill:

```bash
mkdir -p ~/.agents/skills/handmade-design
git clone https://github.com/Mina-Mikhail/handmade-design.git /tmp/handmade-design
cp -R /tmp/handmade-design/codex/. ~/.agents/skills/handmade-design/
```

For project-level installation, copy the contents of this directory into `<project>/.agents/skills/handmade-design/`.

Invoke it with `$handmade-design`.

## Specialist roles

Codex-specific role prompts live in `agents/codex/`. When subagents are available:

1. Start the matching Codex subagent role.
2. Pass the approved brief, approved visual direction, tokens and relevant references explicitly.
3. Include the exact task, expected deliverable and output path.
4. Keep the reviewer independent and prohibit it from editing files.

A subagent does not automatically inherit the parent conversation. The parent session owns user communication and approvals.

If subagents are unavailable or disabled, perform the role in the main session using the same role prompt as a checklist.

## Tools

Use only browser, MCP, Figma, image-generation and other tools actually available in the current Codex session. Do not assume Claude Code integrations or skills exist. Ask before installing dependencies or downloading helper tools. Report inaccessible resources and unperformed checks honestly.
