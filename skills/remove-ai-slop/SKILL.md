---
name: remove-ai-slop
description: Detect, verify, and remove AI slop in existing and new coding projects, including generic UI/UX, robotic copy, unnecessary decoration, invented content, broken or placeholder interactions, and redundant generated presentation code. Use when asked to remove AI slop, deslop, unslop, humanize, audit, clean up, or polish a web, mobile, SaaS, dashboard, or application interface, or prevent these issues during development. By default inspect the project and fix confirmed issues rather than merely reporting them.
---

# Remove AI Slop

Make the interface feel like a thoughtfully designed product built for its actual users, not a generic generated template. Reduce noise and friction, not useful information or features. Apply judgment rather than a universal aesthetic. Detect low-quality patterns from evidence; do not claim to determine whether code or visual design was written by AI. Default to scanning, fixing, and rescanning within the requested scope.

## 1. Establish context

- Read applicable project instructions, design system, tokens, component library, routes, data contracts, framework conventions, and existing tests before editing.
- Identify the user's goal, audience, brand, main task on each affected screen, and constraints. Use the product's actual domain language.
- Select the mode: **detect and remove (default)** means inspect, validate, fix and verify confirmed issues in an existing project; **audit only** means report without editing, only when explicitly requested; **new project** means prevent slop during implementation and scan/fix the resulting screens before completion. Respect explicit scope (single page, component, or whole product).
- For an existing project, inspect rendered screens where possible, check repository status, and record baseline behavior. Preserve existing user changes, brand assets, navigation, data, locale, accessibility, routes, permissions, integrations, and business rules.
- For a new project, define the primary user journey and appropriate information architecture; choose a small, consistent set of color, spacing, type, radius, elevation, icon, and motion tokens. Prefer the established stack and existing libraries when available.

## 2. Detect and confirm AI slop before editing

1. Inventory relevant routes, layouts, pages, shared components, styles, design tokens, copy and localization files. Follow project instructions and exclude dependencies, caches, build outputs, generated vendor code, and unrelated server internals.
2. Inspect the actual rendered experience where available. Check desktop and mobile, relevant themes, realistic data, and main user journeys. Trace each visible issue to its source; if preview is unavailable, perform a source-based review and disclose that limitation.
3. Search source with appropriate repository tools (such as ripgrep) for candidate patterns. Examples: gradient classes/styles, repeated decorative cards or badge elements, icon wrappers, emoji, confetti, hard-coded greetings, filler copy, repetitive headings, vague AI claims, sample reviews or statistics, placeholder links, empty handlers and duplicate presentation markup. Treat matches as leads, not findings.
4. Confirm each candidate by asking: Does it obstruct a task, undermine trust, repeat information, misrepresent functionality, break hierarchy or consistency, or add complexity without serving a real purpose? Check data provenance and intended brand/design patterns. Inspect event handlers and data wiring before declaring a feature fake or broken.
5. Keep a concise working findings list: location and evidence, category, user impact, confidence, intended replacement, and risk. Prioritize misleading claims and broken behavior first, then friction and readability, then cosmetic polish. Mark uncertain issues for review rather than deleting useful features.
6. Remove or improve confirmed issues now, unless audit-only was requested. Preserve intentionally designed elements, verified content, essential flows, and functioning code. Do not stop after identifying problems when modification is authorized.

Read [detection checks](references/detection.md) for practical candidate signals and confirmation steps.

## 3. Apply the ten anti-slop swaps

Use the following as decision rules, not blind search-and-replace instructions. See [patterns and examples](references/patterns.md) for essential exceptions and acceptance checks.

| Detect | Improve |
|---|---|
| Unmotivated purple/blue gradients | Use a purposeful solid brand color or restrained palette; preserve intentional gradients. |
| Repetitive promotional onboarding | Remove needless steps; lead to one clear primary action. Keep essential consent, security, permissions, eligibility, and setup. |
| "Welcome back, user" or placeholder name | Use the signed-in user's real available name when appropriate; fall back to a natural greeting or task heading. |
| Decorative rocket, sparkle, fire, and emoji clutter | Prefer plain language; use purposeful, consistent icons when they help. |
| Many equally prominent statistic cards | Highlight the most actionable metric, group supporting metrics, and retain meaningful data. |
| Repeated em dashes and robotic copy | Rewrite individual sentences with natural punctuation, concise verbs, and concrete meaning. |
| Repeated icons in colored circles, nested boxes, and repetitive card grids | Use simple lists, sections, dividers or tables when information is better scanned that way. |
| Vague "AI-powered", "smart", or "next-gen" claims | Describe the actual user action or verifiable outcome; keep appropriate AI disclosures. |
| Fabricated testimonials, ratings, counts, logos or guarantees | Remove unsupported claims in production. Keep verified proof or honest empty/demo states. |
| Gratuitous confetti, glows, and completion animations | Provide concise success text, accessible status feedback, and a checkmark when useful. |

## 4. Refine the actual experience

- Design around the next useful action. Make heading hierarchy, navigation, grouping, spacing, density, alignment, and primary/secondary actions clear. Use whitespace to separate related groups, not create empty stretches.
- Avoid identical hero/feature layouts, badge piles, oversized headings, gratuitous pill shapes, glassmorphism, unmotivated shadows, and repeated marketing sections **when they add no value**. Do not replace one cliché with another or flatten all meaningful structure. Do not impose a generic new template.
- Use real product-specific labels, values, images, and states. Do not invent user identities, numbers, reviews, service claims, or functional features. Label intentional prototype fixtures as demo content and keep them out of live data.
- Preserve useful search, filters, sorting, pagination, details, forms, and other controls. Ensure visible controls work, links route correctly, and loading, empty, error, focus, disabled, and success states express the real state. No fake buttons or simulated success in production.
- Keep functionality accessible: semantic labels, keyboard navigation, visible focus, readable contrast, accessible status announcements, non-color indicators, reduced-motion support, and sensible touch targets.
- Keep layouts responsive, including realistic long labels, empty data and overflowing tables. Respect existing localization and light/dark themes.

## 5. Implement with a restrained diff

1. Identify concrete evidence (file, component, route, screenshot or copy) for each issue; prioritize misleading/nonfunctional content and blocked tasks, then hierarchy, copy, and polish.
2. Choose the smallest coherent set of changes. Fix shared components or tokens at the source when appropriate, but assess downstream effects and avoid sweeping redesigns for a page-level request.
3. Reuse the project's components and patterns; consolidate redundant styles or markup when safe. Avoid new dependencies, extra abstractions, duplicated components, wholesale framework changes, or unrelated refactors for cosmetic gains.
4. Modify scoped source files, not compiled output. Retain real API/data wiring, validations, authorization and error handling. Never remove required setup, metrics, or content merely to make a screen look cleaner.
5. For larger scopes, work route-by-route, starting with the main user journey; check each increment before moving on. For new projects, implement end-to-end interactions and only claim what actually works.

## 6. Rescan, verify and finish

- Repeat the original detection checks after edits. Compare against confirmed findings, verify each is resolved or documented as intentionally retained, and fix remaining in-scope issues. Review the diff for scope, regressions, brand consistency, fake claims, dead controls and accidental loss of functionality. Inspect shared-component consumers if changed.
- Run relevant available lint, typecheck, build, unit and integration tests using the repository's documented commands. Do not bypass failures or suppress meaningful checks.
- If a preview/browser is available, inspect key affected routes at representative desktop and narrow-mobile widths; exercise navigation and main interactions, forms, empty/loading/error/success states, accessible focus, and themes if supported. For existing projects compare before and after when feasible. Never claim visual testing if unavailable.
- Report changes concisely: affected screens/files, detected patterns and evidence, corrections actually implemented, preserved functionality/brand, checks run and outcomes, intentionally retained patterns and remaining limitations. Do not invent a numerical "AI slop score" or claim that appearance proves AI authorship.
- In audit-only mode, provide prioritized findings with evidence, suggested replacement, impact, and risk; leave code untouched.

Success means a clearer, more credible, functional and maintainable product with less unnecessary visual/copy noise, not simply fewer elements.
