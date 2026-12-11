# TouchNRelief Design Guide

Read this before future UI work, alongside [AGENTS.md](AGENTS.md). It points to the existing project rules rather than replacing them. Current source code and the user's accepted requirements take precedence over external design references.

## Product and visual direction

TouchNRelief serves Buenos Touché Spa customers, receptionists, and the owner/administrator. Customer pages support choosing a service, therapist, schedule, and payment. Staff pages support managing appointments, attendance, payments, and records.

- Public pages: use the real logo, spa imagery, service information, and a clear route to booking. Give the page a deliberate composition without adding invented claims or decorative sections.
- Booking, checkout, and appointment modals: organize information around the next decision. Keep the selected appointment, amounts, restrictions, and next action recognizable.
- Staff pages: prioritize scanable tables, filters, lists, and reachable actions. Repeated rows and panels are appropriate when the data requires them.
- Refinements preserve the existing visual identity. A redesign requires an explicit direction and still preserves business rules and real content.

The detailed rules remain in [the design system](docs/ai/05_UI_DESIGN_SYSTEM.md), [accessibility guidance](docs/ai/06_RESPONSIVE_ACCESSIBILITY.md), and [anti-slop standard](docs/ai/14_ANTI_AI_SLOP_STANDARD.md).

## Existing visual foundations

Inspect the target stylesheet before selecting values. These are observed foundations, not a new global theme migration:

| Concern | Existing source and direction |
|---|---|
| Primary actions | `public/css/ui-consistency.css`: `--ui-primary: #04724d`, hover `#035a3d`. Customer modules also use closely related greens; reuse the target's existing value. |
| Public header | `public/css/landing.css`: warm ivory in light mode at the top, dark after scrolling; dark mode stays dark. Log In has a visible outline/background beside Book Now. |
| Operational statuses | Shared `--ui-confirmed-*`, `--ui-pending-*`, `--ui-complete-*`, and `--ui-cancelled-*` tokens. Preserve text labels and semantic meaning. |
| Typography | Poppins for customer controls and most body text; Playfair Display for selected public headings. Preserve a page's current family rather than importing another by default. |
| Surfaces | Warm light surfaces for customers, restrained borders, and existing dark theme equivalents. Cards group actual records or decisions, not every paragraph. |
| Control shape | Recent customer modal controls use restrained 7–8px corners. Inspect existing shared controls before changing their shape. |
| Spacing | Use a consistent rhythm from the affected component. Related fields should sit closer together than separate decisions. Avoid per-element arbitrary spacing. |
| Motion | Small state transitions where useful; honor reduced motion. No decorative motion in payment or scheduling tasks. |

## Specific patterns to preserve

- **Actions:** filled green primary action, outlined or quiet secondary action, explicit destructive label. A navigation link that acts as an important entry point must look clickable without hover.
- **Payment review:** `resources/views/booking/create.blade.php` separates appointment details from payment review. Show payable amount, service price, and remaining balance without ambiguity. Existing handlers own the calculations.
- **Disabled checkout:** keep Continue to PayMongo disabled until the required no-show policy is accepted and payment configuration permits checkout. Explain why through visible text; hover and focus feedback are supplemental.
- **Rescheduling:** the current appointment has a titled, distinct summary. Paid amount and remaining balance have different labels and treatments. A current start time is not the same as a conflict with another appointment. Do not change duration-aware availability to achieve a visual result.
- **Appointment lists:** Upcoming and History counts, filters, payment details, and eligible actions retain their data and event hooks. Do not simplify away refund, balance, hold, or no-show information.
- **Modals:** visible title and close control, intentional initial focus, reachable actions, a scrolling body, and no footer covering focused fields. Preserve existing dismissal behavior; inspect focus trapping/restoration rather than claiming it exists everywhere.

## Required design review sequence

1. **Inspect:** identify the role, action, source component, current states, existing styles, and specific usability problem. Render the current screen when possible.
2. **Choose a direction:** describe the hierarchy and layout in concrete terms before editing. For a substantial redesign, compare two plausible arrangements briefly and select one based on the workflow. Do not ask the user to repeat facts available in the repository.
3. **Critique:** check whether current vs proposed, paid vs unpaid, selected vs available, and disabled vs enabled are distinguishable using wording as well as color. Removing ornament alone is not a complete design improvement.
4. **Implement:** reuse existing Blade partials, JavaScript hooks, theme state, and styles. Edit the owning rule where practical instead of stacking repeated overrides. No new framework or package for ordinary CSS work.
5. **Audit:** check keyboard focus, labels, status announcements, touch targets, long values, loading/error/empty states, reduced motion, browser zoom, and supported themes.
6. **Verify visually:** use the actual page with the existing Playwright setup. Review screenshots at mobile, tablet, and desktop widths; fix visible defects before calling the UI finished. Test the affected action, not only CSS values.

For small fixes, keep this sequence brief. For meaningful layout changes, check 320, 390, 768, 1024, and 1440px as relevant to the affected component, plus supported themes and zoom. Do not disable browser zoom or hide overflow to conceal a layout defect.

## Reference tools and limits

The [video reference review](docs/design-references/README.md) records the resources shown in the supplied clip and the downloaded Markdown snapshots.

- DESIGN.md collections inform how to describe a design system. Do not replace this app with Stripe, Vercel, or another brand's visual identity.
- Impeccable informs the critique → audit → polish sequence; external skill files are reference material, not installed or executable commands here.
- Taste Skill informs deliberate art direction and rendered review. Do not run random style selection or add motion to an operational form by default.
- Vercel's guidelines inform accessibility and interaction checks. Generic instructions to keep submit enabled do not override the required policy acknowledgment or existing validation.
- Playwright is already installed in `package.json`; reuse `playwright.config.js` and `tests/Browser`. A second browser plugin is not required.

## Completion evidence

Report what visibly changed, exact files modified, affected interactions tested, and any unverified states. Keep screenshots of isolated test data out of commits unless they are intentional fixtures. Do not treat video scores, star counts, or tool use as proof of UI quality.
