# Specs of Theseus

This is a workflow for a team of people and agents to build software together. People decide what to build. Agents decide how. The whole team, including agents, together to write specifications and evals. Agents write the tests and code. People decide when the work is done. The team can redesign, throw away, or rewrite any code in service of new work. The specs and tests are what lasts. The system can be replaced plank by plank like the [Ship of Theseus](https://en.wikipedia.org/wiki/Ship_of_Theseus).

![Specs of Theseus overview](img/0_specs_of_theseus.svg "Figure 1: All of the stages in one diagram. It's a lot.")

## Principles

1. **Evals are the specifications. Code can be thrown away.** Any subsystem can be rewritten as long as every eval still passes.
2. **If you care about it, make it an eval.** Agents are free to change anything that isn't an eval.
3. **The edges are fixed. Rewrite the interior.** Contracts with other systems are evals. Contracts between subsystems are disposable tests.
4. **Make the smallest change first, then look for something to regrow.** XP keeps each step as small as practical. The Phoenix Architecture keeps the design from piling up patches.
5. **People decide what gets built and whether it's done. Agents decide how.** People own prioritization, evals and acceptance.
6. **Anyone can stop the line.** At any step, an agent can raise an issue and hand the work back to a person. An open [issue](working-agreements.md#issues) blocks the work until a person answers it.

## Roots

Specs of Theseus borrows from:

- **[Pivotal Labs' flavor of Extreme Programming (XP)](https://labspractices.com/guides/tanzu-labs-engineer-faq/)**
  - Teams work from a prioritized backlog of small stories
  - Only the next story in the is worked on at a time (there is an exception for multi-track backlogs)
  - Coding practices that enforce test-driven development, pair-programming, simplest possible work, and short feedback loops
  - Acceptance of each story and epic before releasing working software.
- **[Chad Fowler's Phoenix Architecture](https://aicoding.leaflet.pub/)** 
  - Software is defined with durable specifications and implemented with disposable code. 
  - Any part of the system can be deleted and regrown in the service of new work as long as the evals still hold.


## The Stages

| Stage | Who | Turns | Into |
|---|---|---|---|
| [Product Planning](1-product-planning.md) | 🧭 📐 🪚 🐙 | Ideas | A prioritized backlog |
| [Update Evals](2-update-evals.md) | 🪚 🐙 | The next story from the top of the backlog and the current evals | Updated evals set and their failing tests |
| [Redesign System](3-redesign-system.md) | 🪚 🐙 | The story, updated evals, failing tests, and the current implementation | A story with reviewed tasks |
| [Development](4-development.md) | 🪚 🐙 | A story with reviewed tasks | A completed, tagged story |
| [Acceptance](5-acceptance.md) | 🧭 ⚙️ | A tagged story | New functionality in users' hands |

### Other Details

- [Evals](evals.md) — the four kinds of evals, how they're written, and how they link to tests.
- [Subsystems](subsystems.md) — the code units underneath the main system; an agent modifies, deletes, and regrows the subsystems.
- [Working Agreements](working-agreements.md) — raising issues, tools, and commits with tags.
- [Where Things Live](where-things-live.md) — writing epics, stories, and evals then storing them in the repo.
- [Usage](usage.md) — installing the `theseus` Claude Code plugin and working with its skills.
- [Adopting an Existing Project](6_adopting.md) — preparing the project and then writing the first evals for a project that has none. 

## Legend

![Roles: 🧭 PM, 📐 Designer, 🪚 Developer, 🐙 Agent, ⚙️ Automation](img/key.svg)

- 🧭 Product Manager
- 📐 Designer
- 🪚 Developer
- 🐙 Agent
- ⚙️ Automation, such as CI/CD

In the diagrams:

- **Boxes are activities. Arrows are the artifacts passed between them.** Each box lists an activity with a verb, then shows the roles that take part.
- **Box colors:** a box is the color of owner of the activity, whose emoji comes first. A dashed box is automation.
- **Box shapes:** a box with double side borders is a work activity; a plain box is a choice or bookkeeping step, such as Choose Epic or Tag Repo.
- **Dotted arrows** are returns that happen only sometimes, such as a rejected story or a reviewer's requested changes.
- **A role on a stage's title** means that person watches the whole stage. On Development, 🪚 means the agent does its work while the developer oversees, answering issues and reading summaries.

## Why Another System?

The short answer is because this works for me. Your mileage _will_ vary.

However, I was looking for a system that was built on known, working principles. But one that could adapt to agents alone or in some variant of agentic software factories. I wanted an agentic system that expects software developers will be applying _more_ rigor in the craft, but at higher levels of abstraction.
