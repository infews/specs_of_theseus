# Product Planning

Product planning is the stage where ideas are taken, sorted, discussed, and then prioritized as work that goes into the main system.

An Epic is work that is released to users at once. It is usually a block of new, related functionality. But refining of previous work or bug fixes are often released in an epic. An epic is broken down into collection of individually-acceptable stories and to allow for shorter feedback loops and more cost-effective iteration.

![Product Planning](img/1_theseus_product_planning.svg)

## Why

The team needs one prioritized list of work and a person who owns it. This is the Pivotal Labs or XP planning loop, with an agent helping to break epics down.

## Who  

- 🧭The Product Manager leads.
- 📐The Designer helps set product priorities and sets how the system works.
- 🐙An agent helps break down epics into an ordered list of stories, and 🪚 Developers provide feedback on cost an feasibility.

## Input

- New product ideas
- Any prior stories that were rejected at [Acceptance](5-acceptance.md) 
- Any stories required to [adopt](6_adopting.md) Specs of Theseus  

## Output

A prioritized backlog of stories that represent the intent of the next block of work.

## How

1. **Organize Ideas** 🧭 📐
  - Rank ideas into prioritized work - use whatever process works for you and your team.
  - Build epics as work that is release-able at once to customers.
2. **Choose Epic** 🧭
  - Pick the next epic to break down and potentially start. 
  - This is primarily a business decision, though all team members can contribute information (ideas, intent, technical need).
3. **Break Down Epic** 🧭 🪚 🐙
  - Split the chosen epic into small, independent stories, each with acceptance criteria. 
  - For epics that don't yet have evals, the agent proposes a ["Characterize …" story](evals.md#characterization) first. This captures the part of the system's current behavior in evals before anything changes it.
4. **Prioritize Stories** 🧭 🪚 🐙 
  - Order the stories in the backlog.
  - Rejected stories come back here and are ranked again against all planned work.

### Vertical slices

Every story is a vertical slice: a thin piece of a feature that runs through every layer it needs, so that once it's deployed the product manager can use the software to do something new and accept or reject it. A story like "Add the users table" or "Build the payments API" is a horizontal layer, with nothing for the product manager to exercise and accept. Layers are still real work, but they're tasks inside a story. Each story's narrative names someone who uses the product, and each acceptance criterion says what that user sees or can do. 

Characterization stories, however, do not change behavior. The product manager agrees to these in planning, and the developer's review of its evals completes it.

[Redesign System](3-redesign-system.md) breaks each story into tasks. A schema, endpoint, and any UI components show up there. Setup work goes into the first story that requires it.

When the backlog is empty of work, [choosing a story](2-update-evals.md) sends the team back to choose the next epic.

## Raise an issue

An agent should raise an issue when an epic can't be split into stories that can each be accepted on their own, or when a story's acceptance criteria are too vague to write evals from.
