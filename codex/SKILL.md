---
name: handmade-design
description: Design mobile app screens, landing pages and logo animations that do not look AI-made. Start with a focused brainstorm, approve a brief and visual direction, then design every state and review against an AI-sign catalogue. Covers iOS, Android, web, Arabic and other RTL layouts. Use for design, redesign, polish, audits and logo animation, not backend-only work.
---

# Handmade design

Follow the full canonical workflow in the repository's root `SKILL.md`. This Codex package preserves that workflow and includes its complete references under `references/`.

## Codex-specific execution

- Follow the route table and all numbered steps in this file. Do not skip the brief or visual-direction approval gates unless the canonical skill explicitly says the request is a small, already-clear fix or an audit.
- Load reference files progressively, at the step specified in the canonical skill's "Files to read, and when" table. All paths are relative to this skill directory.
- For a full brief, use `references/builder-check.md`. Delegate a fresh-reader check to a subagent when available; otherwise perform it yourself without using unshared conversation assumptions.
- Specialist subagent prompts are in `agents/codex/`. Use them for UI design, independent UI/UX review, and frontend implementation when subagents are available. Pass the approved brief, direction, tokens, task, output path and needed references explicitly. A subagent does not automatically inherit the parent conversation.
- If subagents are unavailable, perform each role in the main session. Keep designer and reviewer roles separate. The reviewer must not edit files.
- Never assume Claude Code tools, skills, browser integrations, or animation helpers are available. Use the tools available in the current Codex session. State which references or checks you could not access.
- Inspect the current project and its existing design system before modifying code. Use its framework, versions, components and conventions.
- Check official Apple, Android, Material and WCAG sources when current platform requirements or exact dimensions matter.
- Do not say a task was tested on a device, browser, or with users unless that test actually happened.

## Route selection

| Request | Route |
|---|---|
| New app, screen, flow or landing page | Step 0, then steps 1 to 9 |
| Redesign or polish | Step 0, audit with `references/signs.md`, then only the steps needed |
| Review / AI-design audit | No interview. Use `references/signs.md` and `references/quality-rules.md`. Report only; change nothing until asked |
| Logo animation | Step 0, then `references/logo-animation.md` |
| Small clear fix | Do it directly |

## Files to read, and when

| File | Read it at |
|---|---|
| `references/inspiration.md` | Step 2 |
| `references/app.md` | Steps 4 to 7 for mobile |
| `references/landing-page.md` | Steps 4 to 7 for web |
| `references/quality-rules.md` | Step 5 and step 8 |
| `references/signs.md` | Step 6 and every audit |
| `references/decisions.md` | Conflicting rules or non-Latin scripts |
| `references/logo-animation.md` | Logo animation |
| `references/builder-check.md` | Step 0 after a full brief |
| `agents/codex/*.md` | When delegating to a specialist |

## Precedence

1. User's words
2. Approved brief
3. Approved visual direction
4. This skill
5. Specialist role prompts
6. Other installed design skills

Never take a style, palette or font from a style generator. Keep the user's explicit requests above the catalogue's anti-patterns.

## Step 0. Brainstorm, then brief

The brainstorm is part of this skill. Do not start a separate brainstorming skill.

1. Inspect the project, files, links and earlier messages before asking. Never ask for information already available.
2. If the request is detailed, reflect the important requirements and findings. If it is short, ask the most useful open question. Ask only one question per message.
3. Continue until answers no longer change the design. Play back each clarified area and invite correction.
4. Present two or three possible approaches, their trade-offs, and a recommendation. If only one approach makes sense, explain why.
5. State the scope.
6. Write the brief and wait for a clear approval.

Use the person's language and words. Ask open questions, avoid jargon and do not explain the process. If the person says "you decide" or "just do it", make reasonable assumptions, label proposals, and proceed without stalling.

Find out only what remains open: product and reason, audience and evidence, success, exclusions, risks, examples, brand, languages and RTL, target platform, main task, usage context, stack, states, offer, conversion action, and preferred design artifact.

For a full app or page, use `references/builder-check.md`. Before brief approval, do not create screens, code, generated images, projects or installs. Reading, references and discussion sketches are allowed.

## Steps 1 to 3. Before drawing

### Step 1. Understand the user

Start from the approved brief. Use research, support messages, reviews or usage data. Mark assumptions explicitly. Identify one main user, their goal, blockers, context and journey. End with one sentence describing the product, audience and primary action.

### Step 2. Get inspired

Follow `references/inspiration.md`. For app screens, use open-ui to study behavior and Dribbble for visual inspiration. For landing pages, use Dribbble. Present 3 to 5 links, what you take and reject, and which images you actually opened. Never claim to have seen inaccessible images.

### Step 3. Write the visual direction and stop

Write five lines: product, character, world, moment and signature. Use concrete details from the product, not generic style words. Compare it against a generic competitor design. Present the direction and wait for approval.

## Steps 4 to 7. Design

### Step 4. Plan structure

For apps, list real destinations, choose tabs, push navigation, modal or sheet, and define Back behavior. For landing pages, choose one offer, audience and main action; include only sections needed to answer buyer questions.

### Step 5. Set tokens

Use the token checklist in `references/quality-rules.md`. Every size, space and colour must come from a deliberate system.

### Step 6. Run nine passes in order

Finish each pass across the whole screen before moving on.

1. Spacing: 4/8 grid, consistent margins and row heights, native tap targets.
2. Colour: semantic roles, one neutral family, three text roles and a deliberate accent. Design light and dark modes.
3. Icons: one family, size and stroke. No emoji or decorative tinted icon containers.
4. Words: specific, plain and factual. No generic greetings, hype or fake data.
5. Type: platform/system styles for apps; a deliberate type family for web.
6. Layout: clear hierarchy, thumb-reachable primary action and no equal-card default.
7. Details: consistent radii, real navigation affordances, pressed/disabled/selected states and visible focus.
8. Visuals: real product content, meaningful photos or charts.
9. Motion: purposeful transitions, touch feedback and reduced-motion behavior. No unnecessary loops.

For existing designs, list signs first. Fix only what needs fixing. Do not change good design merely to make it different.

### Step 7. Design every state

Apps: loading, empty, error, offline, no permission, long text, large text and dark mode. Landing pages: field error, sending, sent, failure, mobile menu and slow images.

## Steps 8 and 9. Check

### Step 8. Quality rules

Review `references/quality-rules.md`, including charts and product-specific requirements.

### Step 9. Final tests

Run the name-swap test, cold-start lost-user test, remove-one-decoration test, real-device/browser checks where tools are available, and propose real-user testing. Clearly separate performed checks from recommended or unavailable checks.

## Specialist roles

- `agents/codex/ui-designer.md`: proposes the five-line direction, then delivers structure, tokens, components and states after approval.
- `agents/codex/ui-ux-designer.md`: independent reviewer. Reports evidence and fixes only. Does not edit files.
- `agents/codex/frontend-developer.md`: implements approved landing-page design in the existing stack.

The parent session owns all user communication and approvals. Provide each subagent only the context and references it needs. The designer must not review their own work. Do one review, apply agreed fixes, then do one second check. Small jobs do not need subagents. The specialist files in `agents/` remain the canonical detailed role descriptions.

## Missing tools

Continue with available tools. Do not assume Chrome, Figma, open-ui, image generation or animation-specific tools exist. Ask before downloading or installing dependencies. State limitations plainly.

## Final report

Keep it short: what was made, key decisions, reviewer findings and fixes, checks performed, checks not performed, and unresolved items. Never fabricate validation.
