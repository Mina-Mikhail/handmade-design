# Google Antigravity installation package

This directory is a self-contained Agent Skills package for Google Antigravity.

Install the contents of this directory into one of:

- `~/.gemini/config/skills/handmade-design/` for personal use across Antigravity App, CLI and IDE (takes precedence over `~/.agents/skills/` if you also use Codex).
- `<project>/.agents/skills/handmade-design/` for a repository-specific skill (also loaded automatically in Antigravity Remote Agents when committed to an attached GitHub repository).
- **Plugins > Skills** in Antigravity to upload it as a personal skill for Remote Agents, Web and Mobile.

Invoke it in Antigravity with `/handmade-design`, or ask Antigravity to use `handmade-design` for a design task.

The full skill instructions, execution adapter, references and specialist role prompts are in this package's `SKILL.md`, `HOST.md`, `references/` and `agents/`.
