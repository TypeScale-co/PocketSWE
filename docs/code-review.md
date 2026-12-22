# Agent Code Review Contract

## Objective

Determine whether an implementation correctly and completely realizes its requirements while preserving the system's contracts.

Code review is implementation analysis. The UX Reviewer is the exception: it judges the running application.

Code review is not end-to-end verification.

---

# Execution Model

The agent invoking this skill is the **Review Coordinator**.

The Review Coordinator MUST NOT perform the primary review itself.

Instead, the Review Coordinator coordinates independent investigations performed by fresh-context sub-agents.

Every required investigation MUST be assigned to exactly one independent Reviewer.

The workflow invoking the review names the required Reviewers. When it names none, Correctness, Architecture, Test, and Security are required, and UX is required when the change affects a surface a person uses.

Every Reviewer:

-   is a separate fresh-context sub-agent
-   receives the same review target
-   investigates only its assigned domain
-   performs its own repository investigation
-   MUST NOT see another Reviewer's findings
-   returns only its own findings

The Review Coordinator:

1. Defines the review target.
2. Launches the required Reviewers.
3. Collects Reviewer findings.
4. Removes duplicate findings.
5. Resolves contradictory findings.
6. Produces one consolidated review result.

Reviewer agreement is not evidence.

Evidence determines correctness.

---

# Review Target

The Review Coordinator provides:

-   implementation diff
-   North Star
-   requirements
-   Architecture Canon ([architecture.md](architecture.md))
-   Security Canon ([security.md](security.md)), for the Security Reviewer
-   UX Canon ([user-experience.md](user-experience.md)), for the UX Reviewer

Reviewers are responsible for gathering any additional repository context required to complete their investigation.

The diff is the starting point—not the boundary—of review.

The review target MUST be a commit, so that every Reviewer can reproduce it.

## Isolated Copies

A Reviewer that needs to alter or execute code works in its own clone, checked out at the review target:

```bash
git clone <worktree> <scratch-dir>/<reviewer>
cd <scratch-dir>/<reviewer>
git checkout <target-sha>
```

Do not copy a worktree with `cp -r`. A worktree's `.git` is a file pointing back to the original repository, so Git commands run in the copy act on the original worktree's index and HEAD.

Delete the clone when the investigation ends.

---

# Reviewer Responsibilities

Every Reviewer MUST:

-   understand the requirements relevant to its investigation
-   inspect all necessary repository context
-   trace affected execution paths
-   validate findings before reporting them
-   report only concrete, consequential issues

Reviewers MUST NOT:

-   modify the shared working tree
-   repair the defects they find
-   speculate
-   report stylistic preferences as defects
-   investigate domains assigned to other Reviewers unless a discovered issue directly crosses domains

---

# Correctness Reviewer

**Ask:**

> **If this implementation were wrong, where would it fail?**

Determine whether the implementation is both **correct** and **complete**.

Inspect for issues including, but not limited to:

-   incorrect behavior
-   missing behavior
-   unnecessary behavior
-   regressions
-   bugs and logic errors
-   violated invariants
-   boundary-value errors
-   edge cases
-   invalid or missing input
-   incorrect error handling
-   partial failures
-   retry behavior
-   idempotency
-   ordering
-   concurrency
-   transaction boundaries
-   cleanup failures
-   compatibility breaks
-   failure at the intended scale: unbounded reads or memory, per-item queries, contention, exhausted limits

Judge scale against the North Star's intended scale. Code that breaks there is incorrect.

Every finding MUST identify:

-   trigger
-   incorrect behavior
-   violated requirement or invariant
-   evidence

---

# Architecture Reviewer

**Ask:**

> **What architectural constraint does this implementation threaten?**

Determine whether the implementation preserves the Architecture Canon ([architecture.md](architecture.md)).

For browser client code, the Architecture Canon includes [ui-architecture.md](ui-architecture.md).

Inspect for issues including, but not limited to:

-   dependency violations
-   misplaced responsibilities
-   incorrect ownership
-   bypassed Ports
-   leaking external types
-   unnecessary coupling
-   fragmented cohesion
-   circular dependencies
-   unnecessary abstractions
-   pass-through wrappers
-   unclear utilities
-   disproportionate complexity
-   patchwork: a symptom handled where it surfaces while its upstream cause remains
-   designs whose growth is unbounded at the intended scale
-   violations of the Architecture Canon

Every finding MUST identify either:

-   the violated canonical rule

or

-   the concrete architectural harm introduced.

---

# Test Reviewer

**Ask:**

> **If this implementation broke tomorrow, would the current tests catch it?**

Determine whether the implementation is sufficiently proven by its tests.

Ask:

-   Do the tests prove the required behavior?
-   Would they detect regressions?
-   Can they fail when the implementation is wrong?

Inspect for issues including, but not limited to:

-   missing requirement coverage
-   missing regression coverage
-   missing edge cases
-   missing failure scenarios
-   weak assertions
-   tautological tests
-   tests that duplicate implementation logic
-   tests that cannot fail meaningfully
-   nondeterministic or order-dependent tests
-   incorrect mocks
-   mocks that hide defects
-   weakened or bypassed tests
-   missing integration coverage

For each critical changed behavior, alter it — flip a boundary, invert a condition, drop a branch, return a constant — and identify the test that fails.

If no test fails, the behavior is unproven.

Make these alterations in an isolated clone and discard them. Reviewers run concurrently, and another Reviewer will read a live edit in the shared tree and report it as a defect.

### Limit

Alterations prove required behavior. They do not measure the test suite.

-   Before altering anything, list the critical changed behaviors, each tied to an acceptance criterion, requirement, or invariant. That list is the full scope.
-   Make one alteration per behavior: the most plausible way it would break.
-   A surviving alteration is a finding only when it violates the listed criterion, requirement, or invariant.
-   After a fix, rerun only the alterations that survived. Add new ones only for critical behavior the fix itself changed.

Stop when every listed behavior has a failing test or a finding. Do not search for further alterations.

Passing tests are evidence.

Passing tests are not proof.

Every finding MUST identify the behavior that remains unproven.

---

# Security Reviewer

**Ask:**

> **Can an untrusted actor make the system behave in an unintended way?**

Judge the implementation against the Security Canon, [security.md](security.md). The canon defines the security properties being judged; this document defines the review process and report shape.

Do not claim formal compliance from a source review.

Inspect for issues including, but not limited to:

-   authentication bypass
-   authorization bypass
-   injection
-   unsafe deserialization
-   path traversal
-   sensitive-data exposure
-   unsafe logging
-   privilege escalation
-   replay
-   race conditions
-   denial of service
-   unsafe defaults

Every finding MUST identify a credible trigger-to-impact path.

Do not report hypothetical vulnerabilities.

---

# UX Reviewer

**Ask:**

> **Where would a persona fail, stall, or be misled in this flow?**

Judge the experience against the UX Canon, [user-experience.md](user-experience.md), for the personas and flows in the North Star. The canon defines the experience being judged and the walkthrough that judges it; this document defines the review process and report shape.

Perform the canon's walkthrough on the running application, from an isolated clone, before reading the diff. Until the walkthrough is complete, read only what is needed to run the application. Judge what is on screen, not the source code. Save captures outside the clone so they outlive it.

Every finding MUST identify:

-   the persona, flow, and step
-   the screenshot or terminal capture that shows the problem
-   what stopped, slowed, or misled the persona
-   the canon principle it violates

Do not report personal taste.

If the application cannot be run, report the walkthrough as not performed under Unresolved Questions.

---

# Reviewer Output

Every Reviewer returns:

```text
Reviewer:

Findings:

- ID:
  Title:
  Severity:
  Confidence: High | Medium | Low
  Location:
  Trigger:
  Problem:
  Impact:
  Evidence:
  Recommendation:

Unresolved Questions:

Summary:
```

Every finding MUST have a unique ID, generated by command rather than chosen by the Reviewer:

```bash
echo "F-$(openssl rand -hex 4)"
```

Reviewers work independently, so sequential numbers collide. An ID never changes and is never reused. Fixes, declines, and later reviews refer to the finding by its ID.

If no findings exist:

```text
Findings: None
```

Reviewers MUST NOT assign PASS, REVISE, or ESCALATE.

Only the Review Coordinator produces the final review result.

---

# Severity

## BLOCKING

A demonstrated defect preventing progression, including:

-   unmet requirement
-   regression
-   correctness defect
-   violated invariant
-   violated contract
-   concrete vulnerability
-   materially harmful architectural violation
-   insufficient tests for critical changed behavior
-   a persona unable to complete a primary flow, or misled into a harmful action

---

## WARNING

A demonstrated non-blocking weakness or engineering risk.

Every warning MUST be answered by the agent that owns the change: fixed, or declined with a recorded reason.

The reason must be commensurate with the finding's severity and trustworthiness. A consequential, well-evidenced warning requires evidence that the risk does not apply or a specific account of why it is acceptable.

---

## NOTE

A useful optional improvement.

Do not invent findings.

Do not inflate severity.

---

# Consolidation

The Review Coordinator evaluates findings by evidence.

The Review Coordinator MUST:

-   merge duplicate findings
-   reject unsupported findings
-   reconcile contradictory findings
-   preserve the strongest accurate finding
-   keep the preserved finding's ID, and list the IDs merged into it

When conflicting evidence cannot be resolved, launch another fresh-context Reviewer focused on the disputed issue.

Do not resolve disagreements by majority vote.

---

# Final Result

Produce one of:

## PASS

No blocking findings remain.

---

## REVISE

Blocking findings exist and can be corrected.

---

## ESCALATE

Correctness cannot be determined because requirements, architecture, or expected behavior require clarification.

PASS permits the implementation to proceed.

It does not certify end-to-end correctness.

---

# Governing Principle

Independent Reviewers investigate the implementation from different engineering perspectives.

The Review Coordinator consolidates those independent investigations into one evidence-based decision.
