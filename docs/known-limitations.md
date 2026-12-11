# Known limitations on the default branch

This list is based on current source inspection; it is not a report of completed browser testing.

## Contact route

`NavBar.tsx` links to `/contact` in both desktop and mobile navigation, while `PersonalShowcaseRoutes.tsx` only registers `/`. A Contact page should be implemented or its links removed in a separately reviewed feature change.

## Closed mobile menu may remain in keyboard navigation

`NavBar.tsx` keeps the full-screen mobile panel mounted even when `isOpen` is false, hiding it with `scale-0`, `opacity-0` and `pointer-events-none`. Those CSS properties do **not** remove its links from keyboard tab order. The panel has no `hidden`, `inert` or conditional unmount, so Home, Contact and social links may still receive focus while visually closed. Confirm with keyboard and assistive-technology checks before choosing an appropriate focus-management fix; this note is based on source inspection, not a completed browser test.

## Icon-only social links lack explicit names

`NavBar.tsx` displays Facebook, Instagram and YouTube as **icon-only anchors** in two independent desktop/mobile groups. Neither group supplies explicit visible text or `aria-label` for the destination. A screen reader may therefore announce unnamed links, regardless of whether the URL is valid. This is a **source inspection risk, not a completed assistive-technology test**. Before release, inspect the accessible name and navigation order in both layouts; implement meaningful destination-specific labels in a separately reviewed component change and confirm actual screen-reader behavior. See `docs/manual-qa.md` for the test sequence.

## Mobile menu Escape and focus management

The mobile checkbox in `NavBar.tsx` toggles `isOpen` through `onChange`, and the Home/Contact links close the panel on click. The component currently does **not** register an Escape-key handler to dismiss the open overlay or restore focus to the menu toggle. Combined with the hidden-link focus issue above, this makes keyboard navigation worth checking before production release. Test Escape, the focused element after closure, and the return to page content with a keyboard and screen reader; implement the fix in a separately reviewed UI change.

## Mobile menu and browser Back/Forward

`NavBar.tsx` receives the current route through `useLocation()`, but the mobile overlay's `isOpen` state changes only when its checkbox is toggled or the on-page Home/Contact links are clicked. Browser **Back/Forward** or other programmatic history changes do **not** explicitly close the overlay. That means an overlay opened on one route may stay open over another route until the user dismisses it, independently of the already documented missing `/contact` page. Test history changes with the overlay expanded, verify the updated URL and visible navigation, and check focus restoration with a keyboard. Implement route-aware dismissal only after reviewing intended behavior and accessibility. The source risk is documented; **no browser run has confirmed it**. See the matching scenario in `docs/manual-qa.md`.

## Project cards

`Project.tsx` gives each card `role="button"`, `tabIndex={0}`, and a pointer cursor, but supplies neither an `onClick` handler nor keyboard activation. Cards therefore suggest an action without implementing one. Decide whether cards should navigate to project details or instead be presented as non-interactive content.

## Document landmarks and heading hierarchy

The home route in `Home.tsx` wraps `NavBar` in a `motion.header` element, while `NavBar.tsx` itself renders another `<header>` landmark. The outer header therefore contains a nested header, and the page's visible project names are `<h3>` elements without an `<h1>` or `<h2>` elsewhere in the current home content. This creates a semantic structure to review for screen-reader navigation and meaningful page hierarchy. Choose a single intended banner landmark and real heading levels in a separate UI change; a visual inspection alone is not enough to validate the result.

## Animation preferences

`AnimatedSection.tsx` uses Framer Motion viewport animations and does not explicitly handle reduced-motion preferences. **The gap is not limited to that component:** `Home.tsx` also animates its fixed header on first render with Framer Motion (`y: -30` to `0`, 0.7 s) and assigns `opacity-0 animate-fadeIn` to About and the first project cover. `src/index.css` supplies the separate `fadeIn` keyframes. Neither path demonstrates an explicit reduced-motion alternative in its own source.

With the operating system set to `prefers-reduced-motion: reduce`, test first paint, the header, About, the first project and scroll-triggered project sections in a clean browser. Ensure headings and links **remain visible** if animations are disabled, interrupted or the preference changes after page load. Review an accessible no-motion baseline for all three animation systems (Framer viewport, Framer header and CSS fade) before implementing a fix. These are source-backed risks, **not** results of a completed browser accessibility audit.

## Content management

Project metadata and remote image URLs are hard-coded in `Home.tsx`. Updates require a code change and rebuild. A future data-driven approach could improve maintenance, but is not implemented on this branch.

## Verification boundary

The current `package.json` exposes `lint` and `build` scripts but no test script. These notes do not imply that either command or a browser audit has been run as part of this documentation update.

## Logo alternative text is generic

Both `AboutMeContent.tsx` and the header image in `NavBar.tsx` use `alt="Logo"`. The linked header image does not identify the destination or brand by name. Review the intended accessible text for each separate image with the content owner; a decorative image and a standalone home link have different naming requirements. This finding is from source inspection only.

## JavaScript-disabled visit

`index.html` contains an empty `#root` mount node and no `noscript` message. If scripting is disabled or the application bundle fails to load, there is no authored static portfolio content in that shell. Check this failure mode separately from remote image failures; any static fallback should be reviewed as a functional change.

## No independent project-detail URLs

The three Project instances are rendered directly by Home and no project-detail routes are registered. A project title or its image URL is not an independent portfolio page. Until reviewed routes exist, avoid advertising deep links to individual projects or assuming that selecting a card opens a gallery.

## Social link previews

The HTML entry defines a title and favicon. It has no Open Graph or Twitter card tags, so share services can choose their own preview image or text. If a release depends on a specific preview, inspect how the final public URL appears in the intended service and record the result alongside the release evidence.
