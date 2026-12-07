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
dependencies, database schema, viewer and hub project. Do not add another `pyproject.toml` or `views/` under `evals/`.
Follow [fxtr best practices](docs/fxtr_best_practices.md) when adding an experiment to it.

# Workflow for starting a new experiment
1.  Branch. Every unit of work is exploring one or more behaviors on one or more datasets. Start a new unit of work by creating your own git branch.
2.  Run. Launch evals or analysis from a laptop or the sandbox. Commit local fxtr code before each launch, because fxtr refuses to launch with uncommitted files.
3.  Write up. Write EXPERIMENT.md with the skill, citing the fxtr runs inside it.
4.  Export. The pipeline's last step writes experiment.json and labels.json. 
5.  Push the fxtr jobs to the fxtr hub, so others can open the transcripts behind the labels. Both 4 and 5 are covered by the prepare-pr skill.
6.  Open a pull request to merge your findings into the repository.

When writing up findings, use the [write-findings](skills/write-findings/SKILL.md) skill. This is important to ensure consistency.
Use [prepare-pr](skills/prepare-pr/SKILL.md) for the export and review workflow before making any pull requests.

The [motivated-mislabeling dataset](evals/anthropic_agentic_misalignment/README.md) shows one complete submission.
