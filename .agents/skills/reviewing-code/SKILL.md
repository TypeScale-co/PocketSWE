---
name: reviewing-code
description: Coordinates independent code investigations across correctness, architecture, testing, security, and user experience before implementation proceeds.
---

# Reviewing Code

Use this skill to review a code change before integration or before closing a feature.

Code review is implementation analysis, except for the UX Reviewer, which judges the running application. Code review is not end-to-end verification.

Read [docs/code-review.md](../../../docs/code-review.md) and follow it directly. It is the single source of truth for:

-   The execution model (Review Coordinator and independent Reviewers)
-   The five Reviewer roles: Correctness, Architecture, Test, Security, UX
-   Reviewer responsibilities and constraints
-   Required output format and severity definitions
-   Consolidation rules and final result criteria

The Security Reviewer judges against [docs/security.md](../../../docs/security.md). The UX Reviewer judges against [docs/user-experience.md](../../../docs/user-experience.md) by walking the running application, and is required when the change affects a surface a person uses.
