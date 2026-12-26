# Tokens, quality rules, charts and product needs

**Contents:** token checklist (step 5), quality rules Q1 to Q38 (step 8), charts, what each product type needs.

## Token and component checklist

Decide these before drawing screens.

| Group | Decide |
|---|---|
| Colour roles | Background, surface, border, three text roles, accent, text on accent, success, warning, error. Each one in light **and** dark |
| Type | A short list of named styles: size, weight, line height |
| Spacing | 4, 8, 12, 16, 24, 32, and larger steps for landing pages |
| Sizes | Control heights and icon sizes. Touch controls are 44pt or 48dp, not 32 or 40 |
| Corners | Three or four values, used by role |
| Borders and depth | One hairline, two or three levels. On Android, elevation is defined together with the iOS shadow |
| Motion | Two or three durations and one curve, with no visible bounce |
| Widths | Phone and tablet for apps. 320, 375, 768, 1024 and 1440 for landing pages |

Name tokens by their job (`text-secondary`), not by their look (`grey-500`).

**For each component write:** what it is for, its parts, sizes, all states, how it behaves, its screen reader name, and what differs between iOS and Android.

## Quality rules

These are not AI signs. They are what a finished product gets right. Rules already in the sign lists are not repeated. The source is ui-ux-pro-max, unless (MD), (MT) or an agent's name is shown.

| ID | Where | Rule |
|---|---|---|
| Q1 | Both | Every field has a visible label. Required or optional is marked |
| Q2 | Both | Check a field when the user leaves it. Show the error under it, and move to the first error on sending |
| Q3 | Both | Password fields have a show button, allow paste and allow autofill |
| Q4 | Both | Fields look like fields, not like plain text |
| Q5 | Both | On sending: show progress in the button, ignore a second tap, then show success or the error |
| Q6 | Both | Ask only what is needed now |
| Q7 | Both | Show loading if something takes longer than about 0.3 seconds |
| Q8 | Both | Confirm before deleting or anything that cannot be undone |
| Q9 | Both | Success is visible and short, about 3 to 5 seconds. Errors stay until the user acts |
| Q10 | Both | Long tasks show progress and allow Back. Optional steps allow Skip |
| Q11 | Both | The current tab or page is clearly marked |
| Q12 | Both | A link opens the exact screen. On the web, filters and tabs are kept in the address |
| Q13 | Web | A fixed header never covers content. Breadcrumbs only with three or more levels |
| Q14 | Both | Search suggests while typing. "No results" offers a next step |
| Q15 | Both | Long text is cut cleanly, with a way to see all of it |
| Q16 | Both | Dates, numbers and money follow the user's region |
| Q17 | Both | Keep space for images and late content, so nothing jumps |
| Q18 | Both | Screen readers hear errors and changes. Decorative icons are hidden from them |
| Q19 | Web | Real buttons and links, headings in order, logical Tab order, a skip link |
| Q20 | Web | Never block zoom |
| Q21 | Web | Body text 16px or larger, line height 1.5 to 1.75, 65 to 75 characters per line |
| Q22 | Both | One or two moving things per view. Small feedback 150 to 300 ms |
| Q23 | Both | Things enter fast then slow down, and leave slow then speed up. Move position and opacity, not size |
| Q24 | Both | Images have the right size and format. Load the ones below the first screen later |
| Q25 | Both | Lists over about 50 rows load rows as needed |
| Q26 | Web | Text is visible while fonts load, and does not jump. Extra scripts load last |
| Q27 | Web | Layers have a fixed order. Full-height sections allow for the phone browser's bars |
| Q28 | Web | Video is muted, has captions and stops when off screen |
| Q29 | App | Start in under 2 seconds, screen change under 0.3, smooth scrolling on a slow phone (MD) |
| Q30 | App | Offline: show saved data with "last updated", keep unsent work, send it once later (MD) |
| Q31 | App | Few notifications, no private data in them, respect quiet hours (MD) |
| Q32 | App | Ask people to sign in as late as the product allows (MT) |
| Q33 | Both | AI features: label AI content, show long answers as they arrive, allow retry and feedback |
| Q34 | Web | A fixed header, cookie banner or chat button never covers the control that has keyboard focus (ui-ux-designer) |
| Q35 | Both | Never ask for the same information twice in one flow. Fill it in, or offer it again (ui-ux-designer) |
| Q36 | Both | Controls, icons and field borders that carry meaning have at least 3:1 contrast (ui-ux-designer) |
| Q37 | Both | AI features: people can edit an answer or change one part of it. Show when the AI is unsure, and ask before an important action (ui-ux-designer) |
| Q38 | Web | Main content visible in under 2.5 seconds (LCP), reaction to a tap under 200 ms (INP), layout movement under 0.1 (CLS) (frontend-developer) |

## Charts

| You want to show | Use | Watch out |
|---|---|---|
| Change over time | Line | Label the line directly |
| Compare things | Sorted bars with values | One highlighted bar, not a colour for each |
| Parts of a whole | One stacked bar, or a list with bars | Pie only for five parts or fewer |
| Progress to a goal | Progress bar or bullet chart | Show the number too |
| Something unusual | Line with the point marked and named | Not by colour alone |
| Forecast | Solid line, then dashed, with a light range | Say which part is a forecast |
| Places | Map with text labels | Add a list for screen readers |
| Two things at once | Heat map with numbers | One colour from light to dark |

Every chart also has a text summary or a table. One main chart per screen.

## What each product type needs

These are needs and warnings, not styles. The look still comes from step 3.

| Product | Must have | Avoid |
|---|---|---|
| Banking and money | Clear fees, visible security, history, numbers that line up | Playful look, hidden fees, digits that jiggle |
| Health | Easy to read, calm, private | Neon, heavy motion, red for progress |
| Mental health | Privacy, crisis help, progress without guilt | Too much motion, pressure to keep streaks |
| Fitness | One main number per screen, plain encouragement | Three stat cards, guilt messages |
| Shopping | Large product photos, clear price and button | Badge clutter, false countdowns |
| Social | The content is the interface, fast feed, care about addictive design | Heavy cards around posts, bait badges |
| Work tools | Speed, few steps, dense but ordered | Tours, celebration pop-ups |
| Learning | Visible progress, right level for the age | Difficult words, too much on a screen |
| Children | Touch areas of 56pt or more, high contrast | Tricks, ads near buttons, endless scrolling |
| Older people | Large text, simple navigation, high contrast | Small text, hidden menus |
| Travel and delivery | Live status, map, full cost | Tracking that does not update, long booking |
| Government | Highest contrast level, plain words | Ornament, motion |
| News and reading | Good text layout, speed, search | Clutter |
| Local service, such as a clinic, salon or repair | Services, prices, hours, place, easy booking, real qualifications | Hidden prices or contact details, stock photos |
| AI and chat | Answers appear as written, quiet interface | Slow response, purple and sparkles |

If your product is not here and `ui-ux-pro-max` is installed, read the last column, "Key Considerations", in its `data/products.csv`. Its search command leaves that column out and shows only style picks, which you should not use.
