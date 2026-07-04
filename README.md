# Verified Teen Mode — Clickable Prototype

A single-file HTML prototype simulating the parent-consent happy path for YouTube's DPDP-compliant "Verified Teen Mode."

## What this is

A phone-frame walkthrough of the flow described in the Product Thinking Deck (Proposed Solution, Slide 5). No backend, no real verification — every button just advances to the next mocked screen. Built to be opened in any browser, no install needed.

## How to run it

- **Locally:** double-click `prototype.html`, or open it in any browser via File → Open.
- **To share a link:** drag the file into [Netlify Drop](https://app.netlify.com/drop) (no signup) or upload it to Vercel / GitHub Pages. You'll get a public URL to paste into the submission form.

## Flow covered (happy path only)

1. **Trigger notification** — parent is notified that a linked account may belong to a minor and needs consent.
2. **What changes** — plain-language explanation of what Verified Teen Mode does before asking for anything.
3. **Choose verification method** — DigiLocker or OTP fallback (per DPDP Rule 10).
4. **OTP entry** — mocked 4-digit code, auto-accepted on "Confirm."
5. **Success confirmation** — Verified Teen Mode is active.
6. **Parent dashboard** — watch-category summary, toggles for personalization/time limits/email summary, and a path to revoke consent.
7. **Revoke screen** — included beyond the strict happy path since it's referenced as an edge case in the deck (Risks & Trade-offs) and is one tap away from the dashboard.

Screen order and copy map directly to the "Proposed Solution" and "User" slides in the deck — the dashboard mirrors the metrics called out there (personalization status, time limits, consent state) rather than inventing new ones.

## Design decisions worth being able to explain

- **No hard block, no kid-mode UI.** The flow deliberately avoids making Ananya's (the teen's) experience feel punitive — the deck's persona work flagged that friction and stigma are real risks, so the prototype keeps language neutral and outcome-focused ("here's what changes") rather than alarming.
- **OTP fallback exists at all.** DigiLocker adoption isn't universal; showing both options in the same step reflects the "don't lose the parents who can't use DigiLocker" trade-off from the deck.
- **Dashboard shows categories, not full history.** Intentional — full behavioral history would itself be a privacy overreach for a tool meant to protect the teen's data.
- **Revoke is reversible and low-friction.** One tap to revoke, one tap to undo — mirrors the "grace period, not a cliff" principle from the Proposed Solution slide.

## What's intentionally out of scope

- Real identity verification, OTP delivery, or backend state — all mocked.
- Edge cases beyond the one revoke screen (declined consent from the start, shared devices, under-13 accounts) — called out as future work in the deck's Risks & Trade-offs slide, not built here since the assignment only requires the happy path.
