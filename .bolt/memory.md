# Project memory

## Product intent & audience

- **AJFunded** is a prop-trading/funding brand website focused on **Forex**; includes a private mentorship program.
- Mentorship covers: real market understanding, developing an independent trading style, risk management, **ICT & CRT models**, and building/executing a clear written trading plan.
- Multi-page static site: homepage plus a dedicated mentorship page and a "private channel" section.

## Brand personality & voice

- Bilingual content: Arabic and English, kept consistent (language switching).
- Tone: calm, professional, informative — mentorship/education oriented rather than hype-driven.

## Visual design & UX direction

- Intro-description pattern (used on both private-channel and mentorship pages): elegant, clear text in a calm gray, placed directly under the section heading and above the info cards, followed by a very thin separator line; consistent spacing with existing design.
- Page-scoped changes: mentorship-only edits must not affect the homepage or private-channel visuals.

## Decisions, constraints & rationale

- Mentorship duration: user's latest description text says **12 weeks**, while memory previously recorded a standardization to 8 weeks — the new description was applied as given; duration value needs reconciliation.
- Keep static-site setup with minimal dependencies; no framework unless requested.
- Preview requires `package.json` and entry file must be `index.html` (fixed previously).
- User communicates in **Arabic** — respond in Arabic.

## Open questions & assumptions

- Program duration conflict (8 vs. 12 weeks) unresolved — confirm the correct figure across all pages.
- No confirmed stack preference yet (static HTML vs. React/Vite).
- Full site scope beyond homepage, mentorship page, and private channel still undefined.