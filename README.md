# Handmade design

A design skill for Claude Code, OpenAI Codex and Google Antigravity. It creates mobile app screens, landing pages and logo animations that do not look AI-made.

You can usually tell when AI made a design. The purple gradient, the three equal cards, "Welcome back, John!", five tabs that would fit any app. Each one is a default that nobody chose. This skill helps the agent make deliberate choices, and it starts by asking what you are really making.

## What a session looks like

You type:

```
/handmade-design a home screen for my plant app
```

The agent does not draw anything yet. It asks one question, something like this:

> If people open it to check whether anything needs water today, I would lead with that and keep everything else small. If they open it to enjoy their collection, it is a different screen. What do you want someone to do in the first few seconds?

Then the work goes in this order:

1. **Brainstorm.** One question at a time, until the answers stop changing the design. You get two or three ways to do it, with what each one costs.
2. **Brief.** A short text you approve. No screens or code before your yes.
3. **References.** Real app behaviour from [open-ui](https://github.com/21ar/open-ui) and visual ideas from Dribbble, with links and what was taken from each.
4. **Direction.** Five lines about how it should look and why. You approve this too.
5. **Design.** Structure, tokens, then nine passes in a fixed order: spacing, colour, icons, words, type, layout, details, visual, motion.
6. **Every state.** Empty, loading, error, offline, large text, dark mode.
7. **Review.** A second agent that did not make the design checks it and reports the problems.

A small, clear request like "make this icon blue" skips all of that and is simply done.

## What it looks for

The skill carries a catalogue of 109 signs that a design was made by AI. For 102 of them it gives a fix and says how strong the sign is. The other 7 are the "second choice" looks that people land on after they remove the first ones. A few examples:

| Sign | Do this instead |
|---|---|
| Every row starts with a coloured icon inside a tinted rounded square | A plain icon at a fixed width, or no icon |
| Three or four equal stat cards at the top, whether or not the numbers matter | One main number, or none |
| Home, Search, +, Alerts, Profile, whatever the app is | List the real main places first, then use 3 to 5 tabs or none |
| A headline that fits any product | Use nouns only this product has |
| Cream background, elegant serif headline, terracotta accent | Fine if the product asks for it. A sign if nobody chose it |

The last row is one of those 7. Removing the purple is not enough if the next look was not chosen either.

One sign alone proves nothing. Three or four together on one screen is what people notice. And if you ask for something on the list, you get it: your words win over every rule here.

## Test results

Tested on 26 and 27 December 2026 in Claude Code, with Claude Sonnet 5.6. Each test ran in its own session, and Claude also played the customer. The businesses are invented. Most tests ran once and no outside person judged the designs, so this shows how the skill behaves. It does not prove that people prefer the result.

### An app screen

The first screen was made to look AI-made on purpose. The customer said that students open the app to see how much they can still spend this week.

![A budgeting app before and after. Before: purple gradient, "Welcome back, John!", four equal cards and emoji icons. After: the amount left this week, a bar with the seven days, four categories and one button, also shown over budget and in dark mode.](docs/test-results/app-redesign.png)

### A landing page, made twice

Two separate sessions worked from the same approved brief and arrived at different looks. A third session, which stopped after its proposal, suggested deep blue again, so a new session does not guarantee a new look. Neither page invents a review, a photo or a number of customers.

![Two landing pages for the same pottery class, each on a wide screen and on a phone. The first is pale grey with drawn pots and a blue-green button. The second is deep blue with six pottery wheels seen from above.](docs/test-results/landing-pages.png)

The second page has a weak point: on a wide screen it leaves a lot of empty space beside the questions.

### A logo animation

![The Crumb logo animation. A flat mound of dough rises into a loaf, three cuts open, and the name Crumb fades in.](docs/test-results/logo-animation.gif)

The skill made this for the web, as one SVG file. The GIF is a recording of it, and it repeats only so that you can see it here. These are six moments of the same two seconds:

![Six moments of a two-second logo animation. A flat mound of dough rises into a loaf, three cuts open, and the name Crumb fades in.](docs/test-results/logo-animation.png)

In Chrome, the last frame matches the original logo pixel for pixel. The name is still text and not shapes, because the test session was not allowed to run the script that converts it.

### What was checked

| What should happen | Result |
|---|---|
| It starts for a design request that does not name it | Failed at first, because a general brainstorming skill started instead. Fixed, then passed |
| It asks one question before it draws anything | Passed |
| It answers in the language of the request | Passed with Arabic |
| It waits for a yes before it builds | The landing page passed. The app screen and the logo failed when the customer said "you decide the rest". Fixed, then both passed with the same words |
| It starts the three agents for a landing page | At first only the reviewer started. Fixed, then all three started in the right order |
| The reviewer reports and changes nothing | Passed |
| The problems it finds are fixed and checked a second time | Passed |
| It finds app examples in open-ui | A search by subject found nothing. The instructions were corrected, and the next test found and read two guides |
| "Make this icon blue" is simply done | Passed |
| A review request changes nothing | Passed |
| It says what it could not check | Passed. The test sessions could not open Dribbble pictures, and every report said so |

The pictures come from tests made before the workflow was split into `SKILL.md` and `HOST.md`. Three checks were repeated after the split, and all three passed: starting without the skill's name, waiting for a yes after "you decide the rest", and starting the designer as a real agent.

### Not tested

- A complete landing page after the split. Only the designer step was repeated
- Real phones, Safari, Firefox, screen readers, and real users
- Native Swift or Kotlin code, and designs in Figma
- Lottie, GIF and video files made by the skill itself
- A complete design in Arabic, from the first question to the last check
- The Codex and Antigravity packages, and other Claude models

## New architecture

The project uses one canonical design workflow and separate execution adapters for Claude Code, OpenAI Codex and Google Antigravity.

```text
handmade-design/
├── SKILL.md                     # Canonical design workflow
├── HOST.md                      # Claude Code execution adapter
├── references/                  # Shared design knowledge
├── agents/                      # Shared specialist role definitions
├── codex/
│   ├── SKILL.md                 # Synced copy of the canonical workflow
│   ├── HOST.md                  # Codex execution adapter
│   ├── references/              # Shared references, packaged for Codex
│   └── agents/
│       └── codex/               # Codex-specific specialist prompts
└── antigravity/
    ├── SKILL.md                 # Synced copy of the canonical workflow
    ├── HOST.md                  # Antigravity execution adapter
    ├── references/              # Shared references, packaged for Antigravity
    └── agents/
        └── antigravity/         # Antigravity-specific specialist prompts
```

### How it works

1. **One workflow.** The root `SKILL.md` is the source of truth for the design process. It defines the questions, brief, references, visual direction, design passes, states, review and final checks.
2. **Separate adapters.** `HOST.md` explains how Claude Code runs that workflow. `codex/HOST.md` explains how Codex runs it, and `antigravity/HOST.md` explains how Google Antigravity runs it, including skill discovery, tools and specialist delegation.
3. **Shared design knowledge.** All three environments use the same design references and core specialist responsibilities. Host-specific prompts stay in their own adapter package.
4. **No workflow forks.** Changes to the design process belong in the canonical `SKILL.md`. Keep `codex/SKILL.md` and `antigravity/SKILL.md` (along with their packaged `references/` and shared `agents/*.md`) synchronized with root. Only change an adapter when an environment's execution requirements change.

This keeps design decisions consistent across environments while allowing each agent to use its own tools and delegation model.

## Install

### Claude Code

```bash
git clone https://github.com/Mina-Mikhail/handmade-design.git ~/.claude/skills/handmade-design
```

Start a new Claude Code session and type `/handmade-design`.

To use it in one project only, clone it into that project's `.claude/skills/` folder instead.

**Update:** `git -C ~/.claude/skills/handmade-design pull`

**Remove:** delete the `handmade-design` folder from `~/.claude/skills/`.

### OpenAI Codex

Codex uses the Agent Skills format. The `codex/` folder packages the same canonical `SKILL.md` and references with a Codex-specific execution adapter. Install it into your personal skills directory:

```bash
mkdir -p ~/.agents/skills
git clone https://github.com/Mina-Mikhail/handmade-design.git /tmp/handmade-design
mkdir -p ~/.agents/skills/handmade-design
cp -R /tmp/handmade-design/codex/. ~/.agents/skills/handmade-design/
```

For one project only, copy the contents of the repository's `codex/` folder into `<project>/.agents/skills/handmade-design/`.

Then start or refresh Codex and invoke the skill:

```text
$handmade-design
```

You can also ask Codex to use `handmade-design` for a design task. Codex can select it automatically when relevant.

**Update:** pull the repository, then copy the updated `codex/` folder over `~/.agents/skills/handmade-design/`.

**Remove:** delete `~/.agents/skills/handmade-design/`.

Codex scans `.agents/skills/` for project skills and `~/.agents/skills/` for personal skills. See the [Codex skills documentation](https://learn.chatgpt.com/docs/build-skills).

### Google Antigravity

Antigravity also uses the Agent Skills format. The `antigravity/` folder packages the same canonical `SKILL.md`, shared references and canonical agents with an Antigravity-specific execution adapter. Install it into your personal Antigravity skills directory (works across Antigravity App, CLI and IDE, and takes precedence over `~/.agents/skills/` if you also have Codex installed):

```bash
mkdir -p ~/.gemini/config/skills/handmade-design
git clone https://github.com/Mina-Mikhail/handmade-design.git /tmp/handmade-design
cp -R /tmp/handmade-design/antigravity/. ~/.gemini/config/skills/handmade-design/
```

For one project only (and for automatic loading in Antigravity Remote Agents when committed to an attached GitHub repository), copy the contents of `antigravity/` into `<project>/.agents/skills/handmade-design/`. If the same repository already keeps the Codex package in `.agents/skills/handmade-design/`, keep `antigravity/` elsewhere in the repository and register it in `.agents/skills.json`, or use the personal `~/.gemini/config/skills/handmade-design/` install.

For personal use in Antigravity Web, Mobile or Remote Agents without a repository install, upload the `antigravity/` folder under **Plugins > Skills**.

Then invoke the skill in Antigravity:

```text
/handmade-design
```

You can also describe a design task without naming the skill; Antigravity activates it automatically when relevant.

**Update:** pull the repository, copy the updated `antigravity/` folder over `~/.gemini/config/skills/handmade-design/`, and in Antigravity CLI run `/skills reload` (or start a new conversation).

**Remove:** delete `~/.gemini/config/skills/handmade-design/`.

See the [Antigravity Agent Skills documentation](https://antigravity.google/docs/skills/).

## Use

Call it by name, or describe what you need. Claude Code, Codex and Antigravity can also select it automatically when a request is about design.

```
/handmade-design a landing page for my pottery classes
/handmade-design review this screen, does it look AI-made?
/handmade-design redesign our settings screen, people cannot find anything
/handmade-design animate our logo for the app launch
```

It works in the language you write in. It has rules for Arabic, Hebrew and other scripts, including mirrored layouts.

## What is inside

| File | What it holds |
|---|---|
| `SKILL.md` | The single canonical design workflow, from the first question to the final report |
| `HOST.md` | Claude Code installation, tools and specialist delegation |
| `codex/HOST.md` | Codex installation, tools and specialist delegation |
| `antigravity/HOST.md` | Google Antigravity installation, tools and specialist delegation |
| `references/signs.md` | The 109 signs: mobile apps, landing pages, and both |
| `references/quality-rules.md` | 38 quality rules, a token checklist, chart choices, and what 15 product types need |
| `references/app.md` | What feels native on iOS and on Android, and searches to find problems in Swift and Kotlin code |
| `references/landing-page.md` | Page structure, copy, launch checks and speed |
| `references/inspiration.md` | How to use open-ui and Dribbble without copying |
| `references/logo-animation.md` | Logo motion, and which file each platform needs |
| `references/decisions.md` | What to do when design rules disagree, and other scripts |
| `references/builder-check.md` | A fresh reader checks the brief before you approve it |
| `agents/ui-designer.md` | Proposes the look and designs the screens |
| `agents/ui-ux-designer.md` | Reviews the result and changes nothing |
| `agents/frontend-developer.md` | Builds landing pages in code |

The canonical `SKILL.md` defines the workflow for every supported environment. `HOST.md` contains Claude Code execution instructions, `codex/HOST.md` contains Codex execution instructions, and `antigravity/HOST.md` contains Google Antigravity execution instructions. These adapters explain tool usage and delegation only; they do not define a second workflow.

## Optional helpers

None of these are required. If one is missing, the agent tells you and continues without it.

| Helper | What it adds |
|---|---|
| Browser access (Claude in Chrome, Antigravity `browser` / `/browser`, or a connected browser tool in Codex) | Opens Dribbble shots and checks rendered pages, so the agent sees the real picture and not only titles |
| Figma tools | Design in Figma instead of code |
| `logo-animation`, `wiggle`, `text-to-lottie`, `claude-motion-studio` | Lottie, GIF and video versions of a logo animation. The web version needs none of them |

## Limits

- It asks questions first, every time. If you want a screen in one message with no conversation, this is the wrong skill.
- The full process with three agents uses more time and tokens than a single prompt. Small jobs do not use the agents.
- The signs come from reading other design skills and comparing them. They are design judgement, not a scientific study.
- Apple, Google and Material guidance changes. The skill requires the agent to check current official platform guidance before relying on exact sizes.
- It does not replace testing with real people. It tells you which checks it did not do.

## Credits

This skill was made by studying the work of other people and deciding what to keep where they disagree. The main ones are `unslop` by Damir Sokolovsky, `mobile-taste` by Draftbit, `frontend-design` by Anthropic, `landing-page-design` by Elaya, `mobile-design` by VUDOVN, `ui-ux-pro-max` by Next Level Builder, `brainstorming` by Jesse Vincent, and the agents from `claude-code-templates` by Daniel Ávila, one of them written by Madina Gbotoe.

The full list, with links, licences and what changed, is in [THIRD-PARTY.md](THIRD-PARTY.md).

## Licence

[MIT](LICENSE), by [Mina Mikhail](https://github.com/Mina-Mikhail).

Two parts have their own licence, CC BY 4.0: `agents/ui-ux-designer.md`, and the material adapted from `unslop`. You can use, change and share them, also in paid work, if you keep the credit. Details are in [THIRD-PARTY.md](THIRD-PARTY.md).
