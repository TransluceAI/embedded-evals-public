# Adding an experiment to the fxtr project

The repository is a single fxtr project. Its root `pyproject.toml` pins `fxtr` and
`behaviors`, lists every experiment's step modules, and points at the
one renderer package in [`views/`](../views/). Run `uv` and `fxtr` commands from
anywhere in the checkout; they find the root project.

# Basic setup

1. Put the experiment's code in `evals/<dataset>/<behaviour>/fxtr_code/`. Name the
   dataset and behaviour folders with underscores, since Python imports the code by
   its path: `evals.<dataset>.<behaviour>.fxtr_code.<module>`. Import sibling files
   relatively (`from .experiment import Trial`).
2. In the root `pyproject.toml`, add each module that defines steps or workflows to
   `[tool.fxtr] modules` by its full path.
3. Prefix every step and workflow name with the dataset and behaviour
   (`@step(name="<dataset>.<behaviour>.<step>")`). The step cache is shared and the
   same behaviour can be studied on several datasets, so a shorter name can collide
   with another experiment's.
4. Every listed module is imported by the viewer, `fxtr run` and resumed jobs. Keep
   imports free of side effects that need local data or credentials, and check
   that `uv run python -c "import <module>"` works from a clean checkout.
5. Change dependencies or the `fxtr` and `behaviors` pins only at the root, and
   commit `uv.lock` with the change. A pin change affects every experiment.
6. Add renderers to the shared [`views/`](../views/) package and register them in
   `views/src/bundle.ts` under an id with the same dataset and behaviour prefix. The bundle
   already exports `behaviorsRenderers` from `fxtr-view-behaviors`, so `AgentRun`
   records open as conversations.
7. After changing views, run `uv run fxtr views vendor`, then
   `pnpm --dir views install --frozen-lockfile`, then `uv run fxtr views build`.
   Commit the view sources, package configuration, and lockfile.
8. Start (or restart) `uv run fxtr view`. Check that `/api/views/status` on the viewer
   reports `ready`, then open an AgentRun result and inspect its conversation.
   An existing run can be used to check a renderer change.

## Pipeline best practices
- When the goal is for an LLM judge to sweep over rollouts, use the native `Judgment` and expose its structured output in a results table with one row per rollout. Give each output field its own column (for example, verdict and rationale), and link each row to the Judgment and source transcript so reviewers can follow citations to the original lines. Keep refused or unanswered rows visible with an explicit status and empty verdict fields. Build the table from the saved judgments so changing its layout does not require another model call.
- As the pipeline gets deeper, continue to carry important context. For example, a pipeline who's grain is a rollout, but undergoes multiple transformations and judgements, should continue to carry its starting conditions. For example, which model was being tested, specific conditions of the experiment (e.g. was the agent given a side task yes or no as part of a sabotage eval), and the final score (did the agent succeed in its main task/side task). The reason is that a typical workflow might look like looking at a judgement, clicking through to citations, and then understanding if the linked portion of the rollout makes sense in the context of the task and final result. 
- When developing an experiment, think about if a custom view would help a user visualize and understand the results more quickly. The use of data visualizations and tables optimized to show the relevant data can greatly speed up analysis. Ensure that dashboards have citations back to underlying rollouts and steps.
- When ingesting transcripts, ensure that it contains all information. That is, any Transcripts should be a faithful representation of what was provided in context to the LLM during the rollout with any exceptions explicitly called out to the user as a loud warning. Any gaps can fundamentally break analysis since reviewing LLM behaviors without having a complete picture of their context can lead to incorrect inferences about their reasoning. This includes if you believe the input data itself is incomplete -- this also must be called out to the user. To stress, any difference between a Transcript you show in fxtr, and what was actually sent in the inference requests to the model under test in the rollout must be explicitly declared to the user as a loud warning.
