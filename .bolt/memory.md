# Project memory

## Product intent & audience

- **AJFunded** is a prop-trading/funding brand website focused on **Forex**; includes a private mentorship program.
- Mentorship covers: real market understanding, developing an independent trading style, risk management, **ICT & CRT models**, and building/executing a clear written trading plan.
- Multi-page static site: homepage plus a dedicated mentorship page and a "private channel" section.
- Site is informational/display-oriented; no inherent data-generation yet (no forms capturing leads confirmed).

## Brand personality & voice

- Bilingual content: Arabic and English, kept consistent (language switching).
- Tone: calm, professional, informative — mentorship/education oriented rather than hype-driven.

## Visual design & UX direction

- Intro-description pattern (used on both private-channel and mentorship pages): elegant, clear text in a calm gray, placed directly under the section heading and above the info cards, followed by a very thin separator line; consistent spacing with existing design.
- Page-scoped changes: mentorship-only edits must not affect the homepage or private-channel visuals.

## Decisions, constraints & rationale

- **Supabase project provisioned** for the site; verified it currently has **no tables**. No speculative tables created since the site has no defined data needs — awaiting explicit requirements before schema design.
- Candidate data domains suggested to user (not yet chosen): mentorship leads/interest, contact messages, subscriptions, user accounts.
- Mentorship duration: user's latest description text says **12 weeks**, while memory previously recorded a standardization to 8 weeks — new description applied as given; needs reconciliation.
- Keep static-site setup with minimal dependencies; no frontend framework unless requested.
- Preview requires `package.json` and entry file must be `index.html` (fixed previously).

## Open questions & assumptions

- What data the database should hold (leads, messages, subscriptions, accounts) is unresolved — user asked for a database without specifying content.
- Program duration conflict (8 vs. 12 weeks) unresolved — confirm the correct figure across all pages.
- Full site scope beyond homepage, mentorship page, and private channel still undefined; whether backend features (forms, auth) will be added to the static site is unknown.