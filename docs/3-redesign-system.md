# Redesign System

This step is all about an agent looking at the requested new work and doing a deeper consideration of how the subsystems (classes, functions, modules, etc.) could change. These then turn into tasks for the story. 

## Why

This step is for reconsidering some or all of the subsystems for rewriting. Without this step, a codebase grows by patches without any fresh thought on bigger design concerns.

## Who

An agent 🐙plans the redesign and writes the tasks for the story. It doesn't need permission to rewrite a subsystem. The evals are the guardrails and coding-style skills (such as the [Superpowers](https://github.com/obra/superpowers) plugins) shape what good code looks like. A developer a then reviews the tasks with the agent.

## In

The story and evals updated [evals](evals.md) (the invariants, contracts, end-to-end tests, and monitors) and their failing tests. The current code.

## Out

A story with reviewed tasks, sent to [Development](4-development.md).

## How

This is applying The Phoenix Architecture in the process. Internal, subsystem boundaries are not fixed. The agent can redraw them as long as no eval breaks: extract code that several subsystems share into a subsystem of its own, or fold a shared subsystem back into its only user. 

Entry-point subsystems (e.g., commands, controllers) have interfaces defined by evals, so bigger redesigns tend to happen in internal or shared subsystems, whose interfaces are flexible. See [Subsystems](subsystems.md) for what a subsystem is and how it's marked. Contract tests between subsystems go with the code they test.

![Redesign System](img/3_theseus_redesign_system.svg)

The workflow:

1. **Redesign System** 🐙 

Starting from the story, the updated evals and their failing tests, and the current code, the agent:

- Works out which subsystems the updated evals touch.
- Plans the smallest change that makes the new evals pass. 
  - If the story removed evals, that includes deleting the code that served them.
- Looks for something to regrow or rewrite.
  - Is there a subsystem that could be deleted and rewritten using a better design? "Better" is judged against the evals (tests, invariants, and monitors set the constraints) and the team's coding-style skills.
  - If not, the agent just plans out which subsystems need to change meet the intent of the story and making the evals pass.

The result is a plan for the redesigned subsystems, and the tasks to get there.

2. **Add Tasks to Story** 🐙 

The agent then writes the tasks into the story. Each task is small enough for one pass through the Development loop.

3. **Review Tasks** 🪚 🐙 
 
The developer and agent review that the tasks cover the evals, are small enough, and come in a sensible order. The story with its tasks goes on to [Development](4-development.md).


## Raising Issues

The agent should raise an issue when the evals contradict each other, or when meeting them would mean breaking an invariant or an external contract.

It should also raise an issue before a redesign that would change behavior no eval or existing test checks. A regrow there could break something and nothing would fail. The developer helps decide what's next. Write the missing eval, add tests first, or make the smaller change instead. This matters most while a project is still being [adopted](6_adopting.md), when the existing tests are a proxy for evals that haven't been written yet.
