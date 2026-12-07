# Claude Instructions — Granite Marketing Website

## Project Context
This is the Granite Marketing agency website.
- For agency context and team info:
  READ ~/granite/CLAUDE.md
- For approved tech stack and libraries:
  READ ~/granite/knowledge/tech-conventions.md

## Stack
Next.js 16 (App Router), Tailwind CSS 4.0, GSAP + Lenis smooth scroll, Sanity CMS, Cal.com embed, Radix UI primitives.

## Project Knowledge
- `docs/solutions/` — documented solutions to past problems (bugs, best practices, workflow patterns), organized by category with YAML frontmatter (`module`, `tags`, `problem_type`). Relevant when implementing or debugging in documented areas.
- `CONCEPTS.md` — shared domain vocabulary (entities, named processes, status concepts). Relevant when orienting to the codebase or discussing domain concepts.

<!-- granite-conventions:start -->
# granite-marketing

## About
Granite Marketing agency website — Next.js 16, Tailwind 4, Sanity CMS

## Conventions

This project follows the granite **nextjs** convention canon. Before editing
code in this repo, read the relevant canonical doc:

- Stack canon: `~/granite/knowledge/conventions/nextjs.md`
- Handbook (human-readable): `~/granite/knowledge/conventions/handbook.md`

- Client context: `~/granite/clients/granite/CLAUDE.md`


Inline exception markers (when a convention legitimately doesn't apply):

```ts
// granite-convention-exception: <convention-name>
// reason: <one-line justification>
```

(Use `#` for Python/Ruby/shell; `<!-- ... -->` for HTML/Vue templates.)

## Project-specific overrides

<!-- granite-conventions: per-project exception block. Add convention names
     and the rationale here when an entire convention should be relaxed
     project-wide. The audit tier reads this section. -->

_No project-wide overrides yet._
<!-- granite-conventions:end -->


## Working rules
- **Wise compliance footer is fixed.** The bottom bar in `components/footer.tsx` (the exact "(c) {year} Granite Marketing. All rights reserved." line, the Visa and Mastercard logos, and the five links in `complianceLinks` in `components/data.ts`) is required for the Wise bank account. In any redesign or refactor, keep wording, logos and all five links verbatim. Policy pages keep their compliance contact details.
- **No public contact details elsewhere.** Do not add an email address or the Brick Lane address outside the policy pages. CTAs point to `/contact`.
- **Case studies are anonymous.** Use the industry labels: Syntech = "Energy Company" (never name them or hint at Sightline), RacketPro = "Sports Coaching Platform", Autopilot = "Robotics Company", Sightline = "Granite Product". Never name white-label partners (Pulp Sense, Studio Circa). Results are real numbers (pull volumes from the client database; Stephen supplies user and uptime figures); words like "24/7" or "Weekly" are fine. Show 3 to 4 results, strongest first. Lead generation is not featured; the featured capabilities are CRM and marketing automation and market intelligence. Draft first for Stephen's review.
- **Slider spacing goes on the slides** (`pl-*` plus a negative container margin), never flex `gap`: Embla loop drops container gaps at the seam.
- **Brand mark.** The logo is the "route G": one right-angle stroke ending at a cyan node (`RouteGlyph` in `components/brand-mark.tsx` is the geometry source of truth). Wordmark is lowercase "granite" in Geist Sans semibold. The OG image is glyph plus "granite" with no slogan (`public/images/og-image.png`, set in `lib/seo/config.ts`). Nav shows glyph only on mobile. The brand palette is not locked; keep the current Relay cyan. Design sources: `~/granite/internal/granite-marketing/brand/` (`logo-directions.html`, `og-image-source.html`).
- **Design direction is Relay** (blue-slate `#0c131b` ground, cyan accent, mono labels, workflow-diagram hero, Geist Sans and Mono), chosen over the Quarry and Foundry comps. Tokens are the `relay-*` colours in `app/globals.css`; booking is the Cal.com popup via `CalButton`.
