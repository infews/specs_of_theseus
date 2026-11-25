<!-- Generated from skills/specs-of-theseus/references/project-layout.md by bin/sync-skill-references. Edit the original, not this copy. -->

# Project layout

Everything lives in the project's repo.

```
docs/
  epics/
    0000-epics.md                  # index of all epics, in priority order
    0001-user-authentication.md    # an epic
    0001-user-authentication/      # its stories
      0010-login-form.md
      0020-password-validation.md
  evals/
    auth.md                        # one file per product area
    cart.md
```

- **Subsystems** are marked in the code with `@subsystem` comments. See `subsystems.md`.
- **Eval tests** live under the project's test directory (`test/`, `spec/`, `tests/`…), tagged with `@spec`. Never in a new top-level folder. See `evals.md`.
- **Tool commands** live in the project's `CLAUDE.md` or `AGENTS.md`. See `working-agreements.md`.
- **Story tags** live in git: `story/0001-user-authentication/0010-login-form`. A tag means "ready for acceptance"; a rejected story's tag is deleted.

**Don't wrap lines.** In every file you write under `docs/` (epics, stories, evals, issues, notes), each paragraph, list item and eval is one line, however long. Never insert newlines to fit text to a column width: editors and viewers wrap text to fit the screen. Newlines only separate paragraphs, list items, headings, table rows and code. When you edit a paragraph that is already hard-wrapped, join it back into one line. An eval's long message on the line below it is not wrapping; it's a separate line by design (see Eval files).

## Epics

Named with a 4-digit number and a short slug: `0001-user-authentication.md`. Each new epic is added as a link to the list in `0000-epics.md`; the order of that list is the order of the epics.

```markdown
# User Authentication

## Vision
What's the goal? What problem are we solving, and for whom?

## Context
Why now? What background does the team need?

## Scope
### In Scope
### Out of Scope

## Success Criteria
How will we know the epic is done, from the user's point of view?

## Dependencies
Anything this needs that doesn't exist yet — other teams, services, data.

## Open Questions
Anything unresolved. Issues raised during epic breakdown go here.

## Resulting Stories
- [Login form](0001-user-authentication/0010-login-form.md)
```

When a story is accepted, check it off or strike it through in **Resulting Stories**. A "Characterize …" story is checked off when its evals are committed; it has no plan or tag (see "Characterization" in `evals.md`).

## Stories

Stored in a folder named after the epic, numbered in steps of 10 — `0010`, `0020`, `0030` — so stories split out or discovered later can slot in between. The numbering is the priority order within the epic.

````markdown
# Login Form

## Narrative
As a [role], I want [goal], so that [benefit].
<!-- The role uses the product: never "a developer" or "the system". -->

## Acceptance Criteria
<!-- Each Then says what the user sees or can do, so the PM can check it on working software. -->
```gherkin
Feature: Login form

  Scenario: Successful login
    Given a registered user
    When they submit valid credentials
    Then they see their dashboard
```

## EARS Specifications
- `AUTH-E2E-001`
- `AUTH-INV-002`

## Implementation Plan
- [ ] Extract session handling into its own subsystem
- [ ] Add the login form

## Issues
````

Each section belongs to a stage:

| Section | Filled in by |
|---|---|
| Narrative, Acceptance Criteria | Product Planning (epic breakdown) |
| EARS Specifications — IDs of the evals the story adds, changes or removes | Update Evals |
| Implementation Plan — a plain checklist of tasks | Redesign System; checked off in Development |
| Issues | any stage |

## Eval files

One markdown file per product area in `docs/evals/`, grouped by kind. Each eval is one list item: its ID, then its EARS text. A monitor that can only run in production says where it's configured.

```markdown
# Cart

## Invariants
- `CART-INV-003`: The system shall never allow a cart total below zero.

## Contracts
- `CART-CON-001`: When the payments API returns a decline, the system shall leave the order unpaid.

## End-to-end

### Removing items
- `CART-E2E-001`: When a shopper removes the last item, the system shall show an empty cart.
- `CART-E2E-004`: When a shopper removes an item, the system shall update the total.

### Checkout errors
- `CART-E2E-002`: If the shopper's card is declined, then the system shall show:
  `Your card was declined. Try another card or contact your bank.`

## Monitors
- `CART-MON-001`: The system shall add an item to a cart within 200 ms at p95.
  - Monitor: `config/monitors/cart.yml`
```

**Group a long kind by situation.** Once a kind has more than about eight evals, split it with `###` headings named for the command, flow or situation the evals share: "Removing items", "Name collisions", "When the source is missing". A reader should find the evals for a situation by skimming headings. Put a new eval in the group it belongs to, or start a group when none fits. Regroup when a group grows past about a dozen evals or stops making sense. Moving evals between groups doesn't change their IDs.

**Numbers follow the ID, not the page.** With groups, evals aren't in number order down the page, so the next number is the highest in the area and kind plus one, wherever the new eval goes. Search the file for the highest; don't read it off the last line.

**Put a long quoted message on its own line.** When an eval ends with an exact message longer than about 60 characters, end the eval's line with `:` and put the message on the next line, indented two spaces and in backticks, as `CART-E2E-002` does. Nothing else continues onto a second line: the condition and response stay on the eval's line, so a search for the ID still shows what the eval says. When you search for an eval by ID, include the line after it (`grep -A1`) so you don't miss its message.

When an eval is retired, delete its line (and its message line, if it has one) and its tests. Never reuse an ID.
