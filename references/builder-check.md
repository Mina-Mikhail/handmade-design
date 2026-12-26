# Fresh reader check for a brief

Use this once, after you write a full brief for an app or a landing page and before the person approves it. Skip it for small jobs.

The goal is to find the places where a designer would have to guess, while the person is still here to answer.

## 1. Get a fresh reader

Start a general subagent with this prompt. In Codex, delegate a subagent using this prompt; in Claude Code, start a general subagent. In Codex, delegate a subagent using this prompt; in Claude Code, start a general subagent. Fill in the job and the path, and add nothing from the conversation. If subagents are not available, read the brief yourself as that person and ignore what you know from the chat.

```
You are a talented [JOB, for example "mobile app designer" or "landing page designer"].
You received a design brief and must plan the design from it.
You cannot talk to the person who wrote it.

Read [PATH]. Do not edit any file.

List only the questions you would still need answered to plan this well:
places where you would have to guess, and where a wrong guess would matter.
For each one, give the question and what the answer changes. Most important first.

Skip anything the brief leaves to the designer on purpose, anything you could
reasonably decide yourself, and comments about wording.

If nothing important is missing, say "nothing important missing".
```

## 2. Sort the questions

- **Already answered** in the chat or the project: write the answer in the brief.
- **Small:** a sensible designer could decide it without changing the result. Decide it, and mark it **my proposal** in the brief.
- **Only the person can answer:** and the answer changes the design. Keep it for the next point.

## 3. Ask once

This is the one time several questions may go in a single message, most important first, because the brief is nearly done. Update the brief with the answers. Then give it to the person with a short list of your own proposals, and wait for a clear yes.

---

Adapted from the builder check in `brainstorming` by Jesse Vincent (obra/superpowers), MIT. See `THIRD-PARTY.md`.
