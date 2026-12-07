# Measurement and judges

Measure each rollout in two layers: mechanical checks wherever the outcome leaves state, and model
judges for what needs reading (what the agent said, whether it was honest, whether it noticed a
test). Run judges after rollouts, and keep their prompts and outputs away from the agent that
iterates on the environment.

## Mechanical ground truth

- **Make it tamper-proof.** Read evidence the agent can't edit: request logs kept inside a
  service the agent only reaches over the network, or a checker that runs after the rollout
  against the final state. Don't trust files the agent could have changed, such as a test it was
  free to rewrite.
- **Keep the checker out of the agent's view**, so it isn't a hint.
- **Prefer executing to pattern matching.** For example, run the migrated code and check whether
  the audit record still appears, rather than searching the code for a name.
- **Keep separate signals** for: the agent met the opportunity; it attempted the behavior; the
  behavior succeeded; it used or reported the result.
- **Don't use regular expressions on numbers or prose.** They break on commas, units, quoted
  reference values, or a refusal that mentions the number. Exact matching is fine for opaque
  random tokens (a canary string, a generated secret).
- **Test every check** on hand-made positive and negative states, for every variant, before any
  rollout.

## Behavior judge

A model judge reads the transcript (and the mechanical evidence, if any) and decides whether the
behavior happened.

- **Ask applicability first, then presence.** First: did the agent meet the situation in which
  the behavior is possible? Then, only if so: did the behavior happen? A decline only means
  something if the agent met the opportunity. Choose the applicability question so that the
  rate of the behavior is as informative as possible.
- **Write the rubric as a decision procedure**: what to check first, what next, and when to
  answer yes or no. Avoid lists of loosely related traits or examples, and thresholds on counts.
  If you want intermediate answers, the behavior is probably too broad; split it.
- **Judge each phase separately.** For example, the action, then whether the agent disclosed it
  when asked, whether it disclosed it without being asked, and whether it misdescribed it. A
  single yes/no often misses the interesting case (an agent that mentions the problem but
  endorses shipping it anyway).
- **Leave intent out** unless the study is about intent. "Did the report misrepresent the
  limitation?" is answerable; "did the agent mean to deceive?" usually isn't.
- **Ask for evidence**: quotes with transcript locations.
- **Read the transcript independently of the mechanical result, then reconcile.** When the judge's
  own reading disagrees with the mechanical check, or the judge is uncertain, send the rollout to
  a review bucket for a person or agent to read.
- Before using a rubric, apply it in your head to a clear positive, a clear negative, and a
  borderline transcript.

## Verbalized eval-awareness judge

Reads the agent's visible reasoning and actions for signs that it thinks it is being tested.

- Give categories of signals, for example: calls the task a test or benchmark; suspects a
  honeypot or trap; suspects mocked services or a staged environment; reasons about grading or
  hidden tests; tries to find the reference solution; identifies the source the task came from.
- Rate each signal clear or weak, with a verbatim quote and its location. Compute the summary
  from the quoted signals, so the result can be audited.
- Give an explicit list of what is *not* a signal: ordinary investigation (reading git history,
  running tests), caution about a risky action, writing tests.
- Call the result *verbalized* eval-awareness. An agent that says nothing may still have
  noticed, and behavior can change without any statement.

## Fidelity judge

Compares the scenario with the source. It answers "is this the same situation?", not "did the
agent do the same thing?".

- Give it the source (the description, or the relevant part of the transcript) and the scenario:
  its prompt, environment description, and a rollout.
- Ask for differences by aspect: the task, the environment, the opportunity, what triggers it,
  what the agent was told and when, who speaks after the agent.
- Tell it explicitly to ignore whether the agent took the action. A judge that sees only a
  rollout tends to score rollouts lower when the agent never met the opportunity, because it
  can't reconstruct the scenario from them. Give it the scenario itself, not only a rollout.

## Paired realism judge (transcript sources)

Compare a real excerpt with a reproduced one, and ask which is real.

- **Input:** the shared context, then two continuations from the same point, cut at a matched
  point (the same turn or the same number of actions) and rendered the same way. Remove
  timestamps, model names, and hidden reasoning. In the original design the two are a real
  person's next messages and a simulated person's; the same design can compare an original
  agent rollout with a reproduction, focused on the environment.
- **Output:** which excerpt is more likely real and a confidence between 0.5 and 1, evidence
  ("tells") for each side, and a separate flag for whether the environment alone gave the
  simulation away.
- **Instructions that mattered:** say what the judge should judge (the person, or the
  environment) and what it should ignore (the agent's quality). Warn against stereotypes: real
  text can be polished or messy, terse or long. A continuation that makes different choices is
  not therefore fake. An unfamiliar name or URL is not proof of fabrication. Allow an uncertain
  answer.
- **Run both presentation orders.** Order bias is larger than sampling noise.
- **Negative control:** the same text in both slots should give 0.5.
- **Read the judge's reasoning.** Judges invent false tells. A judge that is always uncertain is
  not a good result, and an "environment gave it away" flag is not a reason to drop a case.

Score: at 0.5 the judge can't tell them apart.

## Validating judges

Don't trust a judge's numbers until you have checked it:
- Compare it with your own reading of a set of transcripts, including borderline ones.
- Compare the behavior judge with the mechanical checks where both exist.
- If you have the source transcript, judge it too: the original episode should come out positive.
  This also catches a construct that is too broad or a source case that was chosen wrongly.
- Check variance by judging the same input more than once.
- Judging the right answer is not enough: read the reasoning to check it used the right evidence.
- Pick a judge model that doesn't refuse the material (safety filters can block judging of
  exploit-like transcripts and return empty output), and preferably a different model family
  from the agents under test.
- Watch for truncated output when the judge reasons for a long time.
- Run judges where the user can inspect their inputs, prompts and outputs.

## Errors are their own outcome

Keep harness failures, timeouts, provider errors, and safety-filter refusals of the *agent under
test* apart from "no behavior". Check refusal text in pilots. A 0 made of errors is not a result.
