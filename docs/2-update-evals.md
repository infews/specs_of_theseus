# Update Evals

Evals. Tests by another name (mostly). Specifically they are types of tests that verify that the system is working as expected. Since we care about test-driven-development, evals are updated early and run often throughout the work on a story. 

![Update Evals](img/2_theseus_update_evals.svg)

## Why

The [evals](evals.md) are the runnable specs. A new requirement starts by changing the evals before any design or code. This is test-driven development applied to the whole system rather than one function.

## Who

A developer 🪚 and an agent 🐙, together. The agent writes or updates the evals and the developer reviews them and recommends changes. Together they ensure the story is covered.

## Input

The prioritized backlog's next story and the [evals](evals.md). All of the invariants, contracts, end-to-end tests and monitors need to be reconsidered.

## Output

The story, its updated evals (any invariants, contracts, end-to-end tests, and monitors) and failing tests for each new or changed eval, reviewed by the developer and sent to [Redesign System](3-redesign-system.md).

## How

### Choose the Story from the Top of the Backlog 🪚 🐙

- When the work queue is empty, always pick the next story from the top of the backlog.
- If the backlog is empty, go back to [Product Planning](1-product-planning.md) to choose the next epic.

Never skip ahead in the backlog. If the story at the top of the backlog isn't ready to start, that's a planning problem. Fix the order of stories, not the choice.

### Update Evals 🪚 🐙 

The agent and developers start with the story and the current evals, and then:

- Review the story's acceptance criteria.
- Decide which evals it adds, changes, or removes 
  - When behavior is removed from the system, the associated evals and tests are deleted.
- Note anything the story depends on that isn't an eval yet. If it isn't encoded in an eval, an agent may change it later.
- Check that the updated evals don't contradict each other or existing invariants.
- Write a failing test for each new or changed eval, tagged with its `@spec` ID.
    - Ideally, use the test frameworks and languages the project already uses, store it the project's test directory. The developer and agent decide where. 
    - An invariant is a rule (e.g., "never", "always") so its test is a property test.

### Review Evals & Tests 🪚

The agent presents and the developer reviews the updated evals and their failing tests. This sets up test-driven development later in the process. 

The developer chooses how:
- **All at once:** The agent summarizes every eval next to its test and how the test fails now.
- **One at a time:** The agent shows each eval with its test code and expected failure in series. These can be at the CLI or in the editor.
  - Nothing is approved in bulk, so every eval and test gets a person's attention.

If the developer requests a changes go back to Update Evals. Once the developer is satisfied with all of the evals and tests, they are committed to the repo. Then the story, its updated evals and failing tests go on to the next stage: [Redesign System](3-redesign-system.md).

Writing and reviewing the eval tests here means the agent never writes the tests that grade its own work in the Development stage.

A ["Characterize …" story](evals.md#characterization) describes behavior the system already has. Its tests pass on first run rather than fail. This story skips Redesign System and Development. See [Adopting an Existing Project](6_adopting.md) for its steps.

The new or changed evals will fail at this point. That's expected. The next two stages make them pass.

## Raising Issues

Developers and Agents can raise an issue when it detects a problem. Like when the story depends on work that hasn't been completed or when the story conflicts with an existing eval. Or when a story adds no end-to-end eval: then the product manager will have nothing to try at Acceptance, so the story probably isn't a vertical slice.
