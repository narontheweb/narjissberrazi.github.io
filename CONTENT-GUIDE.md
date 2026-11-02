# Update the refined V10 prototype

Work on the existing `v10-prototype` branch. Do not change production without owner approval. This refinement reduces preview/story repetition while preserving verified facts, scope distinctions and the original Flemish introduction. Keep JSON punctuation and Markdown `---` markers intact.

## Content and page order

`src/data/profile.json` retains the hero, four expertise keywords, six capability titles, credentials, languages, leadership and contact data. Capability descriptions are shorter versions of the same scope; do not imply engineering ownership. Stored Work/Core introduction fields remain for reference but are not rendered.

Page order stays hero/keywords, Selected Work, Core Expertise, broader experience, credentials and contact/footer. The photograph, palette, type family, body size, remaining sections and CV are unchanged. Do not restore redundant introductory copy, focus-area lists or numerous badges to reduce whitespace.

## Card previews

The three case files retain all original approved frontmatter fields for provenance. Their new presentation fields drive the current UI:

- `preview.value`, `preview.label`: one prominent result or scope indicator.
- `preview.facts`: at most two short supporting facts, enforced by the schema.
- `title`, `clientLabel`: the original title and anonymised organisation.

Only these appear with the graphic and circular arrow. No long summary, sector/index metadata, evidence heading or focus list belongs in the collapsed preview. The button's action label remains available to assistive technology without adding visible text.

`ProjectVisual.astro` illustrates verified facts: 31 reporting-entity nodes; 40 highlighted issues in an approximately 300-issue pool with 8 domain nodes; and strategy → governance → a 2-year roadmap. Positions are conceptual, not geography or actual reporting lines. Do not add named countries, real-system screens, invented relationships or client deliverable replicas. If a validated count changes, update its graphic and count checks together.

## Three-part stories

`CaseExpansion.astro` renders exactly The Challenge, My Contribution and The Outcome:

- `story.challenge`: one concise paragraph. If absent, the original `context` is used verbatim.
- `story.preserveIntroduction`: true for AI, displaying its original `summary` verbatim in My Contribution. Both original Flemish paragraphs must remain unchanged wherever displayed.
- `story.actions`: at most three short title/description groups, rendered as an unboxed definition list rather than a long bullet list.
- `story.outcome`: value, label, optional explanatory note and optional secondary lead/detail. Keep essential qualifiers immediately alongside the metric.

Original summary/context/challenge/contribution/evidence/deliverable fields are retained, not all displayed again. Avoid repeating preview facts in the story unless required for accuracy or the protected introduction. Necessary examples are the 40-issue scope beside the banking estimate and the verbatim AI introduction.

Maintain these boundaries:

- **CSRD:** 11-person team led in Belgium, 12-month workstream, 31 entities/30+ countries and 100+ stakeholders. The ~200-page report passed external limited assurance. The application was co-built with client local IT, linking ESRS requirements to reporting across all datapoints. Templates, entity guidance, evidence processes, ownership and reporting routines remain part of the contribution.
- **Banking:** ECB/NBB and BCBS 239 / RDARR context; core team 7, 8 domains and approximately 8 months ongoing. Forty of ~300 issues prioritised using 80/20 and impact sizing. The ~€11M is an estimated combined annualised impact across those 40 issues, simulated from time savings/avoided fines, not realised savings. Approximately half are resolved. Preserve 90 users trained, roles, governance councils, Jira/Collibra and monthly Data Board/Audit Committee KPIs.
- **AI:** approximately 1,200 employees, engagement team 8 over approximately 12 months. Ten use cases assessed/prioritised on value, feasibility, risk and readiness; 12-person cross-functional group chaired/facilitated. Strategy/TOM/EU AI Act governance and a 2-year roadmap approved by the Managing Director with funding secured. Learning has four parts—fundamentals, fluency, Microsoft Copilot, Copilot Studio—and is rolling out to approximately 300 office-based employees. Do not claim implementation of all ten use cases or completed/personal training of all employees.

## Interaction and presentation

The same whole-card native button, circular arrow, aria-expanded/controls and labelled inline region are retained. Enter/Space and touch work; opening one card closes the previous one. Expanded narrative is a sibling of the clickable overview. Do not add project pages, new windows or modal case views.

`src/styles/prototype.css` retains the rounded frames, typography and paper/stone/white/blue/navy tokens. Body text remains 16px. Use whitespace, short action groups and selective emphasis; do not solve density by shrinking body copy. Keep reading-position preservation, user-scroll interruption and immediate reduced-motion behavior.

## CV and confidentiality

`public/cv/Narjiss_Berrazi_CV.pdf` remains the one public CV asset. Navigation and hero use the same path. It is unchanged from the final supplied PDF, SHA-256 `ff314ef79c5e1973b2f7ad571ef2cabef7c59cae3a3eef8f0bd0d03a0fa8c050`. Do not reconstruct or rewrite the CV. Original source documents stay outside the repository.

Keep approved generic client labels and the factual footer confidentiality line. No actual client identities, internal screenshots, fabricated deliverables or claims of published example assets belong in public content. Retained legacy visual slots do not render in the new story template. Noindex reduces indexing; it does not make a URL private.

## Review

Run `npm run check` and `npm run build`. Check preview limits, graphic counts, the three story headings, verbatim AI text, numerical/scope coverage, financial qualifiers, keyboard/touch, motion preferences, scrollspy and both CV links. Compare original case fields and unrelated sections to the initial V10 commit. Refresh desktop/mobile and expanded screenshots under `review/v10/`, outside public build assets. Do not deploy production.
