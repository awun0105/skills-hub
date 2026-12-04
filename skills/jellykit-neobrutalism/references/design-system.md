# Warm neobrutalist design system

## Provenance and limits

Reference study: **2026-12-04**, https://jellykit.site/, home, settings, design tools, and JSON Formatter; browser inspection at 1440×1000, 1024×900, and 390×844, including theme changes and interactive feedback. This is an independently authored interpretation of observable UI. No site source, logo, font binaries, images, or commercial claims are bundled.

- [Home](https://jellykit.site/): navigation, editorial hero, category sections, featured/compact lists, empty states.
- [Settings](https://jellykit.site/settings/): appearance and consequential-action dialog.
- [Design category](https://jellykit.site/design/): palette and design-tool context.
- [JSON Formatter](https://jellykit.site/tools/json-formatter/): editor, document inspector, validation, mobile Details, contextual actions.
- [Neobrutalism Generator](https://jellykit.site/tools/neo-brutalism-generator/): borders, hard shadows, tactile controls. URLs and site content can change.

The classification **neobrutalism** fits the conspicuous outlines, hard offset shadows, high-contrast typography, and playful flat colors. “Warm paper-and-pastel” describes this particular variant. It does not use soft embossed neumorphism or translucent glass as its organizing surface treatment.

Tables marked **observed** record computed values from the study. Bundled CSS and HTML are **authored adaptations**, with accessible foreground mappings, reusable names, responsive hit areas, and extra dark values. They are not a pixel-perfect export or a compatibility promise for all original components.

## Color: observed light tokens

| Role / source name | Value | Application |
|---|---|---|
| Canvas / paper | `#eee9df` | Main application background |
| Sidebar / paper-2 | `#ece6da` | Navigation surface |
| Surface | `#f8f5ee` | Panels and cards |
| Secondary surface | `#e4ddd0` | Recessed regions |
| Field | `#faf7f1` | Inputs and editor |
| Ink | `#2b2a27` | Primary text and outlines |
| Ink-2 | `#4a463f` | Secondary text |
| Ink-3 | `#6b665c` | Muted readable text |
| Ink-4 | `#9a958a` | Decoration; verify before text use |
| Shadow | `#3a3833` | Hard offset shadow |
| Yellow | `#fadd7c` | Featured and selected surfaces |
| Accent / focus | `#3554f5` | Links and focus indication |
| Accent foreground | `#ffffff` | Light-theme accent buttons |
| Success / soft | `#12804a` / `#12804a1f` | Positive status |
| Warning / soft | `#9a6500` / `#9a65001f` | Caution |
| Danger / soft | `#d4291b` / `#d4291b1a` | Error and destructive actions |

| Decorative category | Observed value | Decorative category | Observed value |
|---|---|---|---|
| Mint | `#8be4b6` | Pink | `#faaccf` |
| Rose | `#fa89ba` | Acid | `#c9f07a` |
| Lavender | `#c9bcf5` | Blue | `#8196f5` |
| Cyan | `#7cdbe4` | Orange | `#fab775` |
| Coral | `#fa9387` | Tan | `#dcb996` |
| Magenta | `#e788f5` | | |

Keep category hues stable across navigation, cards, and inspector headers. They do not substitute for semantic states. For example, a mint “Local” badge describes execution mode; it does not prove a task succeeded. Communicate privacy or local-processing claims only when the implementation supports them.

## Dark theme: observed subset

| Role | Observed value |
|---|---|
| Canvas | `#1b1b1a` |
| Sidebar | `#151515` |
| Surface | `#232321` |
| Field | `#181817` |
| Ink | `#dcd8cf` |
| Shadow | `#8f8a80` |
| Yellow | `#ddc15c` |
| Accent | `#8ea2ff` |
| Danger | `#ff7a6e` |
| Success | `#5fd99a` |

Do not invert the whole page or put light text on a pale pastel. The starter uses a stable dark `--jk-on-pastel`, a dark foreground on bright dark-theme accent buttons, and separately authored muted, border, and soft-status colors. Authored light notice foregrounds (`--jk-danger-text: #b51d13`, `--jk-warning-text: #805300`) strengthen contrast over tinted error/warning backgrounds; the original semantic hues remain available for other uses. Preserve the paper/ink hierarchy while checking each pairing. Theme selection should support Light / Dark / System when the product needs it; persist through the project's existing preferences layer.

## Geometry and typography

Observed geometry: 2px standard borders; 3px prominent drop-zone border; radii 3, 6, and 10px; 2/4/6/8px diagonal, zero-blur shadows; 4px spacing base. Desktop sidebar 248px and toolbar 56px. A sidebar can be a persistent flex child rather than `position: fixed`.

Observed typography: Inter Variable with Helvetica Neue/Arial/system fallbacks; system monospace for metadata. Home display headings use weight 900, tracking about −0.055em, and line height about 0.86, scaling up to 72px. Body is around 14px; controls 13–15px. These extreme display settings belong to short editorial headings. **The starter intentionally uses more forgiving line height and body sizing**, particularly for accents, translations, and long titles. Avoid external font loading unless the project already handles it.

Suggested hierarchy in a real tool: display heading 40–72px only at entry; page title 28–40px; section title 20–24px; body 14–16px; metadata 11–13px. Use relative units and allow zoom. A small visible desktop button can have a larger hit area; keep mobile controls around 44px or greater. Small radii and flat fills retain character without sacrificing readability.

## Composition recipes

### Home and catalog

Use a desktop sidebar and compact toolbar; organize the primary region into an editorial introduction, one obvious action, then featured items and compact lists. Use category headers and consistent color accents. Avoid a uniform grid of equally weighted cards. A developer tool does not need Jellykit's sponsor column. Empty favorites/recent states should explain both what appears and how to add it.

### Task workspace

Put a short title and contextual actions above the main work surface. Mode controls sit near the editor/canvas they affect. Keep the optional inspector quieter and narrower than the work surface. Place line count, validation, or job status in a compact footer. Use local scrolling for source editors/tables so long data cannot widen the whole application. Keep an existing 3D viewport, visualization, or masking workflow fully functional when reskinning.

### Responsive arrangement

Observed breakpoints include 40, 48, and 64rem. Below 48rem the desktop sidebar disappears. Catalog home uses a 56px top bar and a 64px bottom bar with Home / Browse / Search / Recent / Settings; Browse opens a dialog. The JSON tool instead preserves editor space and moves document/formatting controls behind Details. Do not impose catalog navigation on every tool.

For adaptation: stack main columns around 64rem, use bottom navigation only when useful, move secondary controls into a sheet/dialog, and use safe-area padding. Keep the same route context when moving an inspector. Put toasts above bottom navigation. Avoid shrinking the desktop layout or hiding actions with no accessible alternative.

## States and interactions

| State | Visual and behavioral treatment |
|---|---|
| Default | Crisp outline; stable short shadow; readable action verb |
| Hover | Observed button lift −1/−1px and shadow growth 2→4px; apply only to fine-pointer hover |
| Pressed | Observed movement +2/+2px, shadow removed; retain border |
| Focus | Visible accent ring, distinct from hover and selection; do not clip it |
| Selected | Stable tinted fill plus pressed/current indication; no permanent hover transform |
| Disabled | Dim with readable label; native disabled where appropriate; no hover/press motion |
| Loading | Explain what is running, preserve layout, expose busy state; prevent duplicate submission |
| Drag over | Observed zone lift −3/−3px with larger hard shadow and stronger fill; show accepted types and choose-file alternative |
| Empty | State what will appear, with an appropriate next action |
| Error | Persistent local message with useful detail and recovery action; error semantics |
| Success/info | Brief nonblocking toast, state text, optional icon, polite live region |
| Warning | Specific caution near the decision; do not rely on yellow alone |

Observed motion durations: 90, 150, and 220ms; easing `cubic-bezier(.2,.8,.2,1)`. Avoid springy continuous motion and animated decoration near precision work. Reduced motion should remove transforms and unnecessary transitions. Prefer opacity/background changes for nonspatial feedback.

The observed command palette uses Ctrl/Cmd+K, filtering, arrow navigation, Enter, and Escape. Follow an established accessible combobox/listbox implementation in a real app, rather than a visual-only imitation. If using a simpler dialog with ordinary links (as in the starter), native Tab navigation is also available; do not add ARIA roles without their keyboard behavior.

Observed JSON validation included line/column detail and “Go to error.” Derive positions from the actual parser; never invent precision the backend does not provide. Copy/export were disabled on empty input, but invalid input could still have enabled actions: choose eligibility based on what the actual action does, rather than copying that behavior blindly.

Observed favorite feedback updates the control and count, with a bottom-centered dark toast and a category-colored hard shadow. Toasts used status/polite semantics and sat higher on mobile (about 80px vs 40px on desktop). Urgent errors belong near the task and may use alert semantics; background progress should not repeatedly interrupt. Destructive confirmation communicates scope, has Cancel, and moves focus safely. A toast should not steal keyboard focus.

## Reuse and acceptance

The bundled specimen demonstrates an original tool called **Paper Workshop**, with clearly labeled sample JSON. Its CSS has no framework, remote font, or network dependency. It is deliberately smaller than Jellykit and includes no copied branding. Use tokens and components selectively; don't ship the specimen as a replacement for the user's product.

Before accepting a project implementation, inspect representative page families and interactions, not only the homepage: navigation, a dense working screen, a form, an empty result, a failure, and a narrow viewport. Check dark text on every pastel and focus visibility on all surfaces. Verify keyboard and touch access, zoom, long localized strings, reduced motion, viewport height, dialog focus return, and no unintended horizontal page overflow. If applying only a visual theme, verify that existing actions still reach their original handlers.
