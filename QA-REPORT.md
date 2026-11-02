# Refined V10 validation

Validated on 2 November 2026 against the local static build in Chromium. Baseline: `c27369c38b4d0077f712f727160e01acf563365d`. Work remains on the existing `v10-prototype` branch; no production change is authorised.

## Content and design

- Collapsed cards render only the original title, anonymised client, one scope/result, two short supporting facts, the meaningful graphic and circular arrow. Summary paragraphs, focus lists, sector/index metadata, repeated evidence headings and visible action labels are removed.
- Preview copy decreases from 237 to 64 words (73%). This counts the old title/client/sector/summary/focus/evidence/notes/action copy against the new title/client/scope/two facts and AI process labels. It is a copy count, not a claim about comprehension or recruiter conversion.
- All original approved case frontmatter fields remain unchanged. New `preview` and `story` fields curate the presentation. Both original Flemish paragraphs—the organisation context and project summary—render verbatim once in the expanded case; their DOM text matches the baseline exactly.
- Each case has exactly The Challenge, My Contribution and The Outcome. Contributions use three short, unboxed action groups without bullet lists. Repeated deliverable/evidence sections are removed. Important deliverable facts are integrated into the actions/outcome.
- CSRD retains the Belgium-led 11-person team, 12-month workstream, 31 entities across 30+ countries and 100+ stakeholders. The ~200-page report passed external limited assurance. Standardised templates, entity guidance, traceability/evidence processes, ESRS mapping, governance/delivery routines and co-building with client local IT across all reporting datapoints remain.
- Banking retains ECB/NBB supervision, BCBS 239 / RDARR, team 7, 8 domains, approximately 8 months ongoing, 40 of ~300 issues, 80/20 prioritisation, 90 role users trained, governance councils/Jira/Collibra and monthly Data Board/Audit Committee KPIs. The ~€11M remains estimated combined annualised impact, simulated from time savings/avoided regulatory fines across those 40 prioritised issues. Approximately half are resolved. No realised-savings or sole-technical-fix claim is introduced.
- AI retains organisation size ~1,200, team 8/approximately 12 months, ten assessed/prioritised use cases, the 12-person cross-functional group, value/feasibility/risk/readiness matrix, strategy/TOM/EU AI Act governance/decision rights and Managing Director approval/funded 2-year roadmap. All four learning topics and the ongoing rollout to ~300 office-based employees remain. No use-case implementation or completed/personal training claim is introduced.
- The CSRD schematic has 31 reporting nodes without invented geography or actual reporting-line assertions. Banking shows 40 highlighted marks in an approximately 300-issue pool and 8 domain nodes. AI shows the verified strategy/governance/roadmap sequence. There are no dashboard mockups, named-country maps, client screenshots or fabricated artifacts.
- Rounded frames, circular arrows, type family/scale and existing palette are retained. Body copy remains 16px; text is reduced through editing and hierarchy, not smaller body text or numerous badges.
- Work/Core introductory paragraphs and repeated labels are removed. All six capability titles remain; descriptions cover the same scope more concisely. Hero, four keywords, photograph, header, broader experience, credentials/leadership, footer and CV are unchanged. Unrelated section markup matches the baseline exactly.

## Passed checks

- Astro + TypeScript: 16 files, zero errors/warnings/hints. Static build generates one page. The interaction script is byte-identical to the initial V10; JS remains ~4.8 kB, ~1.9 kB gzip. No project dependency or runtime service was added.
- Widths 320, 375, 430, 768, 1024, 1440 and 1920px: no overflow, clipped text/figures/story content, missing assets, failed HTTP assets or browser exceptions. Three primary indicators and at most two supporting facts per preview are enforced in schema and browser checks.
- Browser checks verify 31 network nodes, 300 issue marks/40 highlighted, 8 domain nodes and three AI stages. Graphics are count/process schematics, not real maps or operational issue inventories.
- Native whole-card button, arrow, Enter/Space, visible focus, aria-expanded/controls, labelled regions and exclusion of hidden content from assistive/keyboard access pass. Exactly one case is open. No case navigation, URL change or popup occurs.
- Normal-motion switching retains the activated card within 0.5px on desktop/phone. Rapid toggles, user wheel interruption, live reduced-motion changes and mobile touch pass. Reduced motion opens/closes immediately.
- Axe WCAG 2 A/AA and WCAG 2.1 A/AA: zero violations at 1440px and 375px with a case expanded. Automated checks are not a full accessibility certification.
- Home/Work/Credentials scrollspy, native anchors, sticky-header clearance, navigation and both CV links pass. The public/build/downloaded CV remains the same one-page final asset, with unchanged signature and metadata. No CV content was rewritten.
- Print output retains all three concise stories, necessary financial qualifiers, original AI copy and remaining sections. It is separate from the unchanged downloadable CV.
- Confidentiality audit covered 42 source/build/asset files, including PDF text/metadata, without known client identity or internal-contact matches. Anonymised labels, noindex, robots policy and Vercel headers remain.
- Review captures under `review/v10/` are updated actual UI screenshots: full desktop/mobile, desktop card overview, mobile card, expanded desktop/mobile, banking story and AI story. Expanded captures use a viewport tall enough to paint all case content rather than clipping below the fold. They are outside public build assets.

## Scope and limits

The collapsed page measures 5102px at 1440px width and 8215px at 375px, versus 5730px/9842px in the initial V10. No timed recruiter study, Lighthouse benchmark or full accessibility certification is claimed. Temporary local browser tooling is outside the repository.

Only `v10-prototype` is updated. Do not merge or deploy to production before explicit approval. Live Vercel deployment/reachability cannot be confirmed from this environment; a branch push alone is not proof of deployment success. The existing branch preview can be reviewed through Vercel Deployments → v10-prototype → Visit.
