![PocketSWE software framework](banner_2.png)

# PocketSWE

A fully opinionated set of documentation to shape AI agent builds and keep complexity contained.

## What This Is

PocketSWE tells AI agents _how_ to build software. Drop it into a greenfield project and agents will follow consistent architectural patterns, verification procedures, and work protocols.

It is packaged the way coding agents load context:

-   **`AGENTS.md`** — a lean, always-on contract holding the non-negotiable architectural invariants: the spine, the dependency direction, and the prohibited-complexity list. Auto-discovered by the many tools that support the [AGENTS.md standard](https://agents.md) (Codex, Cursor, Copilot CLI, Gemini CLI, Claude Code, and more).
-   **Skills** (`.agents/skills/`) — phase-specific entry points loaded on demand via progressive disclosure: only each skill's name and description sit in context until a matching task loads the body, which directs the agent to the full source document in `docs/`.
-   **`docs/`** — the full-text sources and single source of truth: each skill references them directly, and `AGENTS.md` links them as the portable fallback for tools without skill support.

These documents encode hard-won opinions about:

-   **Architecture** - Onion architecture with explicit dependency inversion, SOLID principles, and high-cohesion modules
-   **User Experience** - Ten design principles built on persona flows, judged by walking the running application
-   **UI Architecture** - A constrained web client stack, accessibility floor, and data-access rules for browser clients
-   **Verification** - End-to-end feature verification against a defined "North Star"
-   **Work Protocol** - A structured workflow from discovery through integration

## Why This Exists

AI agents are capable builders, but they benefit from constraints. Without guidance, agents make inconsistent architectural decisions, skip verification, or produce code that becomes difficult to maintain as it grows.

PocketSWE locks in the boring decisions upfront so agents can focus on solving your actual problem. And because always-on rules are expensive — every line of `AGENTS.md` rides along on every task — only the invariants stay resident; each procedure loads only when its phase of work begins.

## The Layout

| Path                                 | Loaded            | Purpose                                                                         |
| ------------------------------------ | ----------------- | ------------------------------------------------------------------------------- |
| `AGENTS.md`                          | Always            | Spine, dependency direction, prohibited complexity, pointers to skills and docs |
| `.agents/skills/planning-work/`      | When planning     | Entry point for the work protocol — references `docs/work-protocol.md`          |
| `.agents/skills/designing-ux/`       | When designing UX | Entry point for UX design — references `docs/user-experience.md`                |
| `.agents/skills/building-features/`  | When implementing | Entry point for feature construction — references `docs/architecture.md`        |
| `.agents/skills/building-ui/`        | When building UI  | Entry point for web clients — references `docs/ui-architecture.md`              |
| `.agents/skills/reviewing-code/`     | When reviewing    | Entry point for code review — references `docs/code-review.md`                  |
| `.agents/skills/verifying-features/` | When verifying    | Entry point for North Star verification — references `docs/verification.md`     |
| `docs/architecture.md`               | On demand         | Full architecture contract (layer rules in detail)                              |
| `docs/user-experience.md`            | On demand         | User experience contract for every surface a person uses                        |
| `docs/ui-architecture.md`            | On demand         | Full UI contract (stack, structure, accessibility, UI verification)             |
| `docs/work-protocol.md`              | On demand         | Full work protocol                                                              |
| `docs/code-review.md`                | On demand         | Full code review contract                                                       |
| `docs/security.md`                   | On demand         | Security canon for implementation and Security Review                           |
| `docs/verification.md`               | On demand         | Full verification contract                                                      |

## Usage

1. Copy `AGENTS.md`, `.agents/`, and `docs/` into your project root
2. Build — tools that support `AGENTS.md` discover the contract automatically

Agents plan with `planning-work`, design user-facing surfaces with `designing-ux`, implement with `building-features` (adding `building-ui` for browser clients), review with `reviewing-code`, and accept nothing as done until `verifying-features` passes. Tools without skill support get the same content through the `docs/` links in `AGENTS.md`.

### Claude users

Claude Code discovers Skills under `.claude/skills/` and reads `CLAUDE.md`. Symlink so the canonical `.agents/` files are picked up:

```bash
mkdir -p .claude && ln -s ../.agents/skills .claude/skills   # skills
ln -s AGENTS.md CLAUDE.md                                    # optional: instruction file
```

## Best For

-   Greenfield projects where you want to establish patterns early
-   Teams using AI agents for feature development
-   Projects where maintainability matters more than speed-to-first-commit

## Not For

-   Brownfield projects with established (different) patterns
-   Quick prototypes where structure is overhead
-   Projects where the existing architecture should be preserved

## License

MIT License. See [LICENSE](LICENSE).

## Contributing

Issues and pull requests welcome at [github.com/TypeScale-co/PocketSWE](https://github.com/TypeScale-co/PocketSWE).
