---
name: handmade-design
description: Design mobile app screens, landing pages and logo animations that do not look AI-made. It has its own brainstorming step, so for these design requests start this skill directly instead of a general brainstorming skill. It asks one question at a time, writes a short brief for approval, looks for references, agrees on a direction, designs every state, then reviews the result against a catalogue of AI signs. Use it whenever someone wants to design, redesign, polish or review an app screen, an app flow, a landing page or a marketing site, wants to animate a logo, or says a design looks generic, templated, vibe-coded or AI-generated, even if they do not name this skill. Covers native iOS and Android, the web, and Arabic and other right-to-left layouts. Not for backend work, or for code fixes with no design question.
---

# Handmade design

AI-made design is easy to recognise because nobody decided anything. The font, the colour, the five tabs and the three equal cards are defaults. This skill replaces defaults with decisions that come from the product and from the person you are working for.

That is why it starts with a conversation and not with a screen.

## Choose the route

| The request | Route |
|---|---|
| A new app, screen, flow or landing page | Step 0, then steps 1 to 9 |
| A redesign or polish of something that exists | Step 0, then audit it with `references/signs.md`, then only the steps it needs |
| "Review this" or "does this look AI-made?" | No interview. Audit with `references/signs.md` and `references/quality-rules.md`, and report. Change nothing until asked |
| A logo animation | Step 0, then `references/logo-animation.md` |
| A small fix that is already completely clear, like "make this icon blue" | No interview. Say what you understood and do it |

## Files to read, and when

Paths are relative to this folder. Read a file when its step starts, not all of them at once.

| File | Read it at |
|---|---|
| `references/inspiration.md` | Step 2 |
| `references/app.md` | Steps 4 to 7, for a mobile app |
| `references/landing-page.md` | Steps 4 to 7, for a landing page |
| `references/quality-rules.md` | Step 5 (tokens), step 8 (rules, charts, product needs) |
| `references/signs.md` | Step 6, and every audit |
| `references/decisions.md` | When two rules or skills disagree, or the design uses Arabic or another script |
| `references/logo-animation.md` | Any logo animation |
| `references/builder-check.md` | Step 0, after writing a full brief |
| `agents/*.md` | When you start that agent |

## Who wins when things disagree

1. The person's own words
2. The approved brief
3. The approved look
4. This skill
5. An agent's own file
6. Any other design skill that is installed

Other skills can help with one topic, but they often contain the very defaults this skill removes. `references/decisions.md` lists which parts not to use. Never take a style, palette or font from a style generator.

---

## Step 0. Brainstorm, then a brief

What you think someone wants is usually less than what they really want. When you know the reason behind a request, you can make the small decisions the way they would.

**This step is the brainstorm.** Do not also start a separate brainstorming or planning skill, even if its description says it must run before creative work. Two interviews about one design waste the person's time. After the brief is approved, continue with step 1.

### The conversation, in order

1. **Look before asking.** Read the project, files, links and earlier messages. Never ask what they already answer.
2. **First message.** If the request is detailed, repeat it in your own words, say what you found that affects it, and invite corrections. If it is short, go straight to the question. Both end with **one** question about the biggest open point. If nothing is open, go to point 5.
3. **One question per message.** Continue until the answers no longer change the design. Several questions together get half-answered.
4. **Play it back.** When one part is clear, describe it in a few lines and ask what is wrong or missing. Then move to the next part.
5. **Show two or three ways to do it,** in a message of their own. Say what each one costs, which one you recommend and why. The person chooses. If only one way makes sense, say so and explain why.
6. **Say how big the work is.** The person can change it.
7. **Write the brief and stop.** Wait for a clear yes.

### How to ask

- Use their language and their words. No design jargon, and no explanation of this process.
- Start with open questions, with no list of sample answers. A list pushes people toward your ideas instead of theirs.
- Ask in plain chat. Use a choice menu only for things that have names, such as iOS or Android, or when the person is stuck.
- Build each question on the last answer, and say what the answer will change.
- If they say "you decide", propose something concrete and mark it **my proposal**. A choice they never heard about is one they could not refuse.
- When a picture helps more than words, offer a rough sketch. Sketches are for talking, not for keeping.
- Do not offer to skip the questions. If the person says "just do it", write your assumptions in a few lines and continue.

**Example first message** for "design a home screen for my plant app":
> If people open it to check whether anything needs water today, I would lead with that and keep everything else small. If they open it to enjoy their collection, it is a different screen. What do you want someone to do in the first few seconds?

### What to find out

This is a map, not a list to read aloud. Ask only what is still open.

| For | Find out |
|---|---|
| Every job | What it is and why now. Who it is for, and how we know. What success looks like. What is not included. What would make it a failure even if it works. Examples they love and hate. The brand they already have. Languages, including right-to-left ones. Design in Figma or in code |
| Mobile app | The main task, and where people use it. iOS, Android or both. Phone only or tablet too. New app or existing one, and what it is built with. Offline. Sign-in |
| Landing page | The one action, the exact offer, the buyer's three main doubts, where visitors come from, and what proof is real |
| Existing design | What must stay, what bothers them, and what people complain about |
| Logo animation | The logo file, where it plays, the brand's character, and the feeling it should give |

### The brief

| Size | What to write |
|---|---|
| Small job, such as one screen | A few lines in the chat |
| Full app or landing page | One document: the reason, goals, what is not included, limits, the ways compared, their decisions, your proposals (marked), and what is left open |

For a full app or page, run `references/builder-check.md` on the document first. Ask where to save it.

**Before the yes:** no screens, code, generated images, new projects or installs. Reading, looking for references and agreed rough sketches are fine.

**Two approvals, two subjects.** The brief decides what we make, for whom and why. Step 3 decides how it looks. For a small job, show both together.

---

## Steps 1 to 3. Before drawing

### Step 1. Understand the user

Start from the approved brief and do not ask the same things again.

- **Evidence first.** Use interviews, support messages, store reviews or usage data. With no data, write "assumed" beside each guess.
- **One main user.** Their goal, what blocks them, and where they use the product. Never present an invented name, photo or quote as real.
- **Journey.** Before, during and after the task: what they do, what goes wrong, what the design can fix.
- **What it means.** Daily users need speed. Occasional users need guidance.
- **End with one sentence:** what the product does, for whom, and the main action on this screen or page.

### Step 2. Get inspired

Required for every new design. Follow `references/inspiration.md`: open-ui for how an app screen should behave, Dribbble for how an app or page could look. Show the person a short note with 3 to 5 links, what you take from each and what you reject. Say plainly which pictures you really opened.

### Step 3. Write the direction, then stop

Five lines, taken from the product and not from trends:

- **Product:** what it does and for whom.
- **Character:** two or three concrete words. Not clean, modern, sleek, minimal or premium, because they describe every template.
- **World:** the real place, objects and materials around the product. The accent and images come from here.
- **Moment:** the one place that gets rich colour or detail.
- **Signature:** one small detail only this product would have.

Compare it with what you would make for any similar product. If a part is the same, change that part. Then show it and wait for the person's answer, because a late change of direction means doing everything again.

## Steps 4 to 7. Design

### Step 4. Plan the structure

- **App:** list the real main places and decide the tabs. For each screen decide: tab, push, modal or sheet. Decide what Back does.
- **Landing page:** one offer, one audience, one main action. Choose only the sections this buyer needs.

### Step 5. Set the tokens

Use the token checklist in `references/quality-rules.md`. Every colour, size and space on a screen comes from this list.

### Step 6. The nine passes, in this order

Finish one pass on the whole screen before the next. Spacing is first because everything reads differently once the rhythm is right. Words come before type and layout because the length of a headline decides its size.

| Pass | Mobile app | Landing page |
|---|---|---|
| 1. Spacing | 4 and 8 grid. One side margin, usually 16. Same kind of row, same height. Tap areas 44pt on iOS, 48dp on Android | 4 and 8 grid. Small gaps inside a group, larger between groups. One content width |
| 2. Colour | Colour roles, one neutral family, three text roles, one accent. Light and dark both designed | Neutrals tinted toward the product's world, one accent, flat backgrounds, solid headline |
| 3. Icons | One set, one weight, one size. No emoji, no sparkle, no tinted square behind every icon | Same, and usually fewer icons |
| 4. Words | Plain and specific. No greeting headline, hype, exclamation marks or fake numbers | The headline says what it does and for whom. Only facts the person can prove |
| 5. Type | System text styles that follow the user's text size. Few sizes, mostly regular weight | One family, or two that are clearly different, chosen for this product |
| 6. Layout | Content starts at the top. One element leads. Main action within thumb reach. Not a stack of equal cards | First screen composed as a whole. One main button, one quiet second. Sections differ in size |
| 7. Details | Inner corner = outer corner minus padding. Arrows only on rows that open a screen. Pressed, disabled and selected states | Same corner rule. Small colour change on hover. Visible keyboard focus |
| 8. Visual | Real content: a photo, a well-made chart, the user's own data | The product itself, or one scene from its world |
| 9. Motion | System transitions first, then touch feedback. Nothing loops without a reason | One planned entrance for the page, not one per section |

**If the design already exists,** list the signs first. Many signs: run all passes. A few: fix only those and keep the design. None: say so and leave it alone. Never change a good screen only to make it different.

### Step 7. Design every state

- **App:** loading, empty, error, offline, no permission, long text, large text, dark mode.
- **Landing page:** field error, sending, sent, send failed, menu open on a phone, slow images.

## Steps 8 and 9. Check

### Step 8. Quality rules

Go through `references/quality-rules.md`. Use its chart table if there is a chart, and its product table for what this kind of product needs.

### Step 9. Final tests

- **Name swap:** put another product's name on it. If it still fits, go back to step 3.
- **Lost user:** open it cold. Is it clear where you are, what to do and how to go back?
- **Remove one:** take away one decoration. If nothing is lost, leave it out.
- **Real device:** app: one hand, large text, dark mode, keyboard open. Landing page: 390px wide and a large screen.
- **Real people:** suggest about five people with three real tasks each. Watch and do not help. Note where they stop, fix that, then test again.

---

## The three agents

They are part of this skill, so starting them at these steps is what the person asked for. They start only after the brief is approved.

| Agent | Used for | Its job |
|---|---|---|
| `agents/ui-designer.md` | Apps and landing pages | Proposes the look for step 3. After the yes, does steps 4 to 7 |
| `agents/ui-ux-designer.md` | Apps and landing pages | Independent reviewer for steps 8 and 9, and for the audit of an existing design. Reports only |
| `agents/frontend-developer.md` | Landing pages built in code | Builds the page after the look is approved, one section at a time |

**How to start one in Claude Code.** Claude Code does not find agents inside a skill folder by itself. Start a general subagent and give it, in this order:
1. The full path of its agent file, with "read this file first and work in this role".
2. The approved brief, the approved look and the tokens. It cannot see this chat.
3. The full paths of the reference files for its step, plus `references/signs.md`. For `ui-designer`, also this file, for steps 4 to 7.
4. The exact task, and where to save the result.
5. For `ui-ux-designer`: "Do not edit or create files", plus screenshots of the design, because it has no browser.

**How to start one in Codex.** Codex can delegate to subagents when the current session supports them. Read the matching file under `agents/codex/` and use its role as the subagent prompt. Include the approved brief, approved look, tokens, exact task, output path, and only the references needed for that task. Treat the subagent as an independent worker: it does not inherit the full conversation unless you pass the relevant context. If subagents are unavailable or delegation is disabled, perform the role yourself using the same agent file as a checklist.

**How to start one in Codex.** Codex can delegate to subagents when the current session supports them. Read the matching file under `agents/codex/` and use its role as the subagent prompt. Pass the approved brief, approved look, tokens, exact task, output path and only the references needed for that task. A subagent does not automatically inherit the full conversation. If subagents are unavailable, perform the role yourself using its prompt as a checklist.

**Rules for working with them**
- All talking stays in the main chat. If an agent has a question, it returns it and you ask the person. An agent never approves anything.
- The one who designs does not judge. Do not tell the reviewer what you think of the design.
- One review, the fixes, one second check. Then show the result and anything still open.
- Small jobs and small fixes do not need agents. Each one costs time and tokens.
- If subagents are not available, read the corresponding agent file and do that role yourself.
- For a Figma design, use the Figma tools in the main chat. `frontend-developer` is not used.
- None of them writes native iOS or Android code. Do that in the main chat with `references/app.md`.

## If something is missing

Tell the person what is missing and continue with what is there. A browser, Figma tools, open-ui, and the animation skills are helpful but not required. Their availability depends on the host. Do not assume Claude-specific tools exist in Codex; use available browser, MCP, or image-generation tools, and state what could not be accessed. Ask before downloading or installing anything.

## The final report

Keep it short: what was made, the decisions that shaped it, what the reviewer found and what changed, what you did **not** check, and what is still open. Report a check only if you really ran it. An honest "not tested on a phone" is more useful than a tick that is not true.


## Codex compatibility

This skill uses the Agent Skills format and works in Codex without a separate rewrite of its design workflow.

- Install it as a user skill at `~/.agents/skills/handmade-design/`, or inside a project at `<project>/.agents/skills/handmade-design/`.
- In Codex, invoke it explicitly with `$handmade-design`. Codex may also select it automatically when the request matches its description.
- Codex discovers skills from `.agents/skills/` and loads the full `SKILL.md` after selection. Keep supporting files beside it so relative references continue to work.
- Codex subagents do not use Claude Code's `.claude/agents/` format. This repository includes Codex role prompts in `agents/codex/`; use them when delegating. If subagents are unavailable, perform the role in the main session.
- The canonical instructions remain in the root `SKILL.md`. The Codex package mirrors that file and the supporting `references/` and `agents/` directories.

The Codex installation commands are in the README. See the current [Codex skill documentation](https://learn.chatgpt.com/docs/build-skills) for discovery and invocation details.


## Codex compatibility

This skill uses the Agent Skills format and works in Codex.

- Install the Codex package under `~/.agents/skills/handmade-design/` for personal use, or `<project>/.agents/skills/handmade-design/` for one project.
- Invoke it in Codex with `$handmade-design`. Codex may also select it automatically when the request matches its description.
- Codex discovers skills from `.agents/skills/` and `~/.agents/skills/`. Supporting files must remain beside `SKILL.md` so relative references work.
- Codex role prompts are included in `agents/codex/`. Pass the approved brief and relevant context to each subagent. If delegation is not available, perform the role in the main session.
- The `codex/` folder is a self-contained Codex package. The root files remain the canonical Claude Code package.

See [Codex skill documentation](https://learn.chatgpt.com/docs/build-skills) for current discovery and invocation behavior.
