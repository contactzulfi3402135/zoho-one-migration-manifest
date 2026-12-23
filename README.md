# Zoho One Migration — Systems Audit & Roadmap (Demo Project #8)

Working demo for an Australian Zoho One migration engagement (A$5–10k scope), built by **Zulfiqar Ali** — https://zulfiqarali.tech · contact.zulfi3402135@icloud.com

## What it is

A single-page interactive planning tool shaped as a **consignment manifest**: as the visitor plans the move, the manifest rail fills in and finally stamps READY TO MOVE.

- **Systems audit** — mark the tools the business runs today; each maps to the Zoho One app that replaces it.
- **Migration roadmap** — four stops (audit/freeze → build → trial load/reconcile → cutover), expandable with sign-off detail.
- **Data mapping** — change field destinations; a check column flags records that land clean vs. need review.
- **Automation workflows** — three switchable flows (quote→job, job→invoice chase, ticket→work).
- **Time-saved calculator** — staff, admin hours, hourly cost and retired subscriptions → yearly value and payback on an A$7.5k midpoint budget.

## Honesty label

Simulated business and demo figures, labelled on the page. The planning logic (audit → mapping → reconcile → cutover) mirrors how a real migration is run; no client, results or testimonials are claimed.

## Run it

Static, no build step: open `index.html` in a browser, or serve the folder with any static host.

## Design notes

Ledger green + stamp red on paper white; Archivo display, Public Sans body, IBM Plex Mono for manifest data. No gradients, no glass, no card trio — the manifest rail is the signature element and carries live state.
