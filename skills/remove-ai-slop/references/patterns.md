# Practical patterns

The ten swaps are adapted from the user's supplied 27-second video. The examples below generalize those ideas; use domain judgment and the project's existing conventions.

| Pattern | Instead of | Prefer | Verify |
|---|---|---|---|
| Color | Default purple-to-blue gradient on every hero, button, and card | Existing brand accent on primary actions with neutral surfaces; intentional gradients only | Brand colors, contrast, themes and status semantics remain intact. |
| Onboarding | Five slides of repeated promotional text before signup | A concise entry screen and clear next step; defer optional tips until relevant | Consent, verification, required configuration, progress and skip/resume behavior remain available. |
| Greeting | "Welcome back, User!" or hard-coded "Ryan" | "Good morning, Amina" when reliable name/time context exists; otherwise "Welcome back" or "Your applications" | Missing name, signed-out state, long names, localization, privacy and escaping. |
| Emojis | "🚀 Supercharge your workflow!" | "Create a report" or an existing meaningful icon and text | Icons have labels; semantic/brand-specific emoji are not removed globally. |
| Statistics | Four decorative cards that repeat nearly identical metrics | Emphasize the number requiring action; keep secondary data in compact rows or an accessible details view | No meaningful reporting, filters, units, time ranges or comparison periods are lost. |
| Punctuation | "Manage everything — effortlessly — all in one place." | "Manage applications in one place." or a specific action | No global punctuation replacement in source code, names, quotations, localization, or legitimate prose. |
| Icon bubbles | Identical colored circular icons beside every record | Aligned text rows, meaningful status icons, dividers, or a table for comparisons | Scanning, selection, click target size, hierarchy, and keyboard access are preserved. |
| AI language | "AI-Powered Recruitment Intelligence" | "Extract details from a CV" if that feature actually exists | Accuracy, limitations, data handling and relevant AI disclosures remain visible. |
| Social proof | Invented five-star reviews, "Trusted by 10,000+", unsupported client logos | Actual verified testimonials, or omit the section with a clean layout; label demo records clearly | Do not delete real customer records or silently rewrite authentic testimonials. |
| Feedback | Full-screen confetti on routine saves | "Changes saved" with a checkmark and accessible live status | Trigger only after confirmed success; show pending and failed states; honor reduced motion. |

## Adapt to the screen

- **Landing pages:** Explain what the product is, who it serves, and what to do next. Replace generic promises with specific capabilities. Retain legitimate proof and legally required content.
- **Admin dashboards:** Favor actionable summaries, readable tables, meaningful statuses and filters. Keep all required metrics and role-based actions. Do not confuse density with slop.
- **Forms:** Use clear labels, short instructions, useful error messages, and progressive disclosure. Preserve validations, consent, and required fields. Do not collapse genuinely complex multi-step workflows into one unusable form.
- **Mobile:** Prefer a clear task hierarchy with appropriately sized targets, responsive navigation, and predictable scrolling. Check sticky actions against small viewports and keyboard overlap.
- **New projects:** Build a coherent system of reusable primitives and realistic sample states; avoid generating boilerplate marketing UI before establishing the user's actual needs. Use original visual decisions, not clones of proprietary interfaces.
- **Existing projects:** Treat the established product as the source of truth. Prefer incremental refinements and preserve working flows even if the current application is visually busy.

## Review examples

- If a brand uses a violet gradient deliberately, retain it; simplify unrelated decorative surfaces instead.
- If four dashboard numbers describe distinct operational responsibilities, do not delete any. Improve grouping or hierarchy.
- If a celebratory achievement is the point of a feature, restrained confetti may be warranted; routine form submissions should not need it.
- If name data is unavailable or sensitive, use a descriptive page title rather than inventing an identity.
- If an AI-generated action fails or requires human review, expose that status accurately instead of showing unconditional success.
- If a screen is already clear, functional, and consistent, leave it alone and report that no change was needed.
