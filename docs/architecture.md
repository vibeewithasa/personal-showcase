# Current architecture

This document describes the code on the default branch, not a planned portfolio-template refactor.

## Entry and routing

- `src/main.tsx` mounts the React application.
- `src/App.tsx` provides `BrowserRouter`.
- `src/routes/PersonalShowcaseRoutes.tsx` currently registers only `/`, rendering `Home`. There is no registered `/contact` route.

## Home composition

`src/pages/Home.tsx` renders a fixed navigation header, an about section, three project cards, and a footer label.

- `NavBar.tsx` handles desktop links, social icons, and a mobile menu toggle.
- `AboutMeContent.tsx` renders the branding and photographer/filmmaker caption.
- `Project.tsx` renders an image and title, with an optional reversed desktop layout.
- `AnimatedSection.tsx` wraps content in Framer Motion viewport animations.

## Content and assets

The three project names and Cloudinary image URLs are currently written directly in `Home.tsx`. Branding and social URLs are in `AboutMeContent.tsx` and `NavBar.tsx`. Local assets live under `src/assets/`.

This is a static client-side React site: the current home page does not fetch project records from an API or content management system.

## Document head and icon

`index.html`, rather than a React component, owns the current document title (`CHRIZ ㋛`), page language (`en`) and remote favicon URL. It does not currently provide a `meta name="description"` tag. The favicon `link` declares `type="image/svg+xml"`, but its Cloudinary resource path ends in `.jpg` with image-format negotiation parameters; confirm the response format and declare a matching type if the asset is updated.

A rebrand or search-preview update needs to review this HTML alongside `NavBar.tsx`, `AboutMeContent.tsx` and `Home.tsx`; editing the visible React logo alone does not change the browser tab icon or title. This identifies source-code maintenance points, not verified live search or social-preview behavior.

## Direct links and static hosting

`App.tsx` wraps the application in `BrowserRouter`, which uses normal URL paths rather than hash fragments. The only route in `PersonalShowcaseRoutes.tsx` today is `/`, so direct access to `/contact` is unsupported at the React routing layer. If the app adds a real route, the static host must also be configured to serve the SPA entry document for that path; otherwise a page that works after client-side navigation may respond with a server-side 404 when opened directly or refreshed. This repository does not contain a verified production-host rewrite rule. Test hard refresh and private-window deep links on the selected host before announcing a route as available.

## Unmatched routes and fallback experience

`PersonalShowcaseRoutes.tsx` registers exactly `<Route path="/" element={<Home />} />` and no wildcard (`*`) route or not-found component. As a result, when the static host serves the SPA shell for an unmatched path (such as the existing `/contact` link), React Router has **no matching page element** to render. If the host does **not** rewrite that URL to the SPA, the failure instead happens at the HTTP layer. These are different failure modes; neither is a functioning Contact page.

Before publishing navigation updates, directly open `/contact` and a random unknown path in a clean browser, test refresh and history navigation, and inspect the resulting status and visible fallback. Introduce a reviewed Contact route or remove its links, plus a genuine not-found experience and verified host rewrite behavior, in a separate functional change. A successful Vite build does not establish that unmatched routes are usable.

## Validation

Use `npm run lint` for ESLint and `npm run build` for TypeScript plus Vite production compilation. The repository does not currently define a `test` script.

## Build and preview boundaries

`npm run build` executes `tsc -b && vite build`; a successful run produces a static bundle, not a deployed website. `npm run preview` serves the built bundle locally and is useful for detecting differences from the development server. Record the exact commit and build command when reviewing a release; verify the real hosting origin separately.

### Files served by the production preview

Vite writes the production site to `dist/`, with the HTML entry and bundled assets. Treat the directory as generated output. Make changes in the source files, run `npm run build` again and refresh `npm run preview`. Keep the entry and asset files from the same build when inspecting a prospective release. A built asset under `dist/assets/` and a file copied from `public/` have different provenance. For example, `public/vite.svg` is copied into the output but is not the favicon declared in `index.html`. If branding looks stale, identify the resource the browser actually requested before editing or removing any file.

## Animation ownership and defaults

The home page uses three distinct entrance paths: an outer Framer Motion header, CSS `animate-fadeIn` on the About and first project wrappers, and `AnimatedSection` for later projects. `AnimatedSection` supports `fade` and `fadeUp`, defaults to `fade` and a one-time viewport entrance; Home explicitly opts its later cards into repeated entrances. Review all three paths before introducing a shared animation policy.

## Local font packaging boundary

`src/index.css` declares the `kenygraffiti` family via a relative `./assets/fonts/Graffiti.ttf` URL. A production asset review should inspect the emitted font request and the CSS that actually uses the family. Declaring a font face does not by itself establish that visible elements select that font or that it can legally be redistributed.
