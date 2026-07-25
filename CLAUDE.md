# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm start          # dev server at localhost:3000
npm run build      # production build
npm run deploy     # build + push to gh-pages (writes CNAME for manthanbhatt.com automatically)
npm test           # run tests (no test files currently exist)
```

## Architecture

**Stack:** React 18, React Router 6, Create React App (`react-scripts`). No CSS framework — plain CSS with CSS custom properties. No TypeScript.

**Styling system** lives entirely in `src/index.css`:
- CSS variables in `:root`: `--color-primary` (#c8b398 tan), `--color-black/white/dark/light`, RGB variants for alpha, `--transition`, container widths, `--font`
- Base font-size is `10px` on `html`, so all `rem` values are effectively `px/10` (e.g. `1.8rem = 18px`)
- Each page has a co-located `.css` file; no scoping — class names are global

**Content is fully data-driven.** All editable content lives in two files:

- `src/assets/data/data.jsx` — exports: `languages`, `technologies`, `education`, `workExperience`, `certifications`, `projectCards`, `artworkCards`, `blogCards`. Images are imported here and referenced by variable.
- `src/assets/data/projectsData.jsx` — exports `projectDetails[]`: one object per project with `background`, `dnd`, `challenges`, `results` arrays of `{type, data}` blocks
- `src/assets/data/blogsData.jsx` — exports `blogsData[]`: blog post content as `{type, data}` block arrays

**Block renderer pattern** (used in `ProjectDetails.jsx` and `BlogPage.jsx`): content blocks are `{type: "text"|"heading"|"image"|"audio", data: "..."}`. Both pages implement this renderer independently — a shared component does not yet exist.

**Routing** (`App.jsx`): flat `<Routes>` with `<Navbar/>` and `<Socials/>` rendered outside as persistent shell. Dynamic routes use slugs matched against the data arrays (`projectDetails.find(p => p.slug === params.projectSlug)`).

**Scroll restoration**: `Projects.jsx` and `Blog.jsx` save scroll position to `sessionStorage` before navigating to a detail page, and restore it on back-navigation.

## Adding Content

**New project:** add a card object to `projectCards[]` in `data.jsx`, then add a full `projectDetails` object (with matching `slug`) to `projectsData.jsx`. Images go in `src/assets/projectImages/`.

**New blog post:** add a card to `blogCards[]` in `data.jsx`, then add the full post object to `blogsData.jsx`. Images go in `src/assets/blogImages/`.

**New artwork:** add an object to `artworkCards[]` in `data.jsx`. Images go in `src/assets/artworkImages/`.

## Deployment

`npm run deploy` runs the `predeploy` script (build), then writes `manthanbhatt.com` to `./build/CNAME`, then pushes `build/` to the `gh-pages` branch via the `gh-pages` package. The live site is at `https://manthanbhatt.com`.
