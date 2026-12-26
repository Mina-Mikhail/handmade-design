# Mobile app rules

Use this in steps 4 to 7. It covers native iOS and Android, and any framework that must feel native on them.

**Contents:** structure, what native means, platform facts that changed, building it, quick searches in code.

## Structure first

- List the places people really go. Three to five of them become tabs. With two, you may not need tabs. With six or more, fix the structure before adding a menu.
- Choose how each screen opens: a detail is a **push**, a short task is a **modal**, a quick choice is a **sheet**. A sheet that needs its own Back button should have been a modal.
- Every modal has a visible way to close it. Back always goes back one step, and each tab remembers its place.
- Put the main action in the lower half, where the thumb is. Rare or dangerous actions can be at the top.
- One header owns the title and Back. Do not repeat the title in the content.

## What "native" means on each platform

The same brand can live on both, but these parts should feel right on each one.

| Part | iOS | Android |
|---|---|---|
| Main navigation | System tab bar, 3 to 5 places, for places and not actions | Material navigation bar, 3 to 5 places |
| Back | Swipe from the left edge, back button at top | System back gesture or button, with predictive back |
| Text | SF Pro text styles, body 17pt, Dynamic Type | Roboto or brand font on the Material scale, body 16sp, always `sp` |
| Icons | SF Symbols, same weight as the text | Material Symbols, filled when selected |
| Touch feedback | Light highlight or small press effect | Ripple |
| Tap area | 44pt | 48dp |
| Short tasks | Sheet with a grabber | Modal bottom sheet or full-screen dialog |
| Short messages | Inline message or banner | Snackbar, one action such as Undo |
| Confirm delete | Action sheet or alert, red action | Dialog |
| Colour | System colour roles such as `label` and `systemBackground` | Material colour roles, dynamic colour when it fits the brand |
| Large screens | Sidebar on iPad | Navigation rail, list beside detail |

Use system components where possible, so they update with the platform. Check the current Apple and Google pages before relying on an exact size.

## Platform facts that changed

Many guides and skills are behind on these.

- **iOS glass:** Apple's current guidance uses Liquid Glass for bars and controls, not for content, and says to use it sparingly on custom controls. So use the system bars and let iOS draw the glass. Do not add your own glass cards. ([Materials](https://developer.apple.com/design/human-interface-guidelines/materials), [Adopting Liquid Glass](https://developer.apple.com/documentation/technologyoverviews/adopting-liquid-glass))
- **Android navigation bar:** Material 3 no longer recommends the older bar and suggests the shorter flexible one. ([Navigation bar](https://m3.material.io/components/navigation-bar/overview))
- **Signing in on iOS:** Apple's rule 4.8 asks for a login option that protects privacy beside a social login, with some exceptions. Sign in with Apple meets it and is the simplest choice. ([App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/))

## Building it

- Follow the project's own stack, components and theme. Do not bring a second component library.
- Put colours, type and spacing in the theme, and use roles in screens, never fixed values.
- Support light and dark, large text, and a screen reader name for every control from the first version.
- For iOS and Android together, share the brand and the content. Let navigation, icons, touch feedback, pickers and dialogs follow each platform.

## Quick searches for native projects

A result is something to look at, not proof.

- Fixed text size in SwiftUI: `grep -rnE "\.system\(size:" --include="*.swift" .`
- Fixed colours in SwiftUI: `grep -rnE "Color\((red|hex):" --include="*.swift" .`
- Fixed colours in Compose: `grep -rnE "Color\(0x[0-9A-Fa-f]{8}\)" --include="*.kt" .`
- Text size in `dp` instead of `sp` in XML: `grep -rnE 'textSize="[0-9.]+dp"' --include="*.xml" .`
- Purple defaults: `grep -rniE "(6366F1|7C3AED|8B5CF6)" --include="*.swift" --include="*.kt" --include="*.xml" .`
- Gradients: `grep -rnE "LinearGradient|linearGradient" --include="*.swift" --include="*.kt" .`

For React Native, the `mobile-taste` skill has its own list in `_shared/references/tells.md`, if it is installed.
