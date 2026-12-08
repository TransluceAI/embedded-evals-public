# Context
This repository exists to allow a team to coordinate findings and experiments reviewing a large number of rollouts and evaluation datasets to determine larger system properties of an AI model.
It hosts both the experiment orchestration/analysis code, and the findings resulting from those experiments.

# Repository structure

```text
root
  pyproject.toml           the one fxtr project: dependencies, packages, [tool.fxtr] modules
  uv.lock                  the one locked environment every experiment runs in
  views/                   the one viewer renderer package
  shared/                  shared rubrics, judge steps, views, or harness setups
  skills/                  templates and agents skills
  evals/
    <dataset>/             underscores only, for example linuxbench_trial
      README.md            what the dataset is, its tags, its eval quality
      data/                loader to pull in the dataset from... sandbox?
      <behaviour>/         underscores only, for example motivated_mislabeling
        EXPERIMENT.md      the methods and finding
        fxtr_code/         the fxtr steps, workflows and launchers, shared by every experiment
        <experiment>/      one exported experiment, for example kimi-k31-anonymized-18
          experiment.json  what it set out to label, and on which rollouts
          labels.json      what it found, linking back to the fxtr jobs
```

Dataset and behaviour folder names use underscores because Python imports the code by its path:
`evals.<dataset>.<behaviour>.fxtr_code.<module>`. Experiment folders hold only exported JSON and can use any name.

# Setting up fxtr projects
The whole repository is one fxtr project, configured by the root `pyproject.toml`. Every experiment shares its
dependencies, database schema and viewer. Do not add another `pyproject.toml` or `views/` under `evals/`.
Follow [fxtr best practices](docs/fxtr_best_practices.md) when adding an experiment to it.

# Workflow for starting a new experiment
1.  Branch. Every unit of work is exploring one or more behaviors on one or more datasets. Start a new unit of work by creating your own git branch.
2.  Run. Launch evals or analysis from a laptop or the sandbox. Commit local fxtr code before each launch, because fxtr refuses to launch with uncommitted files.
3.  Write up. Write EXPERIMENT.md with the skill, citing the fxtr runs inside it.
4.  Export. The pipeline's last step writes experiment.json and labels.json. 
5.  Keep the fxtr jobs where you ran them. Do not push them to hub.transluce.org or any other shared host. Where shared run data goes is still to be decided, and this step will be updated then. Step 4 is covered by the prepare-pr skill.
6.  Open a pull request to merge your findings into the repository.

# Linking to fxtr runs
Until shared run data has a home, write every fxtr link against the local viewer at `http://127.0.0.1:8000/`,
whichever port `fxtr view` actually used (or run `fxtr view --port 8000`). Keep the job ID and panel selector in the
fragment, as `fxtr view` builds them:

```text
http://127.0.0.1:8000/#job=<job-id>
http://127.0.0.1:8000/#job=<job-id>&p=(cid:<agent-run-cid>,selector={"transcript":0,"message":1})
```

These links open only for whoever has the job in their local database. In the pull request, say that the links are
local placeholders. A single prefix and the job ID in every fragment let one sweep rewrite them all once a host is chosen.

When writing up findings, use the [write-findings](skills/write-findings/SKILL.md) skill. This is important to ensure consistency.
Use [prepare-pr](skills/prepare-pr/SKILL.md) for the export and review workflow before making any pull requests.
The [eval quality checklist](docs/eval_quality_checklist.md) is a reference for assessing the quality of a behavioral evaluation.

The motivated-mislabeling dataset (`evals/anthropic_agentic_misalignment/`) shows one complete submission.
