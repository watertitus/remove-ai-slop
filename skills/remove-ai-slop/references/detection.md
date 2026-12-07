# Detection checks

Apply the checks to the requested scope. Use static searches to find suspects, then inspect their actual purpose, rendering and behavior. No isolated keyword, visual motif or code style establishes AI authorship.

| Area | Candidate signals | Confirm before changing | Corrective action |
|---|---|---|---|
| Visual styling | Repeated gradients, oversized radii, pills, glow, glass effects, icon circles, overly large gaps | Compare to design tokens and brand, check hierarchy and visual consistency | Remove gratuitous effects and use appropriate existing tokens |
| Layout | Nested card grids, repeated identical sections, excessive heading/badge combinations, dashboard overload | Determine the primary task; check if grouping obscures meaningful information | Simplify hierarchy and grouping while retaining useful content |
| Copy | Em dash overuse, generic hype, repetitive phrasing, emojis, generic greetings, filler paragraphs | Check context, locale, tone, actual feature and real name availability | Rewrite individual strings as direct, domain-specific natural language |
| Content credibility | Hard-coded testimonials, star ratings, counters, fake logos, unsupported guarantees or AI claims | Trace to real data or verified approved content; distinguish clearly labeled demo fixtures | Remove fabricated production content or replace with verified data or honest empty state |
| UX friction | Promotional onboarding steps, duplicate actions, unnecessary confirmations, empty navigation | Trace required consent, setup, role checks, and user journeys | Remove unnecessary steps, improve primary action and retain required controls |
| Functionality | Placeholder links, TODO stubs, empty event handlers, simulated success, misleading disabled states | Inspect route, handler, API response and intentional demo scope; reproduce if feasible | Wire authorized existing functionality or remove misleading decorative controls; report missing features outside scope |
| Presentation code | Duplicate markup, unused styles, unnecessary same-purpose wrappers, overengineered helpers | Find references and check shared consumers, dynamic usage, responsive and theme behavior | Reuse existing primitives or safely simplify proven redundancy directly tied to confirmed problems |
| Motion and feedback | Confetti on routine saves, heavy transitions, non-semantic status messages | Check feature purpose, real success/failure states, accessibility and reduced motion | Use restrained, truthful feedback with accessible status indicators |

## Source-search examples

Adapt these patterns to the project's actual stack and language. Search only relevant source directories; avoid vendor/build output, test fixtures and unrelated files. Search results may contain legitimate values.

- Styling: `gradient`, `backdrop-blur`, `box-shadow`, repeated class combinations, repeated icon wrappers.
- Copy: `AI-powered`, `revolutionize`, `seamless`, `supercharge`, `Welcome back`, repeated em dashes, emoji.
- Data: `testimonial`, `mockData`, `placeholder`, `sampleData`, hard-coded ratings or aggregate counts.
- Interactions: `href="#"`, `TODO`, `onClick`, `confetti`, success toast calls. Inspect control flow instead of treating legitimate handlers as broken.

Do not blindly delete or globally rewrite matches. Review files and follow valid references. Scope cleanup to confirmed issues rather than running unrelated code refactors.

## Closure check

For each confirmed finding, compare before/after evidence and mark it fixed, intentionally retained with a reason, or blocked with a concrete limitation. Rescan the relevant source and rendered interface to catch repeated patterns. Check that visual quality improvements do not break real functionality.
