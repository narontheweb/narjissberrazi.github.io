# Narjiss Berrazi — Data & AI transformation portfolio

A one-page Astro + TypeScript portfolio for a Data & AI Transformation Specialist. The refined V10 keeps the large rounded cards, typography, palette and inline interaction while removing long preview copy. Each card has one scope indicator, two supporting facts and a project-specific graphic. Expanded stories use The Challenge, My Contribution and The Outcome. Verified facts and both original Flemish introduction paragraphs are preserved; hero, remaining sections, portrait and CV remain unchanged.

## Browser review and publication

Repository: `narontheweb/narjissberrazi.github.io`, connected to Vercel.

1. Open the portfolio project in [Vercel](https://vercel.com/dashboard).
2. Select `v10-prototype` in [Deployments](https://vercel.com/narontheweb/narjissberrazi-github-io/deployments) and click **Visit**. The actual preview website URL ends in `.vercel.app`; deployment reachability must be checked in Vercel when cloud network access is blocked.
3. Review the updated captures: [desktop cards](review/v10/desktop-work.png), [mobile card](review/v10/mobile-card.png), [expanded desktop](review/v10/desktop-expanded.png), [expanded mobile](review/v10/mobile-expanded.png), [banking story](review/v10/banking-expanded.png), [AI story](review/v10/ai-expanded.png), [full desktop](review/v10/desktop.png) and [full mobile](review/v10/mobile.png). Verify the three-section stories and original AI introductions, then test Enter/Space, touch and reduced motion.
4. Merge into production `main` only after owner review/approval. Vercel automatically builds production from `main`.
5. Use a new preview branch for substantial later changes. Routine edits are explained in `CONTENT-GUIDE.md`.

A new Vercel project uses Astro, repository root, `npm run build` and output `dist`. The `.github.io` repository name does not require GitHub Pages hosting. No paid infrastructure, database, backend, authentication service or API key is needed.

## Optional local workflow

Use Node.js 22.12+ or 24 LTS:

```sh
npm ci
npm run assets
npm run check
npm run build
npm run dev
```

Development defaults to port 4321; `npm run preview` serves the static build. Check the actual ready message if a requested port is already occupied. In Codex cloud, set `ASTRO_TELEMETRY_DISABLED=1` before Astro commands and use `npm ci --cache /workspace/.npm` to avoid restricted home-directory writes. Use the existing isolated checkout; do not create a worktree unless requested.

## Content architecture

- `src/data/profile.json`: unchanged hero, four keywords, capability titles and credentials; capability descriptions are shorter without changing their scope.
- `src/content/cases/*.md`: original approved fields retained, with concise `preview` and `story` fields. The original AI summary/context render verbatim in the expanded story.
- `src/content/experience/*.md`: three static supporting engagements with concise descriptions.
- `src/content/focus/assignment.md`: retained as hidden source data; the page does not import or render a focus section.
- `src/components/ProjectCard.astro`: whole-card native button and a title/client/scope/two-fact preview without summaries or focus lists.
- `src/components/ProjectVisual.astro`: a 31-entity coordination network, 40-of-~300 prioritisation/8-domain schematic and strategy → governance → roadmap flow. Positions are not geography or actual reporting relationships.
- `src/components/CaseExpansion.astro`: three concise story sections with short action groups and qualified outcomes; no repeated deliverable list.
- `src/styles/prototype.css`: scoped hero, card and compact-expertise styles using existing colour tokens.
- `src/scripts/portfolio.ts`: single-open accordion, reading-position preservation, user-scroll interruption, short reveals, scrollspy and optional image preview.
- `public/cv/Narjiss_Berrazi_CV.pdf`: the only public CV asset, byte-for-byte identical to the supplied final `NarjissBerrazi_CV.pdf` for V8. Navigation and hero download the same PDF.
- `QA-REPORT.md`: observed checks and deployment limits.

## Interaction and layout

Each card's complete overview is one native button, without nested controls. Clicking the title, composition or circular arrow expands the original details below it on the same page. Enter and Space work natively; aria-expanded/controls, labelled regions and visible focus remain. Opening another card closes the previous one. No project route, new tab or case modal is created.

The activated card retains focus and reading position during the existing 240ms reflow. Direct scrolling interrupts it; reduced motion is immediate. Main body copy stays 16px. Preview copy decreases from 237 to 64 words across the three cards. The report/assurance outcome, qualified annualised impact and ongoing AI learning rollout appear in the expanded stories rather than being stacked onto previews.

The order remains hero/expertise keywords, Selected Work, Core Expertise, Broader Data & Analytics Experience, Education, Skills & Credentials, contact/footer. Mobile previews stack heading, graphic and two facts. Redundant Work/Core introductions and repeated labels are removed. The header, broader experience, credentials, leadership and footer are unchanged. Graphics illustrate verified scope/process; they are not maps, dashboards or client deliverable reproductions.

## Privacy and confidentiality

Use approved generic organisation labels only. KPMG is the employer. CSRD assurance is described accurately as external limited assurance; the application is credited as co-built with the client's local IT team. The bank impact is an annualised simulation for the 40 prioritised issues. Do not publish client identities, internal documents, original dashboards, individual stakeholders or procurement details.

Noindex meta, disallow-all robots.txt and Vercel X-Robots-Tag reduce indexing; they do not make the URL private. No analytics, advertising trackers, fingerprinting, session replay or live AI model is installed. Internal source documents and older CV assets are not included in the build. The review screenshots are captures of this website, stored outside public build assets.

## CV source clarification

V9 references a final Word CV, but that file was not attached. The earlier V7 Word file predates the supplied final V8 PDF and is not used to roll back newer facts. V9 keeps the final V8 PDF unchanged and preserves its wording for the co-built CSRD reporting application. Verification against a newer final Word source remains outstanding. The Belgian-based team clarification comes explicitly from the V9 brief.
