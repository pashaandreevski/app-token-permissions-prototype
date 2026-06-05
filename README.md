# App Token Permissions Prototype

A clickable prototype demonstrating the proposed Phase 1 + Phase 2 UX for emnify
App Token permissions: unified Custom Roles assignable to Users or App Tokens,
project-level scoping, role-detail cross-view, and the new top-level Roles tab
under Settings.

## Live demo

https://pashaandreevski.github.io/app-token-permissions-prototype/

The page is encrypted with [staticrypt](https://github.com/robinmoisson/staticrypt).
Ask Pasha for the password.

## What is in here

A single self-contained `index.html` (a build artifact). The full multi-file
prototype source — including QA scripts, screenshots, and design documentation —
lives in the private working repo:

- `Permissions/App Token Permissions/prototype/index.html` — multi-file source
- `Permissions/App Token Permissions/USER-JOURNEYS.md` — three end-to-end flows
- `Permissions/App Token Permissions/USABILITY-TESTING-RESULTS.md` — Evidenso digital-twin findings
- `Permissions/App Token Permissions/APP-TOKEN-PERMISSIONS-RESEARCH.md` — discovery brief

## Three user journeys to walk

1. **Create custom role** — Settings → Roles tab → `Create custom role` →
   pick `Assignable to: Both / Users / App Tokens` → toggle permission sections → save.
2. **Assign role to a user** — Settings → Users → click any user's role pill →
   pick a role from the modal (filtered by assignability + privilege non-escalation).
3. **Create scoped App Token** — Integrations → Application tokens → `Add token` →
   pick role → role description card auto-shows → optionally pick projects →
   enable IP allowlist → create → show-once secret modal.

## Per-role detail (Phase 2)

Click any role card on the Roles tab to see the cross-view: every user AND every
app token currently carrying that role on a single screen. Edit/Delete are
disabled for system roles and `Legacy Admin` (migration artifact).

## Disclaimer

This is a prototype, not production code. Permissions enforcement happens
client-side here only for demonstration. The real implementation lives
server-side per the M4 / M5 requirements documented in the source repo.
