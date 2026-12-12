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

Use a browser tool if available to capture desktop (~1440px), tablet (~768px) and mobile (~390px) screenshots of every main page. These are the "before" record.

Before each full-page screenshot, scroll through the whole page and wait for the network to go idle, so lazy-loaded images and scroll-triggered animations have loaded. Otherwise they show as blank boxes. Before reporting a missing or broken image, confirm it in the page itself (for example `img.complete && img.naturalWidth === 0`), not from the screenshot alone.

Score each area and record concrete findings with location (page, component, file):

| Area | Look for |
|------|----------|
| **First impression** | Is it obvious within 5 seconds what the business is, who it serves, and what to do next? |
| **Visual design** | Inconsistent spacing, type scale, colors; weak hierarchy; generic template look (see Design direction); dated patterns; poor image quality or mismatched imagery; repeated images or identical product art. |
| **Mobile** | Horizontal overflow, tiny tap targets, broken or hard-to-close nav, unreadable text, inputs under 16px, desktop layout just squeezed, primary action out of reach. |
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

### Make changes reversible

Before the first edit, check whether the project is under version control. If it is not, propose running `git init` and committing the current state as a "before redesign" snapshot (checking `.gitignore` first so secrets, `.env` files, `node_modules` and build output are not committed), and get the user's approval in the same message as the scope confirmation. If it is a git repo with uncommitted changes, ask before touching those files.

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
- Check the existing site and your plan for common generic-design tells, and remove them unless the brand needs them:
  - one word or phrase in a headline picked out in a different color, italic or weight;
  - a tracked-out all-caps label above every heading;
  - decorative numbering (01 / 02 / 03) on content that is not a real sequence;
  - meta strings joined with middle dots, and an arrow appended to every link or button;
  - a warm cream background with a terracotta/clay accent as the default palette;
  - everything in identical rounded cards with the same soft shadow;
  - a fade-and-slide-up entrance on every section, or ambient motion (marquees, spinning badges) that does not serve the content;
  - invented big-number stats.
- Apply changes through the existing styling system (tokens, theme, utility config, CSS variables) so they stay consistent site-wide.
- Give mobile its own considered layout, not just a squeezed desktop.

## 6. Mobile responsiveness (required)

Treat mobile as its own layout in every change, not a squeezed desktop. This applies whether or not the user mentions it.

- Audit and verify at **360–390px**, **768px**, **1024px** and **1440px**.
- No horizontal scrolling at any width. Long rows (category chips, filters, tabs) become a swipeable row or wrap; wide tables become stacked cards or scroll in their own container.
- Mobile navigation opens and closes by keyboard and screen reader, and keeps the primary action reachable.
- Tap targets at least 44×44px for primary controls, never under 24×24px.
- Body text at least 16px; form inputs at least 16px so iOS does not zoom on focus; correct input types and `autocomplete`.
- Where it helps, give key screens their own mobile layout: hero stacking and image crop, a sticky add-to-cart or book bar on long product/service pages, one-column checkout.
- Respect safe areas (`env(safe-area-inset-bottom)`) for fixed bottom bars.
- Every "after" check includes mobile screenshots compared with the "before" ones.

## 7. Content and truthfulness

- Rewrite copy to be specific, scannable, and in the business's voice. Keep facts the user supplied; ask about anything unclear.
- Never invent testimonials, reviews, ratings, customer counts, awards, credentials, partnerships, addresses, or prices. Flag existing ones that look fabricated and ask before keeping them.
- Replace placeholder, lorem ipsum, and TODO content. If real content is missing, ask or use clearly neutral copy.
- Images: replace broken, low-quality, or irrelevant images with licensed or generated assets stored in the project; add useful alt text. Do not present generated people as real staff or customers.

## 8. Functionality fixes

- Fix bugs at the root cause in shared code; check all callers of anything you change.
- Every visible control must work as labeled. Remove or fix dead links and buttons.
- Forms: validation, loading, success, and error states; don't claim an email was sent unless a service confirms it.
- Commerce and booking: correct totals, server-side validation, no conflicting bookings.
- Auth and admin: keep server-side authorization intact; don't loosen access to make something work.
- Do not reset databases, run destructive migrations, or alter user data without explicit approval.

## 9. Protect what works

- Keep URLs stable. If a URL must change, add a redirect from the old one.
- Keep analytics, tracking, and integration code working.
- Don't add dependencies when the existing stack can do it.
- Don't reformat or rewrite untouched files.
- Commit in logical steps, so each change can be reviewed or reverted.
- Prefer targeted edits over bulk find-and-replace. If you do run one, scope it to the files you mean (exclude stylesheets and config) and review the diff before moving on.

## 10. Verify

- Build succeeds; existing tests still pass; add tests for fixed bugs where the project has tests.
- Take "after" screenshots at the same widths and pages as the audit (scrolling first, as above) and compare.
- Check every page at 390px, 768px and 1440px for horizontal scrolling, overlap, cut-off content and reachable navigation.
- Re-check every audit finding you addressed.
- Walk the main user journeys end to end; confirm nothing that worked before is broken.
- Check console and server logs for new errors.

Do not claim tests passed unless they were run. If something cannot be verified, say so.

## 11. Completion report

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
| Reporting blank images from an unscrolled full-page screenshot | Scroll the page first; confirm in the DOM. |
| Editing a project with no version control | Propose `git init` and a snapshot commit first. |
| Treating mobile as "it fits, so it's fine" | Check each width and give key screens their own mobile layout. |
