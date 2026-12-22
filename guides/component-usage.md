# Component usage

When to use each shared website component, and the rules every page follows. The [live styleguide](https://aeroengine.org/styleguide) shows every component in its real states in both themes, so check it before building a new screen.

## Components

- **Dropdown** for every select and menu that picks one option. It renders the hidden select, the button, and the listbox, and `dropdown.js` wires keyboard and outside-click behavior. Never hand-roll a select menu.
- **DropZone** for every file input. It renders the drop area, the hidden input, and the attached-file row, and `dropzone.js` wires drag and drop. Never hand-roll the markup or the wiring.
- **Modal** for every dialog. It owns the backdrop, the labelled panel, the error slot, and the footer actions. Open and close it through the `data-modal` hooks and `window.Aero.wireModal`.
- **EmptyState** for every empty and failed section, with an icon, a title, a caption, and optional actions. A section with no content and a section that failed look different on purpose.
- **StatCard** for every figure a page shows. Put figures in a `stat-cards` strip or, on detail pages, in a `fact-grid`.
- **CardStats** for the icon-plus-number metadata line on cards. The page script fills `[data-card-stat-value]` and `[data-card-stat-icon]`.
- **VoteControl** for the one-vote-per-account control on games and marketplace items. Never rebuild it per page.
- **ModelPreview** for item previews and avatar views, with its item, reference, and viewer modes.
- **ImageCropper** for cover art. Open it through `window.Aero.crop.pick`, which returns the cropped bytes at the target ratio.
- **MarketplaceItemControls** for the published-item manage panel. It stays behind the marketplace guard.
- **SectionRail** for section navigation inside a shell area.

## Layout classes

Compose pages from the shared classes instead of new CSS. `page-section`, `page-body`, and `page-feed` frame a page. `card`, `stack`, `field-row`, `label-row`, and `toolbar-row` lay out content. Detail pages use the Phase 1 vocabulary: `detail-shell`, `detail-media`, `media-frame` with `ratio-16x9` or `ratio-square`, `media-thumbs`, `detail-title-row`, and `fact-grid`. Lists use `list-card`, `list-row`, `rows-list`, and `popup-list`. Tabs use `subtabs segmented` with `role="tablist"` and `aria-selected`. Skeletons use the `shimmer` and `skeleton-*` classes so loading geometry matches the real layout.

## Tokens

Colors, spacing, and radii come from `tokens.css` custom properties. Never write a hex, rgb, or hsl literal in a stylesheet; use a token or a `color-mix` recipe over one. The theme is `data-theme` on the root, accents are `data-accent`, and motion is `data-motion`. Scoped CSS bundles are build outputs, so rule changes go into the source stylesheets in `Cloud/Aero.Shared/wwwroot`, never into `Aero.Web.styles.css` or `Aero.Shared.bundle.scp.css`.

## Accessibility floors

- WCAG 2.2 AA contrast for every text pair. The approved pairs are foreground on background at 19.0, muted foreground at 7.7, caption at 10.8, link at 8.1, white on accent at 4.6, and white on danger at 3.9 for large text and non-text only. Never white on warn or success.
- An explicit focus ring on every interactive element. `button`, `.btn`, `.icon-btn`, and `.nav-item` get a 2px accent outline at a 2px offset on `:focus-visible`. Tab through every page and confirm the ring is visible.
- Semantic markup. A control is a button, a link is an anchor, tab groups carry `role="tablist"` with `aria-selected`, and dialogs carry `role="dialog"` with `aria-modal`.
- Keyboard operation for tabs, dropdowns, preview controls, and dialogs. Dialogs close on Escape and keep focus inside while open.

## Reduced motion

Both layers stay on. The `data-motion="reduced"` switch in `tokens.css` clamps every animation and transition, and `prefers-reduced-motion: reduce` disables per-component animation. Every new animated rule needs its own `prefers-reduced-motion` guard.

## Touch targets

Buttons, icon buttons, and list rows get a 44px minimum at touch widths through the `var(--target-min)` token. Hover-revealed icon-only controls keep a 28px floor on desktop and reach 44px at touch widths.
