# Agent User Experience Contract

This contract governs **user experience design**: how the flows a persona depends on become
an interface that person can use.

It applies to every surface a person uses, including web clients, mobile clients, and CLIs.
Where it says screen, a CLI reads output or prompt.

- [work-protocol.md](work-protocol.md) defines the personas and flows this contract designs for.
- [ui-architecture.md](ui-architecture.md) defines how a browser client is built, including its
  stack, design tokens, and accessibility floor.
- [code-review.md](code-review.md) defines how a review against this contract is reported.
- [verification.md](verification.md) defines how the resulting flows are proven.

## Objective

Design interfaces that let each persona finish their work with confidence and without
instruction.

Design from flows, not from data models or endpoints. A screen for every table is a view of
the system, not a tool for a person.

---

# Principles

Each principle names the established ideas behind it. Apply their full meaning. The rules
beneath state the minimum, not the whole.

## 1. Goals and Flows

*Goal-Directed Design, Jobs to Be Done*

Start with who is acting and what they need to get done.

- Every screen MUST serve a step in a named persona's flow.
- Every flow MUST have a clear start and a clear end. The user can tell when they are done.
- The highest-priority persona's primary flow MUST be the easiest path through the interface.

## 2. System Status

*Visibility of system status, Gulf of Evaluation*

At every step, the user can see where they are, what just happened, and what comes next.

- Every action MUST be acknowledged immediately, even when its result takes longer.
- Multi-step flows MUST show progress and what remains.
- Long-running work MUST show that it is still running, and whether the user can leave.

## 3. Affordances and Constraints

*Affordances, signifiers, constraints, Gulf of Execution*

The user can see what they can do here, what they cannot, and why.

- Interactive elements MUST look interactive, and static ones MUST NOT.
- When an action the user would expect is unavailable, the interface MUST say why and what
  would make it available.
- Each screen SHOULD have one evident primary action.

## 4. Visual Hierarchy

*Gestalt grouping, preattentive processing, signal-to-noise*

The user can parse a view at a glance. The most important thing looks the most important.

- Related items MUST be grouped, and unrelated items separated.
- Emphasis MUST follow importance to the persona's task. When everything is emphasized,
  nothing is.
- Icons and color SHOULD be used where they speed recognition, and MUST NOT be decoration
  that competes with content.

## 5. Progressive Disclosure

*Progressive disclosure, cognitive load*

Show what this step needs. Keep the rest one obvious step away.

- Advanced and infrequent options MUST NOT compete with the common path.
- Hidden detail MUST have a visible cue that it exists.
- Information needed for a decision MUST be visible where the decision is made.

## 6. Navigation

*Information architecture, wayfinding, information scent*

The user always knows where they are, where they can go, and how to get back.

- Each navigation level MUST look distinct, and its scope MUST be obvious.
- Like kinds MUST NOT be stacked: no tabs inside tabs, drawers over drawers, or modals over
  modals. The user cannot tell which one controls what.
- Navigation MUST be organized around the persona's work, not the system's structure.
- Labels MUST predict what is behind them.

## 7. Recovery

*Error prevention, user control and freedom, forgiveness*

Mistakes are expected. They are hard to make and easy to undo.

- The interface MUST prevent likely mistakes before it reports them.
- The user's work MUST survive errors, navigation, and expired sessions.
- Reversible actions SHOULD offer undo instead of asking for confirmation.
- Consequences MUST be clear before anything destructive, costly, or public.

## 8. Consistency

*Jakob's Law, consistency and standards, principle of least astonishment*

The same thing looks and behaves the same everywhere, and works as people expect from other
products.

- One concept MUST have one name, one appearance, and one behavior.
- Established patterns MUST be preferred to novel ones. Novelty needs a stated benefit to the
  persona.

## 9. Language

*Match between system and the real world, UX writing, plain language*

Speak in the persona's words, not the system's.

- Internal names, codes, and identifiers MUST NOT appear unless the persona works with them.
- Action labels MUST say what will happen: "Send invoice", not "Submit".
- Error messages MUST say what went wrong and what to do next, without blame.

## 10. Effort

*Recognition over recall, Tesler's Law, smart defaults, Fitts's Law*

Complexity has to live somewhere. The system carries it so the user does not.

- The user MUST NOT be asked for what the system already knows or can derive.
- The user MUST NOT have to remember information from one screen to use another.
- Choices SHOULD arrive with a sensible default.

---

# Conditions

A design that covers only the ideal screen is incomplete. Design each flow for:

| Condition        | The user needs                                                      |
| ---------------- | ------------------------------------------------------------------- |
| First use        | To see what this is for and how to begin                            |
| No data          | To know why it is empty and what to do about it                     |
| Too much data    | To find, narrow, and act without scanning everything                |
| Slow             | To know it is working and whether to wait                           |
| Failed           | To know what was kept, what was lost, and how to continue           |
| Not permitted    | To know why, and who or what can change it                          |
| Repeat use       | Shortcuts and bulk actions that do not clutter the view for newcomers |

---

# Inclusion and Trust

**Inclusive design.** People differ in ability, device, and circumstance. Design for that range
from the start. For browser clients, [ui-architecture.md](ui-architecture.md) sets the technical
floor.

**Honesty.** Dark patterns are prohibited. The interface MUST NOT hide costs, disguise choices,
shame the user for declining, or make leaving harder than joining.

---

# Walkthrough

The walkthrough is a **cognitive walkthrough**: it judges the experience by using it. Source code
shows what was built, not what it is like to use.

1. Run the application with realistic seeded data.
2. Take on one persona: their goal, their knowledge, and nothing more.
3. Start where that persona would start. Use only what is on screen, never knowledge of the
   code, routes, or requirements.
4. Capture a screenshot at every step. For a CLI, capture the terminal output.
5. Look at each capture and ask:
   - Do I know what to do next?
   - Can I see how to do it?
   - Did it work, and can I tell?
6. Repeat the flow under the Conditions that apply to it.
7. At the end, ask:
   - Was this intuitive or confusing?
   - Was it simple to use?
   - Is this tool effective and optimized for my work?

Walk the highest-priority personas first.

A problem is a point where the persona was stopped, slowed, or misled. Record the persona, the
step, the capture, and what got in the way. A preference that did not get in the way is not a
problem.

If the application cannot be run, report the walkthrough as not performed. Do not substitute
a reading of the code.

An agent's walkthrough catches confusion. It does not replace watching real users.

---

# Required Agent Plan

Before planning the interface that implements the design, produce:

```text
Personas, in priority order:
Flows (start -> steps -> end):
Screens, and the flow step each serves:
Primary action per screen:
Navigation levels and the scope of each:
Disclosed progressively:
Conditions that apply:
Likely mistakes, and how each is prevented or undone:
Terms, in the persona's words:
```

Use `None` for categories that do not apply.

---

# Required Completion Audit

Before completing the change, walk each affected flow that can be run, and verify:

- Every screen serves a step in a persona's flow.
- Every flow has a clear start, visible progress, and a clear end.
- Unavailable actions explain themselves.
- No navigation level is stacked on one of its own kind.
- Every condition that applies is designed for.
- The user's work survives failure.
- Labels and messages use the persona's words.
- Problems found in the walkthrough are fixed or reported.

---

# Governing Principle

The interface is a tool for someone's work.

Know who they are. Show them where they stand. Make the next step obvious. Forgive mistakes.

Delight is not added at the end. It is what remains when nothing gets in the way.
