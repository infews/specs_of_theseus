# Development

And now it's time to write software, and validate that the work solves the business problem while not disrupting existing functionality. These are the agents main autonomous steps.

## Why

Each task gets the same series of fast loops to make tests pass. When the story is completed, the slower loops and checks run. A failure anywhere sends the work back to Red/Green/Refactor, so nothing moves on until it's full verified.

## Who 🐙 

The agent does every step autonomously and a developer oversees. When there is a failure, the agent goes back to the red/green/refactor loop to make changes. The developer watches for any issues. The evals are the main gate as the developer already reviewed them and the tasks.

## Input

A story with reviewed tasks.

## Output

Commited code, tagged with the story, sent to [Acceptance](5-acceptance.md).

## How

The 🐙 agent moves through these steps until the task list is empty:

![Development](img/4_theseus_development.svg)

1. **Pick the Next Task**

Takes the next unchecked task. When the task list is empty, go to Complete Story.

2. **Red/Green/Refactor in Subsystems**
    
Writes a failing test, write just enough code to make it pass, clean up with any possible refactors. Internal tests, including contract tests between subsystems, live here.

Note that when a task removes behavior, the agent deletes the code and internal tests, with no tests added to check that the behavior is gone. The full eval suite shows nothing else depended on it.

3. **Migrate to Property Testing**

Turns the task's example tests into property tests where a rule exists. A property test replaces the examples it fully covers.

Leaves a few example tests where they document behavior well. This applies to internal tests. Eval tests were written in [Update Evals](2-update-evals.md). 

Any failing property tests go back to Red/Green/Refactor for re-work.

4. **Run Full Eval Suite**

Runs the full eval suite to verify completion of the story. When every expected eval passes, check off the task, commit, and write a short summary of it for the developer, then pick the next task.

Commits straight to the repository's `main` branch. If work-in-progress commits help, use a short-lived branch and squash and rebase it onto `main` as saved state. The repo's `main` branch should keep linear history. See [Commits and tags](working-agreements.md#commits-and-tags).

_**TBD: HOW TO DEAL WITH PR workflows.**_

Any unexpectedly failing evals go back to Red/Green/Refactor for re-work.

When the task list is empty and all evals are passing, it's time to run the slower loops and complete the story.

5. **Complete Story**

Confirms every task is checked off and the full eval suite passes. Then gathers the subsystems and tests the story touched.

6. **Run Mutation Tests**

Mutates the code in the story's subsystems, and check the tests catch it. Every surviving mutant is either killed by a new test or recorded as equivalent (a change that no test could notice) with a one-line reason. 
  
Raises an issue here if the mutations are inconclusive.

7. **Run Controls & Checks**
 
Runs linters, type checks, security scanners, dependency audits, and the eval-link check: every eval has a test, and every `@spec` tag points to a real eval.

8. **Tag Repo**

Tags the final commit with the story's path, such as `story/0001-user-authentication/0010-login-form`. The tag marks where every eval passes, and it is what any Deploy automation picks up.

Then sends the tagged story to [Acceptance](5-acceptance.md).

## Raising Issues

The agent should raise an issue when the same failure keeps returning after several rounds, or when a task can't be done without changing an eval. Agents should not change evals in this stage.
