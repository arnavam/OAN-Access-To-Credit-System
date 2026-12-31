---
id: ui-evidence
name: UI test evidence
mode: warning
report: platform
paths:
  - "src/**"
---
Fail when the pull request changes screens or components under `src/` and the description has no screenshot (an attached image) of each changed screen showing the new behaviour, for every user type the change affects (for example helpdesk and agent).

Pass when such screenshots are present, or when the change has no visible effect (refactor, types, tests or docs only) and the description says so.
