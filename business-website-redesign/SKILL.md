---
name: business-website-redesign
description: Use when asked to redesign, refresh, modernize, audit, or improve an existing business website or web app — its look, copy, UX, conversion, accessibility, SEO, performance, or broken features — while keeping the current codebase, stack, and working functionality instead of rebuilding from scratch.
argument-hint: "[optional focus, e.g. 'homepage and checkout' or 'make it feel premium']"
---

# Business Website Redesign

Improve an existing business website in place. The output is a measurably better site built on the code that already exists — not a new app, a plan only, or a mockup.

**Core principle:** the smallest change that fixes the real problem. Every edit must trace back to an audit finding. A rebuild is never the default; it is a separate decision the user approves with evidence.

## Operating principles

- Audit before you change anything. No edits until findings are written down and scope is confirmed.
- Keep the stack, framework, routing, data layer, auth, integrations, and analytics. Work with the codebase's conventions, not against them.
- Preserve everything that works: URLs, data, user accounts, orders, bookings, admin flows, SEO equity.
- If the user supplies `$ARGUMENTS`, treat them as the focus and known context; do not ask for them again.
- Do not claim an improvement unless it was implemented and verified.

## 1. Inspect the project

1. Read project instructions (`AGENTS.md`, `CLAUDE.md`, README, nested guidance).
2. Map the stack: package manifests, framework, routing, styling system, design tokens, component library, CMS/data sources, auth, tests, build and deploy config.
3. List every route/page and the main user journeys (browse, buy, book, inquire, sign in, admin).
4. Find where content lives (hardcoded, JSON, CMS, database) so copy changes go to the right place.
5. Run the app locally if possible. If it cannot run, say why and audit from code only, marking findings as unverified.

## 2. Audit the live site

Use a browser tool if available to capture desktop (~1440px) and mobile (~390px) screenshots of every main page. These are the "before" record.

Score each area and record concrete findings with location (page, component, file):

| Area | Look for |
|------|----------|
| **First impression** | Is it obvious within 5 seconds what the business is, who it serves, and what to do next? |
| **Visual design** | Inconsistent spacing, type scale, colors; weak hierarchy; generic template look; dated patterns; poor image quality or mismatched imagery. |
| **Mobile** | Overflow, tiny tap targets, broken nav, desktop layout just squeezed. |
| **Content** | Vague or generic copy, walls of text, missing key info (hours, location, pricing, policies, contact), typos, outdated details, placeholder/TODO text. |
| **Conversion** | Primary CTA unclear, buried, or competing; friction in forms, checkout, or booking. |
| **Functionality** | Dead buttons or links, forms that don't submit or validate, broken cart totals, booking conflicts, console/server errors, missing loading/error/empty states. |
| **Accessibility** | Contrast, alt text, labels, heading order, keyboard access, visible focus. |
| **SEO & metadata** | Titles, descriptions, headings, OG tags, favicon, broken canonical/redirects. |
| **Performance** | Oversized images, layout shift, render-blocking assets, heavy unused dependencies. |
| **Trust & truthfulness** | Fabricated testimonials, ratings, credentials, or claims that need removing or verifying. |

## 3. Report findings and agree scope

Present a compact audit report:

1. One-paragraph summary of the site's biggest problems.
2. Findings ranked by **impact ÷ effort**, each tagged: `content`, `design`, `ux`, `bug`, `a11y`, `seo`, `perf`.
3. A proposed scope: what you will change, what you will leave alone, and why.

Then ask, one question at a time and only what the audit did not answer:

- What is the main goal of the redesign (more inquiries, sales, bookings, credibility, modern look)?
- What must not change (brand colors, logo, specific pages, URLs, copy, integrations)?
- Is there brand material, references, or sites they like?
- Is it OK to change navigation structure or page URLs?
- Last, always: **"Any additional notes, references, must-haves, things to avoid, or constraints? You can skip this."**

Wait for confirmation of scope before editing.

## 4. Choose the smallest effective change

For each finding, use the first level on this ladder that fully fixes it:

1. **Content** — rewrite copy, fix facts, add missing info.
2. **Design tokens** — adjust colors, type scale, spacing, radii globally.
3. **Component restyle** — improve existing components in place.
4. **Section restructure** — reorder, merge, split, or replace sections on a page.
5. **Page restructure** — new layout or information architecture for a page.
6. **New feature or page** — only when a finding requires it and the user agreed.
7. **Rebuild** — see below.

### When a rebuild is proposed

Only recommend replacing large parts of the app (framework migration, full rewrite, new design system) when the audit shows the existing code cannot reasonably support the agreed goals. Present the evidence, the cost, and the risk to data, URLs, and features, and get explicit approval first. Otherwise improve in place.

## 5. Design direction

- If a `frontend-design` or `ui-ux-pro-max` skill (or equivalent) is installed, read and use it for the visual direction, palette, typography, and accessibility checks.
- Start from the existing brand. Evolve it unless the user asked for a new identity.
- Write a short design brief before restyling: target feel, what stays, what changes, and what makes the result specific to this business rather than a generic template.
- Apply changes through the existing styling system (tokens, theme, utility config, CSS variables) so they stay consistent site-wide.
- Give mobile its own considered layout, not just a squeezed desktop.

## 6. Content and truthfulness

- Rewrite copy to be specific, scannable, and in the business's voice. Keep facts the user supplied; ask about anything unclear.
- Never invent testimonials, reviews, ratings, customer counts, awards, credentials, partnerships, addresses, or prices. Flag existing ones that look fabricated and ask before keeping them.
- Replace placeholder, lorem ipsum, and TODO content. If real content is missing, ask or use clearly neutral copy.
- Images: replace broken, low-quality, or irrelevant images with licensed or generated assets stored in the project; add useful alt text. Do not present generated people as real staff or customers.

## 7. Functionality fixes

- Fix bugs at the root cause in shared code; check all callers of anything you change.
- Every visible control must work as labeled. Remove or fix dead links and buttons.
- Forms: validation, loading, success, and error states; don't claim an email was sent unless a service confirms it.
- Commerce and booking: correct totals, server-side validation, no conflicting bookings.
- Auth and admin: keep server-side authorization intact; don't loosen access to make something work.
- Do not reset databases, run destructive migrations, or alter user data without explicit approval.

## 8. Protect what works

- Keep URLs stable. If a URL must change, add a redirect from the old one.
- Keep analytics, tracking, and integration code working.
- Don't add dependencies when the existing stack can do it.
- Don't reformat or rewrite untouched files.
- Commit in logical steps if the project uses git, so each change can be reviewed or reverted.

## 9. Verify

- Build succeeds; existing tests still pass; add tests for fixed bugs where the project has tests.
- Take "after" screenshots at the same widths and pages as the audit and compare.
- Re-check every audit finding you addressed.
- Walk the main user journeys end to end; confirm nothing that worked before is broken.
- Check console and server logs for new errors.

Do not claim tests passed unless they were run. If something cannot be verified, say so.

## 10. Completion report

- Summary of the redesign direction.
- Findings fixed, grouped by area, with before/after notes or screenshots.
- Findings deliberately not addressed, and why.
- Files and areas changed; anything that may affect other parts of the app.
- URL changes and redirects, if any.
- Checks run and their results.
- Remaining recommendations, ranked by impact.

## Common mistakes

| Mistake | Instead |
|---------|---------|
| Starting a fresh project "because it's cleaner" | Improve in place; propose a rebuild only with evidence and approval. |
| Restyling before auditing | Audit and confirm scope first. |
| Changing URLs without redirects | Keep URLs, or redirect old to new. |
| Swapping in a new UI library for a visual refresh | Restyle through the existing styling system. |
| Rewriting copy with invented claims | Keep supplied facts; ask or omit. |
| Fixing the look but leaving dead buttons | Functionality findings are in scope by default. |
| Declaring done without comparing before/after | Re-screenshot and re-check every finding. |
