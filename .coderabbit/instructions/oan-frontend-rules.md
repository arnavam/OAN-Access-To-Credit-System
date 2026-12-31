---
id: oan-frontend-rules
name: OAN frontend rules
paths:
  - "src/**"
  - "messages/**"
---
Review against these OAN frontend rules and flag every breach on the exact line.

1. No role-name checks in the frontend (for example `roles.includes("Helpdesk")` or `user.role === "Bank Agent"`). Only two levels decide what is shown: the user type, from which login the user signed in with, picks the view; within that user type, backend-provided permissions and flags refine it, including the sidebar and action buttons.
2. No hardcoded status names or status lists to decide behaviour (for example which visit or lead actions to show). Use the flags or allowed actions the backend returns.
3. Do not duplicate backend validation or business rules in the UI. Show what the backend allows, and surface backend error messages.
4. Every user-facing string goes through the translation layer and exists in all three files: `messages/en.json`, `messages/am.json` and `messages/om.json`.
5. Colours, spacing and typography come from the existing theme tokens (see `docs/ati-palette.md`). No raw hex colours or one-off pixel values in components.
6. The logo is the Ethiopian ARTI logo (full logo plus icon mark, alt text "Ethiopian ARTI"). Never a generic "OAN logo".
7. `NEXT_PUBLIC_HIDE_BANK_CATALOG` must hide and block all loan application reads, creation and writes across farmer, agent and bank views. New loan application screens or calls must respect it.
8. Handle loading, empty and error states for every new data fetch. No silent failures.
