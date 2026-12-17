# Updating portfolio content

The current site stores its visible content in React components rather than a CMS or central JSON configuration.

## Project cards

Edit `src/pages/Home.tsx` to change the three existing `Project` elements. Each receives:

- `title`: visible uppercase project name and accessible label.
- `image`: image URL; use a publicly accessible asset and verify its usage rights.
- `reverse` (optional): swaps image and title order on medium and larger screens.

The cards are displayed in source order. The second and third are wrapped in `AnimatedSection` for viewport entrance effects. When adding a card, check the mobile and desktop layouts.

### Handling external project cover failures

`src/components/Project.tsx` renders a plain `<img src={image} alt={title}>` with `object-cover`; it does **not** currently supply an `onError` handler or replacement artwork. A missing, private, expired or blocked Cloudinary URL can leave a broken project cover even if the page itself builds successfully.

For each new cover, check the exact URL from a signed-out browser, inspect the image crop at mobile and desktop widths, and ensure the short project title also makes sense as the current alt text. If a distinct accessibility description or a broken-image fallback is required, treat that as a reviewed component change, not something the existing `image` prop handles automatically.

## Branding and links

- `src/components/AboutMeContent.tsx`: main logo image and profession caption.
- `src/components/NavBar.tsx`: navigation labels, header logo, and social profile links. **Desktop and mobile links are declared separately** in this component, including all three social profiles and the Home/Contact links. Update both sets together, check for broken or mismatched handles, and test both layouts. Editing just the first occurrence of an account URL leaves the other viewport pointing to the old account.
- `src/pages/Home.tsx`: footer label.

The navbar contains a Contact link to `/contact`, but `src/routes/PersonalShowcaseRoutes.tsx` currently defines only `/`. Do not advertise the Contact page as working until a route is implemented.

## Header logo and SPA navigation behavior

The header logo in `src/components/NavBar.tsx` is wrapped in a **plain `<a href="/">`**, while the textual Home and Contact controls use React Router `<Link>`. Clicking the logo therefore requests `/` as a **full document navigation**, rather than a client-side route transition. This usually reaches the home page, but it also discards the current in-memory state and re-downloads the document. It can behave differently from Home on a preview host mounted below the domain root, or in the presence of unsaved state in future routes.

When updating header branding or navigation, test the logo and Home text **separately** from the actual deployment origin: click each from a route, inspect whether a full request occurs and verify that the resulting URL is correct. The Contact destination remains **unimplemented**; do not use it to claim multi-page support. If maintaining SPA state or a subpath deployment is required, review the logo element and hosting paths as a distinct code change with browser tests, not merely an image replacement.

## Updating the browser tab and favicon

The browser tab is not configured in `AboutMeContent.tsx` or `NavBar.tsx`. For a branding update:

1. Open `index.html` and edit the document `<title>` separately from the visible `Home.tsx` footer and header branding.
2. Review the `<link rel="icon">` URL in `index.html`, which currently references a Cloudinary-hosted image. Verify the actual response's media type before setting the favicon `type` attribute; it currently claims SVG while the image resource is named `.jpg`.
3. Add or update a truthful search description only after the content owner has approved the copy. The current HTML has no `meta name="description"` entry.
4. Check the document's `lang="en"` against the final language of the public-facing copy; do not change the declaration without reviewing the page language.
5. Open the built site with `npm run preview` and check the tab title and icon in a private window. Browser checks are still required because a successful build does not validate remote favicon responses.

These steps are separate from changing a project image, and do not imply that metadata was updated automatically.

## Custom typography and reuse rights

`src/index.css` registers a local `@font-face` named `kenygraffiti`, sourced from `src/assets/fonts/Graffiti.ttf`, and `tailwind.config.js` exposes the corresponding `font-kenygraffiti` utility. These are two separate maintenance points: changing the asset file path or family name in only one place can break the intended typography without causing a TypeScript error. Check the built page in a browser with the font loaded and with the request blocked to confirm readable fallback text.

**Do not assume the font file may be redistributed** merely because the repository's source code has an MIT license. Before publishing a reusable template or distributing bundled assets, verify the font's actual license and replace it with a properly licensed alternative when necessary. This also applies to the remotely hosted photography and branding; do not copy those assets into new templates by default.

## Review before publishing

1. Verify each new image URL loads and its subject matches the title.
2. Check image crops on narrow and wide screens.
3. Verify external links and accessible image descriptions.
4. Run `npm run lint` and `npm run build`.
5. Preview the production build with `npm run preview`. In the Network panel, check which file supplies the favicon and whether each changed project cover was loaded from Cloudinary. Review HTTP failures with the page open, since these remote resources are outside the local build.

Do not commit private contact information or assets without permission to publish them.

## Cover composition and cropping

`Project.tsx` uses `object-cover`, a fixed `h-80` image on small screens and `md:h-full` on wider layouts. Approve each replacement cover at narrow and wide widths, especially images with subjects near the frame edges. Keep the original approved source available so a crop can be corrected without recompressing a downloaded derivative.

## Coordinating the two logo assets

The navbar and About section reference separate Cloudinary image URLs; the document favicon uses the navbar image URL. Treat these as three publication surfaces when replacing brand artwork. Confirm that the compact header asset remains identifiable at its displayed size and that the larger About asset has the intended proportions, without assuming either source file can replace the other unchanged.

## Reordering projects

The first Project in `Home.tsx` uses the CSS entrance animation, while the later two use `AnimatedSection` and the second also sets `reverse`. When changing portfolio order, review the wrappers, section IDs and alternating layout together rather than moving only titles. Verify that the intended project name still matches each cover.

## Record publication rights with each asset

When replacing a project cover, logo or font, record its owner or source, the approved use and the exact file or public URL in the project's asset records. For commissioned photography, record the approved credit and whether reuse outside the portfolio is covered. Keep the record with the approved original so a later crop, rebrand or template release can be traced to the same permission.
