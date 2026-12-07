---
name: prepare-pr
description: Prepare an embedded-evals findings pull request, including experiment.json, labels.json, evidence checks and the review description.
---

Use the [Kimi export](../../evals/anthropic_agentic_misalignment/motivated_mislabeling/kimi-k31-anonymized-18/) for the export shape. Put both JSON files in the experiment directory. Record selection, selected and judged counts, labeller, rubric version, flag rule and source job in experiment.json. Mark an incomplete export explicitly.

Build labels.json from the actual judgments. Each row identifies the rollout, behaviour, value, labeller, source job and rubric version, and links to the evidence. Preserve typed values and stable rollout IDs. Document whether the export includes all judgments or only flags. Derive rates from judged counts even when a flags-only export is empty.

Parse both JSON files. Reconcile counts against distinct judged rollouts for each behaviour, check the flag total against EXPERIMENT.md and open the cited evidence. Check the staged diff for raw data and credentials.

Use the [PR template](../../.github/pull_request_template.md). Name the datasets and summarize the finding with a link to EXPERIMENT.md. For tooling-only changes, enter “N/A” under datasets and describe the change in the second field. Prepare the branch and description. Publish the PR when requested.
