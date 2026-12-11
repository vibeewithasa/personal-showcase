# Manual browser QA

Run `npm install` and `npm run dev`, then open the local Vite URL printed in the terminal. These are review steps, not claims of completed automated testing.

## Layout and content

- At a narrow phone viewport, confirm the header, logo, and project cards fit without horizontal overflow.
- At a desktop viewport, confirm project image/title columns align and the second card reverses layout.
- Confirm the three project images load and the about caption and footer remain legible.
- Scroll down and back up to inspect the two viewport-triggered project animations.

## Navigation

- On desktop, verify Home returns to `/`.
- On mobile, open the menu, follow Home, and verify the menu closes.
- Verify the social links point to the intended profiles and open safely in a new tab.
- **Known issue to record, not silently pass:** Contact links target `/contact`, but no Contact route is registered on the default branch.

## Mobile overlay state after browser Back / Forward

`NavBar.tsx` reads `useLocation()` to style Home/Contact, but the mobile panel's `isOpen` state is changed **only** by its checkbox and the Home/Contact link `onClick` handlers. A URL change caused by browser **Back/Forward**, an external router navigation or a future programmatic redirect therefore does **not explicitly dismiss** an already open overlay. This is separate from the missing Contact route and from the resize behavior tested below.

- [ ] On a narrow viewport, open the mobile menu and navigate Back/Forward through known client-side history entries while it remains open. Observe the overlay, page content and selected navigation styling.
- [ ] Repeat after navigating via a link inside the menu (which explicitly closes it), and compare whether the outcome differs.
- [ ] Check whether screen-reader and keyboard focus remain within visible content or move to a page hidden by the overlay.
- [ ] Record reproduction details; implement route-change dismissal only as a separate reviewed UI fix with a regression test. **No browser check was executed for this documentation update.**

## Accessibility spot checks

- Use Tab and Shift+Tab to inspect focus visibility and logical order.
- Try Enter and Space on focused project cards; they have `role="button"` and `tabIndex={0}`, but currently lack activation handlers. Treat them as a known interaction gap.
- Inspect the mobile menu checkbox's accessible name.
- Review animation behavior with reduced-motion enabled at the OS/browser level; the current `AnimatedSection` implementation does not explicitly check that preference.

## Focus styling on project cards

`src/components/Project.tsx` sets `tabIndex={0}` and `role="button"` on each project card. Its visual transitions are **hover** and **active** driven (`group-hover:` and `group-active:`), with no explicit `focus-visible:` styling on the card. The local `src/index.css` also does not define a shared keyboard-focus outline. Browsers may provide their own default outline, but the result must be checked against the dark image/title surfaces; merely tabbing to a focusable card is not sufficient evidence that focus is visible.

- [ ] Starting from the top of the page, navigate to all three cards using Tab/Shift+Tab without a mouse and locate their visible focus indicator at mobile and desktop sizes.
- [ ] Check that image overlays and label color changes remain legible when the card is focused, not just hovered.
- [ ] Record the separate **known activation defect** (the cards present as buttons but have no activation handlers). Address action semantics and focus presentation together in a future reviewed component change, rather than adding focus decoration to an unusable control as a complete accessibility fix.

These are source-derived test cases; no browser or screen-reader test has been performed in this documentation update.

## CSS entrance animations with reduced motion

In addition to the Framer Motion `AnimatedSection`, `src/pages/Home.tsx` uses the `opacity-0 animate-fadeIn` utility on the About block and first project, while `src/index.css` defines a 0.7-second CSS `fadeIn` animation. `Home.tsx` also animates the outer header directly with Framer Motion. None of those three entrance paths explicitly checks `prefers-reduced-motion` in the current source.

- [ ] Enable reduced motion at the OS/browser level, reload, and inspect the About section, first project and header separately from the later project cards.
- [ ] Verify that content remains visible if animation support is disabled or styles are delayed, especially elements starting at `opacity-0`.
- [ ] Record the actual behavior before designing a motion-preference fix; `npm run build` cannot certify this accessibility requirement.

## Background scrolling with the full-screen mobile menu

`NavBar.tsx` renders the expanded mobile menu as a fixed full-viewport overlay using `h-[100dvh]` and `fixed inset-0`, but it does **not** toggle `overflow` on `body`, apply `inert` to the underlying page or implement focus containment. That means **neither background scroll prevention nor modal-style keyboard focus trapping is guaranteed by the component**. This is separate from the documented closed-menu keyboard navigation issue.

- [ ] Open the menu on a touch phone and attempt to scroll the page while dragging over the overlay and its edges; inspect whether the **underlying About/projects content moves**.
- [ ] With the overlay open, use Tab and Shift+Tab to try reaching links or project cards **behind** it; check where focus lands and whether a visible indicator remains on screen.
- [ ] Dismiss through a navigation link and the checkbox, then inspect whether the original scroll position and focus location are sensible.
- [ ] Record actual behavior on iOS Safari and Android Chrome where available; viewport CSS and source inspection alone are not proof of a bug or of an acceptable focus boundary.

Any desired modal behavior and body-scroll locking should be implemented as a reviewed UI change with corresponding interaction tests, not silently assumed to exist.

## Resize while the mobile menu is open

The full-screen overlay in `src/components/NavBar.tsx` is mounted for all viewport sizes and does not have a `md:hidden` class; its visibility is controlled by `isOpen`. The toggle is hidden at desktop width, but an already opened overlay may remain visible if the viewport is expanded from mobile to desktop without closing it first.

- [ ] Open the menu at a phone width, then resize the same page beyond the desktop breakpoint without reloading.
- [ ] Check whether the overlay obscures the desktop navigation and whether the user still has a reachable close control.
- [ ] Resize back to phone width and verify the menu state is understandable; repeat with browser zoom and device rotation where available.

This test follows from the current component classes and state; the behavior has not been confirmed in a browser during this documentation update.

## Logo accessibility and linked image name

The two brand images in `src/components/AboutMeContent.tsx` and `src/components/NavBar.tsx` both currently use the generic `alt="Logo"`. The navbar image is inside an `<a href="/">`, so that generic alternative text may also become the **accessible name of the Home link**. Neither location identifies the portfolio brand to someone listening to link or image names.

- [ ] Inspect the accessibility tree and a screen reader's links list for the logo link; check whether its announced destination is understandable without looking at the page.
- [ ] Confirm whether the large About image communicates the brand or merely decorates adjacent text. Use an accurate brand description if meaningful, or decorative alternative text only when equivalent information is already present in accessible text.
- [ ] If changing either image, test both the navbar's link name and the separate About image, rather than applying the same alt text automatically to both.

This is a **source-backed review finding**, not a completed assistive-technology test or a request to rename the brand without the owner's approval.

## Menu-toggle semantics and announced state

`NavBar.tsx` uses a **checkbox inside a styled `label.swap`** as the mobile menu toggle. The checkbox has `aria-label="Toggle menu"`, but the source does **not** expose `aria-expanded` or `aria-controls` for the overlay and does not update its accessible name to say `Abrir` or `Cerrar`. A screen reader may announce a checked/unchecked checkbox rather than an expanded/collapsed navigation menu, even though the SVG changes between hamburger and close icons.

- [ ] With the menu collapsed, focus the checkbox using keyboard and inspect its role, accessible name and state using a screen reader and accessibility tree.
- [ ] Activate with Space, confirm the menu appears and check whether its **expanded state** and close action are understandable without sight; repeat after closing it and after following Home.
- [ ] Repeat when resizing across the `md` breakpoint; verify the hidden control's state does not leave users stranded behind an overlay.

If the semantics are insufficient, implement and test an appropriate toggle/button relationship separately, preserving the visual design. This is a source-based observation, not an assistive-technology test already run.

## Social icon accessible-name regression

`src/components/NavBar.tsx` displays Facebook, Instagram and YouTube as icon-only anchors in desktop and mobile layouts. The current anchors do not have explicit `aria-label` text or a visible text label. Their decorative SVG icons may not supply a usable link name to assistive technology.

- [ ] Inspect the accessibility tree for each social link on desktop and when the mobile menu is open; confirm that its announced name identifies the destination, not just “link”.
- [ ] Check whether the menu toggle's `Toggle menu` label and keyboard state are clear with a screen reader.
- [ ] After closing the mobile menu, Tab through the page and verify the hidden panel's links are **not** reachable (see [known limitations](known-limitations.md#closed-mobile-menu-may-remain-in-keyboard-navigation)).
- [ ] When implementing a fix, retest both viewports and ensure each link still opens the intended account safely.

These are source-based risks awaiting manual verification, not claims of an accessibility test already passed.

## Search and link-preview metadata

The current root `index.html` contains a tab title and a remote favicon, but **does not define** a page description, Open Graph image/title, Twitter-card metadata or canonical URL. An image loading in the page does not prove that links shared in messaging apps will show the intended preview.

- [ ] For a public deployment, check the actual generated page source, response headers and resolved favicon URL.
- [ ] If social-preview metadata is added, use the confirmed public site URL and an image the project is permitted to display; validate the preview from an independent client/crawler.
- [ ] Do not report search or social previews as tested solely because the React page and `npm run build` work.

## Before release

Run `npm run lint` and `npm run build`, then serve the compiled output with `npm run preview`. Record any browser/device-specific failures before deployment.

## Project image loading under constrained networks

`Home.tsx` currently renders three remote Cloudinary project covers through `Project.tsx`, whose `<img>` element has **no explicit `loading`, `decoding`, `width` or `height` attributes**. The fixed visual height from Tailwind is not a guarantee about downloaded image size or network timing. A fast local preview cannot establish how the homepage behaves with slow mobile data, blocked external resources or delayed images.

- [ ] Open the built site in a clean browser profile with network throttling. Inspect all three image requests for transfer size and timing rather than assuming viewport-triggered card animations lazy-load images.
- [ ] Disable external image requests temporarily and verify project titles remain legible, keyboard traversal is usable and the page is not hidden indefinitely by animations.
- [ ] Record whether a cover causes visible layout movement while loading on mobile and desktop; check whether the existing CSS dimensions reserve adequate space.
- [ ] If performance measurements justify lazy loading, responsive sources or image dimensions, implement and measure them as a separately reviewed component change. Do not make claims about Largest Contentful Paint or layout-shift scores without actually measuring them.

## External asset and link regression checks

The project images in `src/pages/Home.tsx` and header logo in `src/components/NavBar.tsx` use externally hosted URLs. After editing these references:

- [ ] Open each image URL in a private browser window to check that it loads without a signed-in session.
- [ ] Confirm the image is not cropped unexpectedly at narrow and wide viewports.
- [ ] Confirm the asset owner permits its use; a successful HTTP response does not establish reuse rights.
- [ ] Follow each Facebook, Instagram and YouTube link from both desktop and mobile navigation; verify the destination account with the content owner.
- [ ] Check that the new-tab links retain `rel="noopener noreferrer"` when changing markup.

Record broken URLs and unauthorized assets as release blockers; do not substitute unrelated stock images just to make the page appear complete.

## Long project titles

- In a disposable local branch, temporarily substitute a longer title containing multiple words and another containing an uninterrupted token.
- Inspect the 320 px layout and desktop split card for wrapping, clipped text and image-column overlap. Repeat with enlarged browser text.
- Restore the original approved title before committing. Record any layout defect; this is a proposed regression test, not a completed run.

## Repeated project viewport entrances

The second and third cards pass `once={false}` to `AnimatedSection`, unlike its default of `true`. Scroll each card fully out of view, return slowly, then rapidly reverse scrolling while the entrance is in progress. Verify that the title and image recover to a legible visible state after motion finishes; repeat with keyboard navigation. Record any persistent invisibility rather than assuming the inline opacity fallback guarantees it.

## Project card touch and hover comparison

On a touch device, tap a card and then scroll away; compare the transient overlay and title treatment with desktop hover and pointer release. `Project.tsx` currently has visual active/hover styles but no actual project activation. Verify the base title remains readable when the transient state clears, and record the missing action independently of visual styling.

## Release evidence record

For each actual preview or deployment review, record the Git commit, target URL, browser and viewport, date, build/lint exit codes, and observed result for each critical check. Use `pass`, `fail`, or `not run` rather than assuming an unchecked item passed. Attach reproduction steps for failures and identify whether they occur in the local build, hosted site, or both.

## Fixed header at browser zoom

At 100%, 200% and 400% browser zoom, inspect the beginning of the About section and the first project. The fixed navigation and the About wrapper's `pt-24 md:pt-28` spacing should be reviewed together; verify the logo and caption remain reachable without hidden content. Record viewport dimensions and zoom if the header overlaps the page.

## Mixed cover aspect ratios

In a disposable local checkout, exercise a portrait and a landscape cover with the existing Project component. Check the mobile fixed-height image, desktop reversed second-card layout and title alignment. Restore approved artwork after the check. A visually acceptable crop in one layout is not evidence that the other layout preserves the subject.

## End-of-page reading order

Scroll from the third project to the bottom of the home page. Verify the CHRIZ footer label remains legible and that there is no accidental clipping or unreachable content at narrow viewport widths. In the accessibility tree, distinguish the visible footer label from a semantic contentinfo landmark; the current Home markup uses a div for that label.

## Direct links to home sections

Open `/#about` and `/#projects` directly in a fresh tab. After the page finishes rendering, check which section is visible and whether the fixed header covers its opening content. Repeat on a phone and on the hosted build before sharing either fragment. Compare direct load with appending the same fragment on an already rendered home page, since the target elements are created by React.

## Forced-color keyboard review

With a Windows contrast theme active, navigate through the header links, mobile menu toggle and project cards using Tab and Shift+Tab. Check where focus is drawn and whether it remains visible over images and dark backgrounds. Inspect the current-page indicator and mobile menu control as well as the links. Record the browser and theme so a visual regression can be reproduced.

## Short mobile viewports

Use a landscape phone or a short browser window while the layout still shows the mobile menu. Expand the panel and check whether the last social link and the close control remain reachable by touch and keyboard. Repeat with browser text enlarged. Capture the viewport dimensions, text setting and any clipped controls in the release notes.
