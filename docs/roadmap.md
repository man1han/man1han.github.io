# Portfolio Redesign Roadmap

## Context
Manthan's portfolio needs to evolve from a recruiter-targeted software dev site into a long-term personal identity — code, design/art, and writing at equal weight. No new project content is ready yet, so the plan front-loads infrastructure and visual identity work that doesn't depend on content, and defers project-heavy sections until work is ready to show.

Three.js integration is a stated goal and drives the technical foundation order.

---

## Priority Order

### ~~1. Vite Migration (1–2 days) — Technical Foundation~~ ✅
**Why first:** CRA (`react-scripts`) is deprecated. Vite is the prerequisite for reliable Three.js / React Three Fiber integration, significantly faster dev server, and all subsequent work happens in a better environment.  
**What:** Swap `react-scripts` for Vite, update config files, verify all routes and assets still work.  
**Blocks:** Everything below.

---

### 2. Design Identity System (2–3 days) — Visual Foundation
**Why second:** All new sections and components will use this system. Doing it after Vite means one clean pass, not retroactive restyling.  
**What:**
- New accent color (shift from warm tan toward a cooler, more expressive tone — desaturated amber or electric slate)
- Add a display/editorial second typeface for headings alongside Poppins body
- Define 2–3 new CSS variable groups for the extended palette
- Subtle background texture for hero (dot grid or Blueprint-style) as a reusable CSS/SVG pattern
- Update global `index.css` variables and typography scale

**Blocks:** Landing page, About, and all future sections inherit from this.

---

### 3. Landing Page + Three.js Hero (3–5 days) — Biggest Impact
**Why third:** Depends on Vite (R3F works best with Vite) and the new design system (so the scene matches the palette). This is the highest-impact change that requires zero project content — it's pure engineering/design expression.  
**What:**
- Install React Three Fiber + Drei
- Replace static hero with an ambient 3D scene (options: floating geometry, particle field, shader-driven background, or an interactive 3D version of the "MB" logo — pick one that feels like you)
- Add a typed/animated dual-role tagline that cycles through identities
- Add a primary CTA button and a scroll indicator

**Blocks:** Nothing downstream, but sets the tone for the rest of the redesign.

---

### 4. About Page Redesign (1–2 days) — Identity Reorder
**Why fourth:** Needs the new design system. Doesn't depend on project content. This is where the "identity" mission is executed.  
**What:**
- Reorder Skills to lead with what you actually care about (C#/C++ and Unity/Blender/game tools before Python/Java)
- Add a short "What I'm about" section above the skills grid — not a bio, more of a manifesto: code + art + writing as one thing
- Surface artwork and blog links from this page (cross-link the three pillars)
- Remove or deprioritize certifications that signal "enterprise software" (AWS certs lead with wrong message for a creative technologist identity)

**Blocks:** Nothing.

---

### 5. Project Section Cleanup (1 day) — Honest Curation
**Why fifth:** Before building the game dev showcase shell, clean house so the foundation is solid. This is a content pass, not a code change.  
**What:**
- Reframe incomplete projects: add an "Exploration" or "Prototype" tag where appropriate; remove claimed metrics that don't exist
- Add a category tag filter ("All / Game Dev / AI / Web") — the filter UI costs ~half a day and makes the page immediately recruiter-usable without adding content
- Deprioritize or archive projects that don't represent where you're going

**Blocks:** Game dev showcase section depends on projects being in a clean state.

---

### 6. Blog Infrastructure + First Posts (2–3 days + ongoing) — Writing Pillar
**Why sixth:** Blog is one of the three identity pillars but has one post and no easy authoring path. Fix the infrastructure so writing is low-friction, then start publishing.  
**What:**
- Add MDX support (via Vite plugin) so blog posts are written in Markdown with optional component embeds — no more manually structured `blogsData.jsx` blocks
- Redesign the Blog listing page: larger card, pull quote or excerpt, reading time prominent
- Make the Blog nav item feel equal in weight to Projects (currently it reads as an afterthought)
- Write 2–3 posts (technical or personal — whatever you already have half-written)

**Blocks:** Nothing, but higher value after the design system is in place.

---

### 7. Artwork Page Refinement (1 day) — Art Pillar
**Why seventh:** The gallery is functional. This is a polish pass to make it feel intentional rather than a grid dump.  
**What:**
- Add keyboard/touch accessibility to artwork reveals (currently hover-only)
- Group artworks by medium or series with subtle section dividers
- Surface 1–2 featured artworks on the Landing page or About page to cross-link the pillars
- Add `<figcaption>` as a default-visible element (title + medium) instead of hover-only

**Blocks:** Nothing.

---

### 8. Game Dev Showcase Section Shell (2 days — fill later)
**Why eighth:** Build the container now so dropping in content later is a matter of adding data, not building new pages.  
**What:**
- New route `/gamedev` or new section within Projects with its own layout
- Template: full-width `<video autoplay muted loop>` hero, technical breakdown below using the existing BlockRenderer (after extracting it to a shared component — see Priority 9)
- For interactive demos: `<iframe>` container that accepts Unity WebGL or a Three.js sketch
- Data structure: add `gamedev` array to `data.jsx` matching the template
- Leave it empty or "Coming Soon" — the structure is ready for when you have work

**Blocks:** Needs project cleanup (Priority 5) done first.

---

### 9. Code Hygiene + Performance + A11y (1–2 days) — Polish
**Why last:** Doesn't unblock anything, but the site should be clean before it becomes your permanent identity.  
**What:**
- Extract shared `<BlockRenderer>` component from `ProjectDetails.jsx` and `BlogPage.jsx` (DRY fix)
- Delete dead code: `Featured.jsx`, `Carousel.jsx`, `FeaturedCard.jsx`
- Remove unused packages: `uuid`, `web-vitals`, `@testing-library/*`
- Add `loading="lazy"` to all `<img>` tags
- Add `aria-label` to all icon-only interactive elements (social links, back buttons)
- Add a skip-to-content link
- Convert high-traffic images to WebP

---

## Estimated Total
~15–25 days of focused work depending on Three.js complexity and how much blog content gets written.

## Verification (per priority)
1. **Vite:** `npm run dev` starts without errors, all routes load
2. **Design system:** visual audit across all pages for consistency
3. **Three.js:** scene renders, no performance regression (target 60fps, Lighthouse ≥ 90)
4. **About:** peer review — does it communicate the right identity?
5. **Projects:** QA the tag filter, verify all project detail pages load
6. **Blog:** publish a post via MDX, verify it renders on site
7. **Artwork:** test hover reveals on keyboard and mobile touch
8. **Showcase shell:** smoke test with a placeholder video
9. **A11y:** run Lighthouse and axe-core audit
