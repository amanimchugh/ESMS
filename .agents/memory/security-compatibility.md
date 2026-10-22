---
name: Security update compatibility
description: Preserve existing user access and development/production data during security maintenance.
---

Security updates must not disrupt existing user access or data in either development or production.

**Why:** The user explicitly required this during security remediation.

**How to apply:** Preserve storage keys, saved-data formats, access behavior, and deployment origins. Avoid data migrations or credential changes merely to remediate dependencies; verify compatibility before proposing publication.
