# Project memory

## Product intent & audience

- **AJFunded** is a prop-trading/funding brand website focused on **Forex**; includes a mentorship program.
- The mentorship is an 8-week program emphasizing what most traders ignore: risk management, a written trading plan, and disciplined plan execution.
- Multi-page static site: homepage plus a dedicated mentorship page; also references a "private channel" section.

## Brand personality & voice

- Bilingual content: Arabic and English, kept consistent across the site (language switching).
- Tone: calm, professional, informative — mentorship/education oriented rather than hype-driven.

## Visual design & UX direction

- Mentorship page uses separated informational blocks: a description section sits under the "Mentorship" heading, above the duration/sessions cards, styled with thin separator lines and subdued typography for an elegant, clear look.
- Homepage and mentorship page share consistent section patterns; per-page changes should stay scoped (e.g., mentorship-only sections should not affect the homepage or private-channel visuals).

## Decisions, constraints & rationale

- Program duration standardized to **8 weeks** everywhere (was 12) — homepage and mentorship page.
- Keep static-site setup with minimal dependencies; no framework unless requested.
- Preview requires `package.json` and the entry file must be `index.html` (was `index (1).html`) — fixed previously.
- User communicates in **Arabic** — respond in Arabic.

## Open questions & assumptions

- No confirmed stack preference yet (static HTML vs. React/Vite) — clarify before adding structure.
- Full site scope (pages, features, branding details) still undefined beyond homepage, mentorship page, and private channel.