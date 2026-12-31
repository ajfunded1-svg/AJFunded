# Project memory

## Product intent & audience

- Project is a website called **AJFunded** — likely a prop-trading/funding firm landing site (name suggests trading capital funding; inferred from site title only).
- Primary deliverable so far: a single static HTML page (`index.html`).

## Brand personality & voice

- Not yet established; only the brand name "AJFunded" is known.

## Visual design & UX direction

- Currently a plain HTML file with no confirmed design system (no inferred palette, typography, or component patterns yet).

## Decisions, constraints & rationale

- Preview initially failed because `package.json` was missing and the HTML file was named `index (1).html`; fixed by creating `package.json`, renaming to `index.html`, and installing dependencies so the preview server can start.
- User communicates in **Arabic** — responses should be in Arabic.
- Project is a simple static-site setup; keep dependencies minimal unless the user requests a framework.

## Open questions & assumptions

- Assumption: AJFunded is a trading-funding brand — needs confirmation.
- No confirmed stack preference yet (static HTML vs. React/Vite) — clarify before adding structure.
- No content, pages, or features defined beyond the existing single page.