# Signs that a design was made by AI

Use this in step 6 and in every audit.

**Contents:** how to audit, six root causes, mobile app signs (M), signs on both (S), landing page signs (W), the second trap (T).

## How to audit

1. Look at a real screenshot, not only at the code.
2. List each sign you find: its ID, where it is, and the fix. Skip rows that do not apply to this platform.
3. Judge the total. One sign alone proves nothing. Three or four together on one screen is what makes people say "AI made this".
4. Say what already works, so a good part is not lost in the fix.

**Strength:** **Strong** = two or more source skills agree. **Single** = one skill. **Depends** = fine in some products, or the skills disagree. A sign is never a ban: if the person asked for it, or the product's world asks for it, keep it and say why.

| Code | Source skill |
|---|---|
| FD | frontend-design |
| US | unslop |
| MT | mobile-taste |
| MD | mobile-design |
| LP | landing-page-design |
| UP | ui-ux-pro-max |
| DS | ui-design-system |

## Six root causes

1. **Defaults instead of decisions.** Nobody chose the font, the colour or the five tabs.
2. **Decoration in the wrong place.** Effects go on buttons, borders and backgrounds instead of one piece of real content.
3. **It could belong to any product.** Swap the app name and the screen still works.
4. **Everything has the same weight.** Same cards, same size, same shadow, so nothing leads the eye.
5. **No system.** Spacing, greys, corners and icon sizes change from place to place.
6. **Only the happy path exists.** No empty, loading, error or offline state, and some controls do nothing.

Fix the cause and several signs disappear together.

## Mobile app signs

| ID | Sign | Do this instead | Strength |
|---|---|---|---|
| M1 | Home, Search, +, Alerts, Profile, whatever the app is | List the real main places first, then use 3 to 5 tabs or none | Strong: MT MD |
| M2 | A Settings or Logout tab | Settings behind profile, logout inside settings | Single: MT |
| M3 | Website menu on a phone: hamburger, logo, links | Tabs and the native header | Strong: MT MD |
| M4 | Three intro slides with drawings, dots and Skip | Each step asks a useful question or shows the real product | Single: MT |
| M5 | Full-width pill button floating above the bottom edge | A footer that respects the safe area, or a button in the content | Single: MT |
| M6 | Content under the notch, home bar or Android navigation bar | Use safe-area values, not a fixed number like 50 | Strong: MT MD |
| M7 | Two headers, a repeated title, or a hand-made `< Back` | One native header owns title and back | Single: MT |
| M8 | Tab bars inside tab bars | Flatten the structure | Single: MT |
| M9 | An arrow on every row, even rows with a switch | Arrow means "opens a new screen", nothing else | Single: MT |
| M10 | Settings as one flat list, or a card for each setting | Grouped sections, dangerous actions last | Single: MT |
| M11 | Small tap areas, or targets too close | At least 44pt on iOS, 48dp on Android, 8 apart | Strong: MT MD UP |
| M12 | Main action at the top of a tall phone | Lower half of the screen, where the thumb is | Strong: MT MD |
| M13 | No reaction on touch, or the same default fade on everything | Small press effect on iOS, ripple on Android | Strong: MT MD UP |
| M14 | System pop-up for success, errors and information | Pop-up only to confirm something destructive | Single: MT |
| M15 | Vibration on every tap | Only for selections, important confirmations and results | Depends: MT and UP say sign, MD is looser |
| M16 | Notification or location request at first launch | Explain and ask when the user needs it | Single: MT |
| M17 | Keyboard hides the button, wrong keyboard type, placeholder instead of label | Button stays visible, right keyboard and autofill, label above | Strong: MT UP |
| M18 | iOS and Android are identical where they should differ | Follow `app.md`. Decide what stays shared | Strong: MD MT |
| M19 | Back gesture is broken, or a tab forgets where you were | Back always goes back one step, each tab keeps its place | Strong: MD MT UP |
| M20 | Everything opens as a pop-up or bottom sheet | Detail = push. Short task = modal. Quick choice = sheet | Strong: MD MT |
| M21 | Text ignores the phone's text size setting, or the layout breaks | Test large text sizes | Strong: MD MT UP |
| M22 | Shadows show on iOS but not on Android | Define both together | Single: MT |
| M23 | Pastel circles with initials for every person | Real photos, or one deliberate avatar style | Single: MT |
| M24 | Fixed widths that break small phones, or a phone layout stretched on a tablet | Flexible width with a maximum | Strong: MT MD |
| M25 | An action that only works by swiping | Also give a visible button | Strong: MD MT |
| M26 | White flash, font jump or stutter at start and while scrolling | Match splash to first screen, use proper long lists | Strong: MT MD UP |
| M27 | Floating + button and pull-to-refresh added by habit | + only when creating is the main job, refresh only on content that changes | Depends: MT and MD question the + button. MT wants refresh on every feed, UP only where needed |
| M28 | Paywall with a hidden close, fake countdown, no restore | Close is visible at once, honest price, restore link | Single: MT |
| M29 | "Delete account" leaves notifications or data behind | Clear everything the app started | Single: MT |
| M30 | List rows play their entrance again every time you scroll | Animate only the first few rows, once | Single: MT |
| M31 | Sign-in screen built like a poster: big drawing, `Welcome back! 👋`, no autofill | Small app name, sign-in options, autofill on, button above the keyboard | Single: MT |

## Signs on both apps and websites

S11, S15, S17 and S18 are the strongest ones on mobile.

### Colour and surfaces

| ID | Sign | Do this instead | Strength |
|---|---|---|---|
| S1 | Purple, indigo or violet-to-blue gradients (`#6366F1`, `#8B5CF6`, `#7C3AED`) | One neutral family plus one accent from the product's world | Strong: US MT MD. UP agrees for some products, but gives purple to AI products |
| S2 | Gradient text in headlines, numbers or logo | Solid text colour | Depends: US bans it, LP asks for it on websites |
| S3 | Coloured glows, neon borders, glowing pills | Thin quiet borders and small surface steps | Single: US |
| S4 | Blurred blobs or colour washes behind content | Flat background, or one real visual | Strong: US FD LP |
| S5 | Glass and blur everywhere to look premium | Blur only over photos, video or overlays. On iOS, the system bars are the exception | Strong: US MT |
| S6 | The accent colour is everywhere | Main action, selection, or one key number | Strong: US MT |
| S7 | Many nearly identical greys or tints | Three text roles: primary, secondary, muted | Strong: US MT |
| S8 | Pale grey text that is hard to read | At least 4.5:1 contrast for normal text | Strong: MD US UP |
| S9 | Red, green or orange used as decoration | Keep them for error, success and warning, and add an icon or text | Strong: MD US UP |
| S10 | Dark mode is missing, or is the light mode inverted | A separate dark palette with softer colours and off-white text | Strong: MD MT UP |
| S55 | The stock palette: blue `#3B82F6`, orange button `#F97316`, near-white page `#F8FAFC` | An accent from the product's world | Found in testing: UP gives this same palette to 49 of its 96 product types |

### Cards, shapes and data

| ID | Sign | Do this instead | Strength |
|---|---|---|---|
| S11 | Everything sits in the same white rounded card with the same soft shadow | Group with space, thin lines and lists. A card is one separate, tappable thing | Strong: FD MT US |
| S12 | One big corner radius on everything, or everything is a pill | Radius by size. Inner = outer minus padding | Strong: FD US MT LP |
| S13 | A coloured border on only one side of a card | All sides or none | Single: LP |
| S14 | Badges everywhere: `NEW`, `PRO`, `Beta 🚀` | Only for a real state, one per row at most | Strong: US MT |
| S15 | Three or four equal stat cards at the top, whether or not the numbers matter | One main number, or none | Strong: MT FD |
| S16 | Rainbow or glowing charts, and a mini chart in every stat card | One main chart with one highlighted series | Single: US |

### Icons and logo

| ID | Sign | Do this instead | Strength |
|---|---|---|---|
| S17 | Emoji used as icons in menus, buttons, cards | One icon set | Strong: US MT UP |
| S18 | Every row starts with a coloured icon inside a tinted rounded square. MT calls this the most recognisable mobile sign | Plain icon at a fixed width, or no icon | Single: MT, but very common |
| S19 | Sparkle ✨ on anything about AI | Remove it, or a plain icon that explains something | Single: US |
| S20 | Mixed icon families, sizes and line thickness | One family, one size, one stroke | Strong: US MT UP |
| S21 | Logo is a gradient tile, glossy ball or glowing dot | Product name in good type, with one flat simple mark | Single: US |

### Type

| ID | Sign | Do this instead | Strength |
|---|---|---|---|
| S22 | Small ALL-CAPS wide-spaced label above every heading | Remove it, or use sentence case when it adds information | Strong: FD US |
| S23 | Very heavy headings (800 to 900) | Use size for importance | Strong: US LP |
| S24 | One word in the headline in italic, bold or another colour | Treat the whole headline as one piece | Strong: FD, and US LP ban italics |
| S25 | A font nobody chose: Poppins or Nunito in apps, Inter on the web | System font, or a font with a written reason | Strong: FD US LP MT |
| S26 | Too many sizes, or every screen opens with the same big bold title and grey subtitle | A short type scale, used differently where content differs | Strong: US MT MD LP UP |
| S27 | Mixed number formats, like `$48,210` beside `$124,860.40` | One format, equal-width digits | Single: US |
| S28 | Monospace font on small labels just to look technical | Only for code or real figures | Depends: FD says sign, US allows it |

### Spacing and layout

| ID | Sign | Do this instead | Strength |
|---|---|---|---|
| S29 | Random spacing values like 13 or 7 | A 4 and 8 scale | Strong: US LP MT UP DS |
| S30 | Space inside a group is as big as the space between groups | Small inside, larger between | Single: US |
| S31 | Similar rows with different heights, icons off their column | Same thing, same size, one line | Strong: US MT |
| S32 | Everything is centred | Start from the top and the leading side. Centre only empty states and sign-in | Strong: US MT |
| S33 | 01 / 02 / 03 numbers on things that are not steps | Numbers only for a real sequence | Single: FD |
| S34 | Filler details: `A · B · C` lines, `WORD — fragment` labels, `→` on every link | Remove them unless they carry meaning | Single: FD |

### Words

| ID | Sign | Do this instead | Strength |
|---|---|---|---|
| S35 | `Welcome back, John! 👋` | Name the screen or the period, like `October 2026` | Strong: US MT |
| S36 | Hype: supercharge, seamless, unlock, elevate, unleash, effortless | Say what the product does | Strong: US MT LP |
| S37 | Exclamation marks and party voice: `You're all set! 🎉` | Calm, specific sentence | Strong: US MT LP |
| S38 | A headline that fits any product | Use nouns only this product has | Strong: US LP FD |
| S39 | Fake data: John Doe, Acme, `$123,456`, `99.99%` | Believable sample data in mockups, real facts in the product | Strong: US MT LP UP |
| S40 | Claims with no source: `Trusted by 10,000+ teams`, five stars | A real, specific fact, or remove it | Strong: US LP |
| S41 | Vague buttons: `Submit`, `Learn more` | Verb plus result: `Save changes` | Strong: FD LP |
| S42 | `+12%` with no comparison | `+12% vs last month` | Single: US |
| S43 | Wordy labels: `Search anything...` | `Search`, with no full stop on labels and buttons | Single: US |
| S44 | Long dashes (—) all over the interface text | Comma, full stop, or a rewrite | Strong: MT FD |
| S45 | Vague or cute errors: `Oops! Something went wrong` | What failed and what to do: `Upload failed. The file is over 20 MB.` | Strong: FD LP UP |

### Motion

| ID | Sign | Do this instead | Strength |
|---|---|---|---|
| S46 | Every element fades and slides in | One planned entrance, then motion only when it answers an action | Strong: FD US MT UP |
| S47 | Things pulse, float, shimmer or breathe forever | Loop only for something truly live | Strong: US UP |
| S48 | Every card grows or animates on hover (web and pointer devices) | Small colour or surface change | Strong: US FD |
| S49 | Bouncy movement on simple controls | Smooth movement with no visible bounce | Single: US |
| S50 | Reduced-motion setting is ignored | A simple fade or nothing | Strong: FD LP MT UP |

### Behaviour

| ID | Sign | Do this instead | Strength |
|---|---|---|---|
| S51 | No empty, error or offline state | Design all of them for every data screen | Strong: MT MD LP FD UP |
| S52 | Only a spinner while loading | Grey placeholder in the shape of the real layout | Strong: MT MD LP |
| S53 | Controls that do nothing: dead links, a setting that is never saved | Connect it or remove it | Strong: MT LP |
| S54 | No screen reader labels, no visible focus | Add both | Strong: FD LP US MT MD UP |

## Landing page signs

| ID | Sign | Do this instead | Strength |
|---|---|---|---|
| W1 | Pill above the headline: `✨ Introducing X 2.0` | Remove it, or a quiet link if it is real news | Strong: US FD |
| W2 | The standard hero: pill, centred headline, grey text, two buttons, picture below | Text beside a large visual, a full scene, or text over a large product view | Single: US |
| W3 | Three or more buttons, or avatars and chips under the buttons | One main action, one quiet second action | Strong: US LP |
| W4 | Hero made of a huge number, small label and gradient | Open with the most typical thing from the product's world | Single: FD |
| W5 | Three or six equal feature cards: icon, bold title, vague line | Fewer features, concrete copy, different sizes | Strong: US FD |
| W6 | Glossy blobs, orbs, robots, glowing brains, circuits | The product itself, or one object you can explain in one sentence | Single: US |
| W7 | An image in every section, text baked into images, hard image edges | One strong visual that blends into the page | Single: US |
| W8 | Parallax and floating pieces | Still layout | Single: US |
| W9 | Empty band in the first screen, or a hero with no real visual | Compose the first screen as a whole | Single: US |
| W10 | Floating blurred pill menu by habit | Logo, links, one button | Depends: US says not needed, LP and UP ask for it |
| W11 | The same section order on every page | Only sections that answer a real question for this buyer | Depends: own judgement, LP recommends an order |
| W12 | One word alone on the last line, or awkward line breaks | Balanced wrapping | Single: LP |
| W13 | Default favicon, no 404, no privacy link, no share image, no alt text | Finish them before launch | Single: LP |
| W14 | Breaks on a phone, or the preview is only shrunk | Check at 390px and simplify the preview | Strong: LP FD US UP |
| W15 | Browser pop-up alerts for errors | Message beside the field | Single: LP |
| W16 | A dashboard squeezed into a narrow centred column | Full window, fluid content | Single: US |

## The second trap: the "cleaned up" AI look

People remove the purple and land on another template. These looks are fine when the product asks for them, and a sign when nobody chose them.

| ID | Look | Source |
|---|---|---|
| T1 | Cream background, elegant serif headline, terracotta accent | FD |
| T2 | Near-black screen with one acid green or bright orange-red accent | FD |
| T3 | Newspaper style: thin lines, square corners, dense columns | FD |
| T4 | Plain grey page, Inter, white text, one coloured button | US |
| T5 | Swapping one trend for another: glass, grain, noise, neon, bento grid | US |
| T6 | The same clean layout, font and palette for every product | US FD |
| T7 | A named style picked from a menu: glass, soft UI, clay, aurora. UP itself marks soft UI (neumorphism) as low contrast | Found in UP |
