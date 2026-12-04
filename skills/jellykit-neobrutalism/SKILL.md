---
name: jellykit-neobrutalism
description: "Design, implement, or review Jellykit-inspired warm neobrutalist interfaces: paper surfaces, pastel categories, bold borders, hard offset shadows, editorial typography, tactile states, light/dark themes, and responsive utility workspaces. Use when asked for Jellykit style, warm or pastel neobrutalism, or to recreate this visual and interaction language in a dashboard, tool, or web app."
---

# Jellykit Neobrutalism

Apply the design language studied at [Jellykit](https://jellykit.site/): **warm paper-and-pastel neobrutalism with an editorial hierarchy and a utility-dashboard layout**. This is a reusable style interpretation, not an official Jellykit package.

## Choose the deliverable

- For implementation, inspect the project's existing routes, tasks, components, tokens, and UI framework. Map this style onto those structures. Preserve the user's branding, content, workflows, and working integrations unless asked to change them.
- For a mockup, use actual page/task names and label illustrative data. Show the main task and its important states, rather than a generic dashboard full of cards.
- For a review, identify concrete deviations and prioritize them. Do not modify code when the request is report-only.

Read [references/design-system.md](references/design-system.md) for the token tables, layout recipes, state behavior, and observed-versus-adapted distinctions. The skill works offline; revisit the source only when the user requests a fresh comparison or current site behavior matters.

## Keep the visual signature

1. Use warm cream paper, near-black ink, crisp 2px outlines, small radii, and hard diagonal shadows with **zero blur**. Let neutral surfaces occupy most of a working screen.
2. Give categories stable pastel identities. Reserve semantic success, warning, and error colors for actual status. Put dark text on light pastels; do not assume white text will be readable.
3. Use bold, tightly tracked editorial headings, a readable sans-serif body, and monospace metadata/keyboard hints. Keep large display type at page entrances; dense tools need a quieter hierarchy. Adapt uppercase, tracking, and line height for long or Vietnamese text.
4. Make controls feel pressed: a small lift and larger shadow on hover, a downward movement and collapsed shadow on activation. Keep focus visible independently of hover and selection. Disable motion under reduced-motion preferences.
5. Use selective emphasis: a featured action, tinted category card, or small sticker label. Avoid turning every field, table cell, chart, and editor into a loud outlined card.

## Arrange around the task

Choose the appropriate layout, not every layout at once:

- **Home/catalog:** persistent desktop navigation, compact toolbar, strong introductory action, featured items mixed with compact lists, search/filter chips, useful empty states.
- **Working tool:** contextual actions, mode controls, a dominant editor/canvas, optional inspector, and a compact status footer. Keep data and results more prominent than decoration.
- **Mobile:** remove the desktop sidebar below roughly 48rem. A catalog may use a top bar and bottom navigation; a working tool may put its inspector behind a Details sheet/dialog. Stack columns and let tab/chip rows scroll locally. Keep bottom actions and notifications clear of safe areas.

Use the reference dimensions as starting points, not requirements for every product. Avoid copying Jellykit's sponsor area, logos, business claims, or tool catalog into another application.

## Carry the style through behavior

- Provide explicit labels for the main action and contextual secondary actions. Use existing project behavior for loading, disabled controls, selection, and errors.
- Put actionable validation near the affected input; include location and a recovery action when known. Keep blocking errors visible until resolved.
- Use a polite status region for progress and brief success notifications. Do not toast every progress tick. Include text/icons so color is not the only signal.
- Use a command palette when the product has enough destinations/actions to justify one. Support keyboard navigation and visible shortcut hints; preserve standard editing shortcuts.
- Use confirmation for consequential destructive actions with a specific scope and clear Cancel action. Ordinary reversible edits should stay immediate.
- Keep dialogs keyboard-operable, label them, manage focus, support Escape where appropriate, and return focus to the trigger.

## Reuse the assets

- [assets/jellykit-neobrutalism.css](assets/jellykit-neobrutalism.css): authored framework-neutral tokens and scoped components. Apply `class="jk"` to the app root and optionally `data-jk-theme="light"` or `"dark"`; no explicit theme follows the system. Translate tokens/components into the project's existing styling system rather than adding a second framework. Keep `--jk-*` names or map them deliberately.
- [assets/specimen.html](assets/specimen.html): an original, dependency-free browser specimen with theme switching, keyboard search, JSON formatting, inline validation, a mobile inspector, notifications, and a destructive-action dialog. Open alongside the CSS file to study states. It is a style/interaction reference, not an application backend.

## Verify the result

Render the actual deliverable in light and dark at desktop, tablet, and narrow mobile widths (e.g. 1440, 1024, 390, and 320 CSS px). Check long labels, empty/error/loading states, keyboard focus, touch targets, reduced motion, and page overflow. Test real actions and the relevant project build, not only static markup. Check contrast for the final foreground/background pairs, including pastel badges, disabled labels, and dark theme controls.

Report what was implemented and what was actually inspected or tested. If browser access or an integration is unavailable, state the remaining visual/functional verification instead of claiming completion from a build alone.
