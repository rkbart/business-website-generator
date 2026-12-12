---
name: business-website
description: Create or improve a polished, industry-specific, functional business website or web app. Invoke when asked to build a business website, company site, storefront, booking site, portfolio-ready business project, or to generate a business website from a guided configuration.
argument-hint: "[optional business type, name, or project brief]"
---

# Business Website Generator

Build a complete, credible, portfolio-quality website for a specified business. This is an implementation workflow, not a request to produce only a plan, mockup, screenshot, or static landing page.

## Operating principles

- Inspect the repository and its existing conventions before changing anything. Preserve working code and avoid unnecessary rewrites.
- Ask the user for project configuration before implementation. Use the host's interactive question tool when available; otherwise ask concise conversational questions. Do not silently invent important product decisions.
- Ask one question at a time when the answer changes architecture or scope. Group closely related low-risk choices when the host supports a compact questionnaire.
- Ask for **Additional notes / constraints** as the final configuration question. It must allow a free-form answer and may be skipped.
- If the user supplies `$ARGUMENTS`, treat them as known configuration and do not ask them again.
- Infer low-impact details (such as a sensible brand voice) when the user says to use your judgment. State important assumptions briefly.
- Implement and verify the actual user journeys. Do not stop after a plan unless the user explicitly asks for planning only.
- Do not claim a feature works unless it has been implemented and tested.

## 1. Start with repository inspection

Before asking architecture questions or editing files:

1. Inspect the current directory, project structure, package manifests, framework, routing, styling, database, authentication, tests, and existing design conventions.
2. Identify whether this is a new project, an existing app, or an existing business website to extend.
3. Read relevant project instructions (`AGENTS.md`, `CLAUDE.md`, README, and nested guidance files where applicable).
4. Reuse the current stack and patterns unless the user requests a change or there is a clear technical reason.
5. Do not overwrite existing functionality, remove user data, reset databases, or run destructive commands without explicit approval.

If no application exists, recommend a simple stack appropriate to the requested requirements. Explain meaningful trade-offs and ask before introducing a database, paid service, external account, or significant infrastructure.

## 2. Guided configuration interview

Gather the following. Use information already supplied by the user or discoverable in the repository; ask only for missing decisions.

### A. Business identity
- Business name: user-provided, or ask whether the agent should invent one.
- Business type / industry: e.g. bakery, pet supplies, café, restaurant, salon, clinic, hotel, fitness studio, professional service, retail, or other.
- Location and service area: city/region/country, or online-only.
- Target customers: ask if not obvious.
- Brand personality: e.g. premium, playful, artisanal, modern, minimal, family-friendly, bold, traditional, professional.
- Business description: ask for one, or offer to generate it.
- Language and currency.

### B. Website purpose and scope
Ask what the website should primarily do:
- Present business information and generate inquiries.
- Sell products online.
- Accept appointments or bookings.
- Take table, room, class, or event reservations.
- Showcase a portfolio or services.
- Combine multiple purposes.

Confirm the relevant pages and workflows. Offer sensible industry-specific suggestions rather than presenting every possible feature to every business.

### C. Functional features
Ask which features are required and clarify important workflow rules.

Potential features:
- Product catalog, categories, variants, search, filtering, cart, checkout, orders.
- Services, staff profiles, appointment availability, booking, cancellation, rescheduling.
- Table / room / class reservations and capacity management.
- Contact, inquiry, quotation, newsletter, and application forms.
- Customer accounts, profiles, saved addresses, order history, booking history.
- Admin dashboard and content management.
- Inventory, promotions, coupons, loyalty, reviews, and notifications.

Do not assume that every business needs e-commerce, bookings, accounts, or an admin panel.

### D. Accounts, authentication, and roles — ask explicitly when applicable
If the requested functionality requires members, customers, staff, or administrators, ask:

1. Should visitors be able to create accounts, or should accounts be invitation/admin-created only?
2. Which roles are needed (for example: customer, staff, manager, administrator)?
3. Which actions/data should each role access?
4. Is guest checkout or guest booking also required?

If an admin area exists, include a complete authentication lifecycle:
- Sign in.
- Sign out (a visible, accessible sign-out control in the admin navigation/profile menu).
- Session expiration and invalid-session handling.
- Protected admin routes and server-side authorization.
- Appropriate password handling and recovery flow if in scope.
- Clear unauthorized and signed-out states.

Never treat hiding a button as authorization. Enforce access on the server/backend as well as the UI. Do not create hardcoded production credentials. If demo credentials are necessary for local development, document them clearly and keep them out of production.

### E. Database and persistence — ask explicitly when applicable
If the app needs accounts, bookings, orders, inventory, customer records, or persistent admin-managed content, explain that durable storage is required and ask before choosing or adding infrastructure.

Ask:
- Should data persist in a database, or is local-only persistence sufficient?
- Is there an existing database or provider to use?
- If new: does the user have a preference (e.g. PostgreSQL, SQLite, MySQL, Supabase, or another service)?
- Is this local development only, or should deployment/production hosting be considered now?
- Are there existing records that must be preserved or migrated?

Recommend a database based on the existing stack and expected use. Do not provision paid services, create external accounts, expose credentials, or deploy without approval.

For a simple brochure website with no persistent user-generated data, do not add a database just because it is possible. For a real booking/order/account workflow, do not fake persistence with transient frontend state and describe it as complete.

### F. Technical preferences
- Existing or preferred framework / language.
- Backend and API preference, if any.
- Styling/UI library preference.
- Image generation or image sourcing availability.
- Local-only, deployable, or deployment target.
- Any budget, licensing, or dependency restrictions.

Inspect first; do not ask the user to repeat what the repository already establishes.

### G. Additional notes — always ask last
Ask: **"Any additional notes, references, must-haves, things to avoid, or constraints? You can skip this."**

Accept free-form text, links, uploaded references, screenshots, and examples. Treat these as project requirements where relevant.

### Interview behavior
- Do not dump a long questionnaire if a short conversation is clearer.
- Ask the highest-impact missing question first.
- Summarize the collected configuration in a compact brief.
- Identify assumptions, proposed pages, features, authentication needs, persistence needs, and any external services.
- Ask for confirmation before major architecture changes or paid/external integrations.
- Once confirmed, proceed without repeatedly asking for approval on ordinary implementation details.

## 3. Industry-specific design direction (mandatory)

A business website must not look like a generic template with a different logo and color palette. Before coding, establish a distinct visual concept based on the actual business, audience, products/services, and desired positioning.

### Design discovery

1. Identify the business's visual category and likely customer expectations.
2. Select a specific art direction, not just adjectives such as "modern" or "clean".
3. Define a visual concept: layout character, typography mood, color system, image treatment, density, navigation style, and interaction style.
4. Choose page structures that fit the business's content and primary conversion goal.
5. Make a short design brief before implementation. Include what makes this design different from a generic template.
6. If reference websites or screenshots are supplied, analyze their design characteristics without copying protected branding or reproducing them pixel-for-pixel.

### Use design skills when available

- Discover whether a `frontend-design` skill or equivalent UI design skill is installed and relevant.
- If available, read and follow it before designing and implementing the frontend.
- If unavailable, apply the design discovery process above yourself. Do not block the project on installing another skill.
- Do not install skills, packages, or tools without user approval where installation requires it.

### Avoid template convergence

Do not reuse the same:
- Hero composition and split-screen arrangement.
- Navigation pattern.
- Section order.
- Card grid and rounded-card treatment.
- Typography pairing.
- Color palette.
- CTA placement.
- Footer composition.

Reuse components only where they are genuinely appropriate. Shared implementation primitives are fine; identical visual composition across unrelated industries is not.

Examples of distinct design thinking:
- **Pet supplies:** playful but trustworthy retail, strong product discovery, useful category navigation, product/lifestyle photography, clear product details and variants.
- **Bakery:** sensory editorial storytelling, warm material palette, strong food photography, featured menu, seasonal specials, preorder/pickup flow where relevant.
- **Dental clinic:** calm clinical confidence, accessible service information, practitioner credentials only when supplied, clear appointment path, reassuring but not exaggerated copy.
- **Boutique hotel:** immersive destination imagery, room discovery, amenities, availability and reservation path.
- **Fitness studio:** energetic editorial identity, class timetable, trainer profiles, membership comparison and booking.
- **Professional services:** credibility-led information architecture, expertise and process explanations, case studies only when substantiated, focused inquiry conversion.

These are starting points, not rigid templates. Derive the final design from the actual brief.

### Visual quality review

After the first implementation, critique the page as a designer:
- Does it clearly belong to this business?
- Is the first screen distinctive and useful?
- Are typography, spacing, contrast, imagery, and hierarchy intentional?
- Are sections varied without becoming inconsistent?
- Does the mobile experience have its own considered layout?
- Does it avoid generic AI-generated design patterns?

Make a refinement pass before declaring completion.

## 4. Content, brand, and imagery

Create a coherent business identity:
- Name and tagline (if needed).
- Brand story and concise business description.
- Mission/values only when useful.
- Brand voice and messaging.
- Color and typography tokens.
- Contact and location details supplied by the user, or clearly identified fictional portfolio details.
- Products/services, pricing, FAQs, policies, and operating hours appropriate to the business.

Never invent verifiable facts such as licenses, certifications, awards, professional credentials, health outcomes, official partnerships, physical addresses, opening dates, or regulatory approvals. Ask for facts or omit them.

### Images
- Use image-generation tools when available and authorized, or source assets with appropriate licenses.
- Create an image plan for hero, products/services, people, interiors, and supporting editorial sections as appropriate.
- Match image content, composition, lighting, aspect ratio, and art direction to the design.
- Avoid reusing the same image repeatedly or using irrelevant stock imagery.
- Store assets in the project's appropriate asset directory; use stable paths and descriptive filenames.
- Optimize image sizes and formats; provide useful alt text.
- Do not use broken, temporary, or hotlinked assets that are likely to disappear.
- Do not imply generated people are actual staff or customers.

## 5. Portfolio-ready content and truthful presentation

The public-facing website should feel finished and professionally presented. Do not add unnecessary banners, badges, watermarks, or copy that calls the site a "demo", "mockup", "AI-generated website", or "template".

However, visual polish must not depend on deception:
- Do not fabricate genuine customer testimonials, verified reviews, ratings, customer counts, case studies, press mentions, or endorsements.
- Do not present invented business credentials, real-world operations, or contact details as verified facts.
- For fictional portfolio businesses, use original brand storytelling and clearly fictional business details. If testimonial-style content is needed for layout testing, use neutral sample content in development or label it as illustrative in the portfolio case study; do not publish it as a real endorsement.
- Prefer alternative sections such as "Our approach", "What to expect", "Why this offering", product benefits, service standards, or editorial brand statements when no genuine testimonials exist.
- Do not add visible "demo" wording to normal public UI merely to explain implementation details. Keep technical limitations and simulated functionality in developer documentation or appropriate transaction disclosures.
- Clearly distinguish simulated payment, unavailable integrations, and non-production workflows at the point where a user could reasonably misunderstand them.
- A portfolio case study should accurately identify the project as a concept/fictitious brand when that is the truth.

The result should be credible and polished without falsely representing fictional claims as real.

## 6. Pages and information architecture

Choose pages based on the business and confirmed scope. Common options:
- Home.
- About.
- Products or services.
- Product/service detail.
- Menu/catalog.
- Booking/reservations.
- Cart and checkout.
- Order confirmation/history.
- Gallery/portfolio.
- Team.
- FAQ.
- Contact.
- Policies (privacy, terms, shipping, returns, cancellation) where applicable.

Build a coherent navigation system and footer. Avoid creating empty or irrelevant pages just to increase page count. All links and calls to action must lead somewhere meaningful.

## 7. Functional implementation

Every visible interactive element must work as labeled. Implement the relevant workflows end-to-end.

### Commerce
When requested:
- Product catalog, categories, detail pages, variants, price, stock/availability.
- Search, filtering, sorting where useful.
- Cart add/remove/update and correct totals.
- Checkout validation and order creation.
- Order confirmation and, if scoped, order history/status.

Do not claim payment has been processed unless a real payment provider confirms it. If payment integration is not configured, implement a clearly disclosed simulated or cash-on-delivery flow as agreed.

### Booking and reservations
When requested:
- Service/resource selection.
- Staff selection if applicable.
- Date and time-slot selection.
- Availability and capacity validation.
- Customer details.
- Booking confirmation/reference.
- Cancellation/rescheduling if scoped.

Prevent conflicting bookings using server-side validation and suitable data constraints. Do not use hardcoded availability as though it were live operational availability.

### Forms and inquiries
- Client and server validation as applicable.
- Required-field and format checks.
- Loading, success, and error states.
- Persist submissions if persistence is part of the agreed scope.
- Avoid claiming an email was sent unless an email service is configured and confirms it.

### Admin and content management
When requested:
- Protected admin routes and actions.
- Dashboard overview relevant to the business.
- CRUD for agreed resources.
- Search/filter/pagination where useful.
- Status management and confirmation dialogs.
- Visible sign-out control.
- Correct session termination and redirect after sign-out.
- Server-side authorization for every protected operation.

### Accessibility and usability
- Semantic HTML and labels.
- Keyboard-operable controls.
- Visible focus states.
- Adequate contrast.
- Helpful validation messages.
- Responsive navigation and layouts.
- Empty, loading, error, and success states.

## 8. Mobile responsiveness (required)

Most visitors to a small business site arrive on a phone. Mobile is a first-class layout, not a squeezed desktop.

- Design and check at these widths: **360–390px** (phones), **768px** (tablet), **1024px**, and **1440px** (desktop).
- No horizontal scrolling at any width. Long rows (category chips, filters, tabs) become a swipeable row or wrap; tables become stacked cards or scroll inside their own container.
- Navigation: a mobile menu that opens and closes with the keyboard and screen readers, closes on route change, and keeps the primary action (shop, book, call) reachable.
- Tap targets at least 44×44px for primary controls, never under 24×24px. Keep spacing between adjacent links.
- Body text at least 16px; form inputs at least 16px so iOS does not zoom on focus. Use the right input types (`email`, `tel`, `number`, `date`) and `autocomplete`.
- Give key screens their own mobile layout where it helps: hero stacking order and image crop, a sticky add-to-cart or book bar on long product/service pages, a checkout that fits one column.
- Images: responsive `sizes`, sensible crops per breakpoint, no layout shift.
- Respect safe areas (`env(safe-area-inset-bottom)`) for fixed bottom bars.
- Verify with real screenshots at each width (see Testing), not by reading CSS.

## 9. Architecture and data

- Use reusable components without forcing every industry into identical page layouts.
- Keep business-specific content/data separate from presentation where sensible.
- Use clear naming, maintainable modules, and existing project conventions.
- Add a database only when the confirmed requirements need persistence.
- Design data models around actual workflows (users, roles, products, variants, inventory, bookings, orders, inquiries, etc. as applicable).
- Use migrations and seed data where supported.
- Keep secrets in environment variables; provide an example env file without real credentials.
- Validate and authorize sensitive operations on the server.
- Preserve existing data. Never run destructive migrations, resets, or seed operations against user data without explicit approval.
- Do not add a complex backend, state library, or dependency without a concrete need.

## 10. SEO, performance, and metadata

As appropriate:
- Unique page titles and descriptions.
- Semantic heading hierarchy.
- Open Graph metadata.
- Favicon and site identity.
- Descriptive alt text.
- Clean URLs.
- Responsive image handling and lazy loading.
- Reasonable asset optimization.
- Structured data only for facts that are accurate and applicable.
- Avoid keyword stuffing and fabricated business claims.

## 11. Testing and verification

Run the project's available checks and test actual user journeys. Add or update tests when appropriate.

Minimum verification:
- App starts and builds successfully.
- Main routes and navigation work.
- Screenshots at 390px, 768px and 1440px for every main page show no horizontal scrolling, overlapping or cut-off content, and usable navigation. Scroll through each page before a full-page screenshot so lazy-loaded images and scroll animations have loaded.
- Images and fonts load.
- Forms validate and show correct states.
- Booking availability prevents conflicts when booking exists.
- Cart quantities and totals are correct when commerce exists.
- Checkout/order creation behaves as specified.
- Authentication works, protected routes reject unauthorized users, and admin sign-out is visible and actually terminates the session.
- Database migrations and seed process work in the intended environment.
- No obvious console, server, or build errors.
- No dead buttons, placeholder links, empty sections, or accidental "TODO" content in user-facing pages.

Do not claim tests passed unless they were run. If a check cannot be run, state why and what remains unverified.

## 12. Implementation sequence

1. Inspect repository and instructions.
2. Conduct the guided configuration interview, ending with Additional notes.
3. Summarize the business brief, sitemap, feature scope, account/role requirements, persistence/database decision, and assumptions.
4. Confirm material architecture choices and any paid/external integrations.
5. Create the industry-specific design brief and select the design skill if available.
6. Implement the data model and backend workflows required by the agreed scope.
7. Build the public website with mobile and desktop layouts.
8. Build authentication and admin workflows when required, including sign-out.
9. Add content and image assets.
10. Run tests and manually verify key journeys.
11. Perform a visual critique and refinement pass.
12. Deliver a concise summary of what was built, how to run it, what was tested, and any limitations.

## 13. Completion report

At completion, report:
- Business concept and design direction.
- Pages and features implemented.
- Authentication roles and sign-out behavior, if applicable.
- Database and persistence approach, if applicable.
- Image asset approach.
- Commands to install, run, migrate, seed, and test.
- Environment variables required (names only; never expose secret values).
- Tests/checks actually executed and their results.
- Any simulated, unavailable, or unverified integrations.
- Remaining work or known limitations.

Do not claim production readiness, security certification, live payment processing, or real-world business operation unless those claims have been verified.
