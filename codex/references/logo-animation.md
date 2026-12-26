# Logo animation

Use this only when the person asks for a logo animation. The brainstorm in step 0 still comes first.

## Four skills that help

Each one has its own job. Check which are installed, use those, and tell the person if the job needs one that is missing.

| Skill | Its job |
|---|---|
| `logo-animation` | First, if installed. The choice of technique, and the web version (SVG in one HTML file) |
| `wiggle` | The study of the logo's parts. Also a logo that exists only as PNG or JPG, GIF and MP4 files, and the loop check |
| `text-to-lottie` | A Lottie file for an app or a website, made from the SVG |
| `claude-motion-studio` (Claude Code only) | Video: intro, outro, sound, 3D. Also the final quality check |

With none of them, you can still make the web version: one HTML file with the SVG and CSS.

**Colours:** animate the logo with its own colours plus neutrals. Do not borrow the colours of the product's screens, and ignore the sample colours in any recipe.

## The steps

Points 1 and 2 are part of the brainstorm. Point 4 is the approval of the look.

1. **Get the logo and the place.** Ask for the SVG, and where the animation will play: app launch, website, video or loader. With only a PNG, the logo moves as one piece, because its parts cannot be separated cleanly.
2. **Find the movement.** What character does the brand have, what should people feel, and what real movement fits it?
3. **Look for references** on Dribbble (`inspiration.md`).
4. **Direction, then stop.** Show two or three still frames and wait for the choice, also when the person said "you decide".
5. **Build with one technique:** draw the line, reveal with a mask, assemble the pieces, or change one shape into another. Not all together.
6. **Check** the start, middle and end frames, and the smallest size it will be shown at. The last frame must match the real logo exactly.
7. **Deliver** the animation and a still version for people who turn motion off.

## Rules for the motion

- Never stretch, skew or squash the logo. Moving, fading, masking and equal scaling are safe. A part may change shape, like dough rising into a loaf, only when the approved direction says so, and it must end as the exact logo.
- Keep the logo's empty margin clear while things move.
- The symbol leads and the name follows. Do not show the finished logo too early.
- End with a still hold, so people can read it.
- A loader ends on the same frame it started with. Nothing else loops.
- Arabic names move as whole words, revealed from right to left. Never letter by letter, because the letters are joined.

## Where the four skills disagree

| Topic | Disagreement | Do this |
|---|---|---|
| Effects | One recipe uses liquid fill, flash, shockwave, sparks and a shine together. Another says one technique | One technique, no sparks or glow |
| Ending | One recipe keeps the logo floating. A quality list wants a perfectly still hold | Still hold |
| Length | From 0.8 to 5 seconds | About 1 second at app launch, up to 2.5 on a website, 3 to 5 in a video |
| Bounce | Some use it by default for startups, or when pieces assemble | Only when the brand character is playful |
| Famous logos | `wiggle` includes animations of real brands | Study the timing, never copy them |

## App launch: the platform decides the file

- **iOS:** Apple wants a plain launch screen that looks like the first screen, and it does not move. The animation plays in the first view inside the app, and starts from a matching still frame. ([Launching](https://developer.apple.com/design/human-interface-guidelines/launching))
- **Android:** the system splash screen takes an animated vector file (`AnimatedVectorDrawable`). Google recommends 1,000 ms or less. A Lottie file cannot go there, so it plays in the first app screen instead. ([Splash screens](https://developer.android.com/develop/ui/views/launch/splash-screen))
- The four skills do not explain how to make the Android vector file. Work from Google's documentation.
- The animation must never make the app start later.

Open both pages before building, because platform rules change.

## What each route needs

Check first, and ask before you download or install anything.

| Route | Needs |
|---|---|
| Web, SVG in one HTML file | Nothing. A browser to check the frames |
| Lottie with `text-to-lottie` | Node, and its player project |
| GIF or MP4 with `wiggle` | Python with `lottie`, `pycairo` and `imageio`, and the Cairo library |
| Video with `claude-motion-studio` (Claude Code only) | Node, ffmpeg and a Remotion project |
