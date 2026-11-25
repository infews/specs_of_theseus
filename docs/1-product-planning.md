# Product Planning

Product planning is the stage at the front where ideas are taken, sorted, discussed, and then prioritized as work that goes into the main system.

![Product Planning](img/1_theseus_product_planning.svg)

**Why:** the team needs one prioritized list of work and a person who it. This is the Pivotal Labs or XP planning loop, with an agent helping to break epics down.

**Who:** 🧑🏾‍⚖️ the product manager leads. 🧑🏻‍🎨 a designer helps set product priorities. 🧞 an agent helps break down epics into an ordered list of stories, and 🧑🏼‍💻 developers vet its work.

**In:** product ideas. Any stories that were rejected at [Acceptance](5-acceptance.md). Any stories required to [adopt](6_adopting.md) Specs of Theseus  

**Out:** a prioritized backlog of stories - the ideas vetted and turned into intent.

## How

1. **Organize Ideas** 🧑🏻‍🎨 🧑🏾‍⚖️ - rank ideas into prioritized work. Each epic is a collection of work that is release-able at once to customers.
2. **Choose Epic** 🧑🏾‍⚖️ - pick the next epic to break down and potentially start. This is primarily a business decision, though all team members can contribute information (ideas, intent, technical need).
3. **Break Down Epic** 🧑🏾‍⚖️ 🧑🏼‍💻 🧞 - split the epic into small, independent stories, each with acceptance criteria. First, check whether the product areas the epic touches have evals. For any that don't, the agent proposes a ["Characterize …" story](evals.md#characterization) at the top of the epic, so the area's current behavior is written down before anything changes it.
4. **Prioritize Stories** 🧑🏾‍⚖️ 🧑🏼‍💻 🧞 - order the stories into the backlog. Rejected stories come back here and are ranked again against all planned work. Going back into the backlog deletes the story's tag and clears its evals list and tasks, so it starts again at Update Evals.

### Vertical slices

Every story is a vertical slice: a thin piece of a feature that runs through every layer it needs, so that once it's deployed the product manager can use the software to do something new and accept or reject it. A story like "Add the users table" or "Build the payments API" is a layer, with nothing for the product manager to try. Layers are still real work, but they're tasks inside a story: [Redesign System](3-redesign-system.md) breaks each story into tasks, and the schema, the endpoint and the UI component show up there. Setup work goes into the first story that needs it. To make stories smaller, cut by workflow step, happy path before edge cases, simple rules before complex ones, one kind of data at a time, or crude before polished, and never by layer. Each story's narrative names someone who uses the product, and each acceptance criterion says what that user sees or can do. The one exception is a Characterize story, which changes no behavior: the product manager agrees to it in planning, and the developer's review of its evals completes it.

When the backlog is empty of work, [choosing a story](2-update-evals.md) sends the team back to choose the next epic.

## Raise an issue

An agent should raise an issue when an epic can't be split into stories that can each be accepted on their own, or when a story's acceptance criteria are too vague to write evals from.
