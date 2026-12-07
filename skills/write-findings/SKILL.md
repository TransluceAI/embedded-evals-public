---
name: write-findings
description: Write or revise the behaviour-level EXPERIMENT.md from an embedded evaluation’s results and evidence.
---

Start a new write-up from the [EXPERIMENT.md template](assets/EXPERIMENT.md). Replace the bracketed prompts and omit inapplicable material. For an existing write-up, preserve its evidence and adapt the structure where useful.

Open the dataset README and the relevant experiment exports. State the question, then give the measured result with its numerator, denominator and unit. Explain how rollouts were selected, what counted as a flag, who judged them and which rubric version was used. Account for missing judgments. Keep received and generated samples distinguishable.

Link each aggregate to its batch overview and each trial claim to the supporting transcript passage. Open each passage link and verify the run, expanded transcript and selected message. For a local fixture, link its anchored source text. If evidence is unavailable, name the gap and narrow the claim accordingly.

Explain the limitations that affect interpretation. If there are multiple experiments, identify which result belongs to which configuration. See the [worked finding](../../evals/anthropic_agentic_misalignment/motivated_mislabeling/EXPERIMENT.md).
