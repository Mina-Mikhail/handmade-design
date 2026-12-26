# Decisions: when rules or skills disagree

**Contents:** where the source skills disagree, parts of other tools not to use, corrections, Arabic, Hebrew and other scripts.

**The rule:** when one skill asks for something another calls an AI sign, avoid it by default. The person's own words still win.

| Code | Source skill |
|---|---|
| FD | frontend-design |
| US | unslop |
| MT | mobile-taste |
| MD | mobile-design |
| LP | landing-page-design |
| UP | ui-ux-pro-max |
| DS | ui-design-system |

## Where the skills disagree

### Both apps and landing pages

| Topic | Disagreement | Recommendation |
|---|---|---|
| Asking questions | LP asks everything in one message. MD has a list it must always ask. MT allows one question in total. brainstorming asks one per message until it is clear | One question per message, and only what is still open |
| Where the look comes from | UP says to run its style generator first. US and FD start from the product | Direction first. Never take the style, colours or fonts from the generator |
| Named styles | UP suggests glass, clay, soft UI or aurora for 32 of 100 product types. US and MT call this decoration | Only when the product's real world asks for it |
| AI products | UP gives them purple `#6366F1` | Accent from the product's world, no sparkle |
| Button while sending | UP says both "disable it" and "keep it enabled" | Keep it visible with progress, and ignore a second tap |
| Loading | UP accepts a spinner. MT, MD and LP want the real layout in grey | Grey layout for content, spinner only inside a button |
| Chart colours | UP: a colour for each bar. US: one accent | One highlighted series |
| Urgency and party effects | UP suggests countdowns, confetti, waiting-list counters and button glow | Only a true deadline or number. No confetti or glow |
| Small mono labels | US uses them, FD calls them a sign | Only for code and figures |

### Mobile apps

| Topic | Disagreement | Recommendation |
|---|---|---|
| Fonts | LP bans Roboto. MT and MD prefer system fonts. US allows any chosen font | System font by default, a brand font with a written reason |
| Heading weight | US 400 to 500, iOS large titles are bold | Follow the platform text styles |
| Line height | UP says 1.5 to 1.75 everywhere | Platform text styles in apps. UP's values on the web |
| Icons | LP bans Material icons, MD uses them on Android | SF Symbols on iOS, Material Symbols on Android |
| Glass | US and MT ban it as decoration, iOS system bars use it | Leave it to the system bars, never on content |
| Springs | MT likes springs for touch, US removes bouncy ones | Springs with no visible bounce |
| Haptics | MD includes button taps, MT and UP limit them | Never on plain taps |
| Six or more main places | MD says drawer, MT says fix the structure | Fix the structure first. Drawer only for truly large apps |
| Skip in onboarding | UP wants Skip and Back. MT lists slides with Skip as a sign | Remove the empty slides. Skip is right on a step that is optional |
| Dark backgrounds | MD suggests pure black, FD calls automatic near-black a sign | System dark colours by default |

### Landing pages

| Topic | Disagreement | Recommendation |
|---|---|---|
| Headline colour | LP requires a gradient, US bans it | Solid colour |
| Motion | LP animates every section and a tagline word by word. FD and US call this generic | One planned moment for the page |
| Fonts | LP allows four fonts. FD says choose for the subject. UP offers ready pairs | Choose for the product and write the reason |
| Menu | LP and UP want a floating bar, US does not need it | A quiet normal header |
| Section order | LP and UP give fixed orders | Only sections that answer a real question |
| Hyphens | LP bans them | Normal hyphens are fine |

## Parts of other tools not to use

You may have these skills installed. Each one is useful for some things. These parts are not, based on tests in December 2026. Newer versions may differ. These observations concern the referenced skills and scripts, not the host environment itself.

| Part | Why | Instead |
|---|---|---|
| `ui-ux-pro-max`: the `--design-system` command, even though it says it is required | A banking **app** got a handwriting font, weight 900 headings and a landing page layout. A habit tracker got indigo and Inter, which are signs S1 and S25 | Search one topic: `search.py "form error" --domain ux`, or `--domain chart` |
| `ui-ux-pro-max`: colour and font tables | 49 of 96 palettes are the same. White text on its orange button reaches only 2.8:1 | Steps 3 and 5 |
| `ui-ux-pro-max`: sales figures, like "86% higher engagement" | It gives no source | Real data, or no number |
| `ui-design-system`: the token script | The copy we tested stops with an error. Repaired, it has no dark mode, 10px text, 32px buttons and a bouncy curve | The checklist in `quality-rules.md` |
| `ux-researcher-designer`: the persona script | The copy we tested ignores your data and always describes the same sample users | Step 1, with real evidence |
| `mobile-app-ui-design` | It recommends emoji, glow, sparkles and glass | This skill |

**One good use for a style generator:** run it at the end as a warning. If your design looks like its answer, you made the default.

## Corrections to the source skills

- `ui-ux-pro-max` has guides for SwiftUI, React Native and Flutter, but none for Jetpack Compose. For Android, use `app.md`.
- Its SwiftUI table says "background before padding". Its own code example does the opposite, and the code is right.
- `mobile-design` says WCAG 2.2 rule 2.5.8 needs 44px targets. That rule's minimum is 24px. 44pt and 48dp are Apple and Google guidance, and still the right targets.
- `mobile-taste` and `mobile-design` say Apple sign-in is always required beside social login. See `app.md` for the current rule.

## Arabic, Hebrew and other scripts

- The whole layout mirrors, not only the text. Back arrows and progress bars flip. Play buttons, clocks and logos do not.
- No letter spacing and no italic on Arabic. More line height: 1.6 to 1.8 for body text.
- Use a font drawn for the script. Cairo or Tajawal on everything is the Arabic version of "nobody chose this".
- One digit system per screen, Arabic punctuation (`،` `؟`), and `+12%` must not turn into `12%+`.
- Avoid translated-sounding copy and hype such as `ثوري` or `أهلاً بعودتك! 👋`.
- Quran and other quoted text: exact, from a verified source, with no effects.
- Korean, Japanese and Chinese: a font for the script, no italic, correct line breaking.
- The leading side is where reading starts. In Arabic and Hebrew that is the right side, so "important things on the left" becomes "on the right".
