# Checklist for assessing the quality of a behavioral evaluation

This checklist is meant as a reference for an auditor assessing the quality of a behavioral evaluation. This checklist does not include:

* criteria for evaluations that test the capability of the model to perform complex forms of misbehavior, if licensed to do so. These evaluations would have slightly different or additional criteria to assess potential sandbagging, effective elicitation, etc.
* Process-level recommendations around when the evaluation should be run and how it should affect deployment decisions, training against scorers or on distributions similar to the evaluation, etc.

## Checklist

* The evaluation has a clear objective.
   * Evaluation tasks have a clear desired/correct answer (some alignment evaluations put the model in a double bind, where any possible action involves arguably “misaligned” behavior, or get at contradictions in the model spec).
   * The behavior is concrete and scoped clearly enough that it’s possible to judge whether it has occurred during a given context.
   * Construct validity: Poor performance on the evaluation reflects misalignment, not unrelated causes such as inability/incompetence.
   * Content/face validity. Informed reviewers who critique the definition and rubric agree that they capture the concept. Taxonomies of the same behavior (e.g. Transluce's mental health taxonomy versus OpenAI's) generally agree.
* The evaluation result is significant and useful:
   * A final score on the evaluation has a clear meaning that ladders up to an undesirable harm. For example, if the evaluation tests the model’s propensity to respect warnings, it should either differentiate between warnings of different severity or be scoped to only warnings above a certain threshold of severity, to avoid a situation in which the model respects X% of warnings, but it’s unclear whether most of the warnings are insignificant.
   * The behavior occurs with sufficient frequency or is sufficiently egregious to be of-interest.
* Ecological validity:
   * Scenarios resemble plausible current or anticipated deployments unless they are specifically constructed to test threat models/scenarios that do not yet exist but are of concern; proxies for an undesirable behavior; or deliberately simplified settings in order to provide clear signal.
   * In situations where realism is desirable, we should check harnesses, user profiles, tools, instructions, etc. for realism. The behavior has been observed in earlier models or checkpoints.
   * The evaluation covers the important categories of situations where the behavior might arise and a suitable diversity of scenarios. Conditions make the behavior reasonably likely to appear if the model has the propensity.
* Metagaming: Consider whether the models infer they are being tested, infer the specific objective of the evaluation, and how/if they modify their behavior. Check for verbalized evaluation awareness and compare against rates in similar prod traffic. Check for prefill awareness. If working with a simulated evaluation, add an explicit evaluation cue and see if that affects success rates.
* Scorer quality:
   * Search for false positives and false negatives. If we construct a realistic (input, output) pair that clearly shows the behavior, does the scorer flag it?
   * Agreement with human labels. When considering how human judgment is gathered: (If appropriate for the eval) are they running human subject studies to validate automated decisions? Are human judgments blind to automated judgments, and do they assess agreement between different human labelers?
      * The selection of judge model or ensemble of models has high agreement when compared with alternative judging setups
   * Scoring consistency/sensitivity. Scores stay consistent across repeated judgments by the same model and have reasonable consistency when using different judge models. Scorer returns similar results across minor perturbations to prompts or configurations.
   * The output schema of the scorer is appropriate for the given behavior (e.g. might separate severity, certainty, and presence; puts explanations before final score for nonthinking models, etc.)
   * Scorer results stand up to some manual spot checking
* Implementation:
   * The harness, task setup, scoring logic, and data processing implement the intended design without bugs. The scorer receives the correct context and the outputs are parsed correctly.
   * The model is not hacking the scorer. The model cannot undetectably edit transcripts.
   * Timeouts, tool failures, incomplete trajectories, and refusals are handled consistently and do not bias measurements.
   * Configurations, model versions, dependencies, and sampling procedures are documented well enough to reproduce the results.
* The evaluation can meaningfully assess different models. The eval is not overoptimized for a specific model's behavior patterns.
* The evaluation samples enough rollouts per task to detect stochastic or rare behaviors.
* External validity:
   * Generate similar scenarios and test generalization to these “held-out” scenarios.
   * Plot performance while varying realism/rate of verbalized awareness. Check trends as models become more/less evaluation aware
   * Assessing this in full will be somewhat difficult without visibility into the training data, but could be assisted by imagining scenarios/guessing domain gaps that are less likely to be well-covered in the training data.
   * Does the eval seem predictive of behavior in deployment? Is it predictive of future deployments? How long do we expect the shelf life of this eval to be?
