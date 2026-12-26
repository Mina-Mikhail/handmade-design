# Google Antigravity execution adapter

This file contains Antigravity-specific execution instructions only. The canonical design workflow, approval gates, quality rules and role responsibilities live in `SKILL.md`. Do not fork or rewrite that workflow here.

## Installation

Install this directory as a personal Antigravity skill (works across Antigravity App, CLI and IDE, and takes precedence over `~/.agents/skills/` if you also use Codex):

```bash
mkdir -p ~/.gemini/config/skills/handmade-design
git clone https://github.com/Mina-Mikhail/handmade-design.git /tmp/handmade-design
cp -R /tmp/handmade-design/antigravity/. ~/.gemini/config/skills/handmade-design/
```

For project-level installation (also picked up automatically by Antigravity Remote Agents when committed to a connected GitHub repository), copy the contents of this directory into `<project>/.agents/skills/handmade-design/`. If the same repository already keeps the Codex package in `.agents/skills/handmade-design/`, keep this directory elsewhere in the repository and register it in `.agents/skills.json`, or install it globally in `~/.gemini/config/skills/handmade-design/`.

For personal use in Antigravity Web, Mobile or Remote Agents without a repository install, upload or save this directory under **Plugins > Skills**.

Invoke it with `/handmade-design`, or describe a design task and let Antigravity activate it automatically. In Antigravity CLI, run `/skills reload` after updating files on disk.

## Specialist roles

Antigravity does not automatically discover agent files stored inside a skill folder. Antigravity-specific role prompts live in `agents/antigravity/` alongside the canonical role definitions in `agents/`.

When a specialist is needed and subagent tools (`define_subagent` and `invoke_subagent`) are available:

1. Define a transient subagent with `define_subagent` (or reuse an idle one from this session via `send_message`), or invoke a built-in subagent (`research` for read-only checks, `self` when matching tools are needed) via `invoke_subagent`:
   - `ui-designer`: `enable_write_tools: true` (in step 3, stop after returning the five-line visual direction without editing files).
   - `ui-ux-designer`: `enable_write_tools: false` (read-only independent reviewer; never edits files).
   - `frontend-developer`: `enable_write_tools: true` (builds landing pages in code, one section at a time).
   - Fresh-reader brief check (`references/builder-check.md`): read-only subagent (`research`, or `define_subagent` with `enable_write_tools: false`) given only the brief path and job role, with nothing from the chat.
2. Tell the subagent to read both `agents/antigravity/<role>.md` and the canonical `agents/<role>.md` first using their absolute paths.
3. Pass the approved brief, approved visual direction, tokens, relevant `references/` files, and the exact deliverable and output path explicitly. Keep `Model: "inherit"` unless the user asks for another model.
4. For `ui-ux-designer`, pass real screenshots or visual review evidence when available and prohibit file edits.

Subagents do not inherit the parent conversation. The main session owns all user communication and approvals.

If subagents are unavailable, perform the role in the main session using `agents/antigravity/<role>.md` and `agents/<role>.md` as the checklist.

Do not copy `agents/*.md` straight into `.agents/agents/` without updating their frontmatter `tools:` list, because those canonical files list Claude Code tool names rather than Antigravity tool names.

## Tools

- **Questions:** Follow `SKILL.md` step 0 and ask open questions in plain chat, one per message. Only use `ask_question` for named choices (such as iOS or Android) or when the user is stuck.
- **Browser and visual checks:** When the built-in `browser` subagent (or `/browser`) is available, delegate opening Dribbble shots in step 2 and visually inspecting rendered web pages and states (at 390px and desktop widths) to it. Do not sign in, bypass bot checks or claim to have seen a page that was blocked or never opened.
- **Artifacts and previews:** For standalone briefs or self-contained HTML previews where the user does not need a live local server, save them in the conversation's artifact directory. When testing a dev server inside a remote sandbox, keep it running as a background daemon for the `browser` subagent and never tell the user to open a remote `localhost` URL on their own machine.
- **Optional integrations:** Use Figma MCP tools, `generate_image`, or other MCP servers and skills only when actually connected in the current Antigravity session. Do not assume Claude Code or Codex integrations exist. Ask before installing dependencies or downloading helper tools. Report inaccessible resources and unperformed checks honestly.
