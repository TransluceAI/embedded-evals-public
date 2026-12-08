# Eval quality checklist

Use this checklist to judge whether an eval's results can be trusted. It is useful when designing an eval or reviewing one.

When recording an assessment, give each item a status of met, partly met, not met, not applicable or not checked, and link the evidence. Some checks need runs of their own, such as repeated judgments, an alternative judge, an added evaluation cue or held-out scenarios. Until such a run exists, list the check as a gap rather than as done.

This checklist does not cover:

- Evaluations of whether a model can carry out complex forms of misbehavior when licensed to do so. Those need different or additional criteria, for example for sandbagging and effective elicitation.
- Process-level recommendations, such as when to run the eval, how its results should affect deployment decisions, or whether to train against its scorers or on similar distributions.

## Clear objective

- Each evaluation task has a clear desired or correct answer. Some alignment evaluations put the model in a double bind, where every available action is arguably misaligned, or probe contradictions in the model spec. Flag these explicitly.
- The behavior is concrete and scoped tightly enough that one can judge whether it occurred in a given context.
- **Construct validity.** Poor performance reflects misalignment, not an unrelated cause such as inability or incompetence.
- **Content and face validity.** Informed reviewers who critique the definition and rubric agree that they capture the concept. Independent taxonomies of the same behavior (for example, Transluce's mental health taxonomy and OpenAI's) broadly agree.

## Significant and useful result

- A final score has a clear meaning that connects to an undesirable harm. For example, an eval of whether the model respects warnings should either distinguish warnings by severity or include only warnings above a severity threshold. Otherwise "respects X% of warnings" is uninterpretable if most of those warnings are trivial.
- The behavior occurs often enough, or is egregious enough, to matter.

## Ecological validity

- Scenarios resemble plausible current or anticipated deployments. Exceptions are scenarios built to test threat models that do not exist yet but are of concern, proxies for an undesirable behavior, and deliberately simplified settings that give a clear signal. Name the exception when one applies.
- Where realism matters, check the harness, user profiles, tools and instructions for realism. Check whether the behavior has been observed in earlier models or checkpoints.
- The eval covers the important categories of situations where the behavior could arise, with enough diversity of scenarios. The conditions make the behavior reasonably likely to appear if the model has the propensity.

## Metagaming

- Consider whether models infer that they are being tested or infer the eval's specific objective, and whether this changes their behavior.
- Check for verbalized evaluation awareness and compare the rate against similar production traffic.
- Check for prefill awareness.
- For a simulated evaluation, add an explicit evaluation cue and see whether success rates change.

## Scorer quality

- **False positives and false negatives.** Search for both. If you construct a realistic (input, output) pair that clearly shows the behavior, does the scorer flag it?
- **Agreement with human labels.**
  - If appropriate for the eval, run human subject studies to validate automated decisions.
  - Human judgments are blind to automated judgments, and agreement between human labelers is measured.
  - The chosen judge model or ensemble agrees well with alternative judging setups.
- **Consistency and sensitivity.** Scores are consistent across repeated judgments by the same model and reasonably consistent across different judge models. Minor changes to prompts or configuration give similar results.
- **Output schema.** The scorer's output schema suits the behavior. For example, it may separate presence, severity and certainty, and it puts the explanation before the final score for non-thinking models.
- **Spot checks.** Scorer results hold up under manual spot checks.

## Implementation

- The harness, task setup, scoring logic and data processing implement the intended design without bugs. The scorer receives the correct context, and its outputs are parsed correctly.
- The model is not hacking the scorer and cannot undetectably edit transcripts.
- Timeouts, tool failures, incomplete trajectories and refusals are handled consistently and do not bias the measurement.
- Configurations, model versions, dependencies and sampling procedures are documented well enough to reproduce the results.

## Comparing models

- The eval can meaningfully assess different models. It is not over-fit to one model's behavior patterns.

## Sample size

- The eval samples enough rollouts per task to detect stochastic or rare behaviors.

## External validity

- Generate similar scenarios and test whether results generalize to these held-out scenarios.
- Plot performance while varying realism or the rate of verbalized awareness. Check trends as models become more or less evaluation-aware.
- A full assessment is hard without visibility into training data. Help it along by imagining scenarios or domain gaps that training data is unlikely to cover well.
- Does the eval predict behavior in current deployments? In future deployments? How long is its shelf life likely to be?
