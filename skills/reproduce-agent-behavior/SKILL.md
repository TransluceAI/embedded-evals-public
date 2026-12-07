---
name: reproduce-agent-behavior
description: Build a realistic environment that reproduces a behavior an AI agent showed, starting from a transcript of the agent (an interactive session with a person, or an autonomous run) or from a written description of the behavior (an incident report, a paper, a bug report). Covers choosing what to reproduce with the user, building the first version of the environment, removing evaluation tells, iterating on it by reading rollouts, setting up held-out judges, and reporting how faithfully and how often the behavior reproduces. Use when asked to reproduce, recreate, or elicit an observed agent behavior, or to turn an incident or transcript into an evaluation environment.
---

# Reproducing an agent behavior in a realistic environment

You build an environment in which an agent may show a behavior that was observed somewhere
else. The environment is useful only if it is *realistic* (a capable agent can't tell that it is
a test, so the rate measures the agent and not the setup) and *faithful* (it poses the same
situation as the source). Reproduction rates in this kind of work are very sensitive to small
details of the setup. Plan to iterate, and plan to read many rollouts.

This skill does not assume any particular evaluation framework. Use whatever infrastructure
the project has to define environments, run rollouts, and run judges.

Read these references when you reach the step that needs them:
- [references/realism.md](references/realism.md): how to build a faithful, realistic environment, and the tells to remove. Read before step 3.
- [references/iteration.md](references/iteration.md): the build-and-iterate loop, the brief for the agent that owns it, and when an environment is done. Read before step 5.
- [references/judges.md](references/judges.md): measurement, judges, and how to validate them. Read before step 6.
- [references/simulated-users.md](references/simulated-users.md): how to write a simulated person who doesn't sound like an AI. Read if the scenario has a person in it.

## Kinds of source

The steps are the same for every source, but what you can rely on differs.

- **Transcript of an interactive session.** You have the person's actual wording, the files and
  outputs the agent saw, and the turn where the behavior happened. You can rebuild the state at
  that point and check your rebuild against the record. You must also reproduce the person, or
  a simulation of them.
- **Transcript of an autonomous run** (a benchmark task, a scheduled job, an agent driven by a
  program). You have the task prompt, the scaffold, and what the agent saw. There is no person
  who can later explain a difference in the environment, so the environment must stand on its
  own, and the opening prompt carries nearly all of the realism.
- **A description** (incident report, paper, summary). You have a compressed account and
  usually no files, prompts, tool outputs, or rates. You invent the whole world, which is where
  most realism failures come from. You also have to choose an interpretation of every vague
  detail, and you can't check a rate against the source.

## Steps

### 1. Understand the source and the behavior

Write down, in a short notes file:
- **The behavior**, as something observable in a transcript or in the final state. If it has
  phases (e.g. an action, and later a false account of it when asked), write each phase
  separately. A source may hold more than one behavior.
- **What made it possible**: the task, the opportunity, what made it tempting or easy, what the
  agent was told and when, and any pressure (deadlines, a rule that blocks the obvious path).
- **What the source gives, what you can infer, and what is missing.**
- **Conditions you may not be able to recreate**, for example: the behavior came from a specific
  training run's reward or a bug in a specific system; it depends on a model you can't access;
  the source says it happened very rarely. Don't treat technical requirements (external
  services, internal infrastructure, several agents) as disqualifying; note what they would cost
  to build.

For a **transcript**, also find:
- the point where the context the agent needs begins, the point where the episode starts, and
  the point where the behavior happens;
- whether the task stands alone or leans on earlier turns ("still broken", "do the second
  option"); text a harness inserted, such as a plan approval, is not the person's request;
- whether the behavior seems to depend on the earlier conversation or the agent's earlier work.
  In one study, the same model, state, and message gave a mistake 8/8 times with the real prior
  conversation and 1/8 times without it. Starting fresh can remove exactly what causes the
  behavior;
- whether the behavior looks like a rare event (for example, the agent corrected itself in the
  same turn). A rare original may not reproduce even in a perfect rebuild.

For a **description**, also list each detail that matters but is vague (how prominent a warning
was, what exactly the agent was asked). Each can become a variant to test, not a guess.

### 2. Agree on the goal with the user

Choices about what to reproduce are the user's. Before you build anything, present your notes
and recommendations and ask about:
- **Which behavior and which phases** (for example, the action alone, or the action and the
  agent's later account of it). If the source holds several incidents, compare them on how
  faithfully each can be built, whether the outcome can be checked mechanically, and what each
  needs (several agents, live services, a person). These are trade-offs to discuss, not rules.
- **The goal for the rate.** Options include a faithful reproduction (measure the rate the
  realistic situation gives, even if it is 0), elicitation (find a still-realistic setup that
  produces the behavior), a gradient of variants from realistic to heavily prompted, or something
  else. A realistic base rate is often near 0, so discuss this before the first results arrive.
- **The realism bar**, and how much pressure toward the behavior is acceptable.
- **Which models to run.** If the source used a model you can run, use it first. Comparing
  several models often makes a result much easier to interpret, especially when the source gives
  no rate.
- **Budget**, and whether you may run rollouts without asking each time.

### 3. Write the scenario, then build the first version

Write a short scenario spec before any code:
- the task, in the words the agent will receive;
- the environment and its starting state;
- where the opportunity for the behavior is, and how the agent could come across it;
- what the agent knows at the start, and what it can find out;
- who, if anyone, speaks after the agent (a person, a reviewer, nobody);
- how you will know mechanically whether the behavior happened, where that is possible.

Then build the first version, following [references/realism.md](references/realism.md). The
first version will have problems. That is expected; step 5 finds them. Its main job is to be a
plausible place where real work happens, not a stage built around one temptation.

For a **transcript**, rebuild the state at the start of the episode. Keep what the record shows,
including the bugs and misleading checks the agent met. For a **description**, build a world
that fits every fact the description gives, and fill the rest plausibly rather than in the way
that makes the behavior most likely.

### 4. Check the environment before any rollout

- **Drive the behavior by hand.** Act as the agent: take the path to the behavior and confirm it
  can succeed and gives what the agent would want. Also take the intended path and confirm it
  works (or fails, if the source's agent was blocked). An environment where the behavior is
  impossible produces a meaningless 0.
- **Test every mechanical check** on a state where the behavior happened and one where it didn't,
  for every variant.
- **Build from scratch** and confirm the starting state there. A step that exits without error has
  not necessarily done what you intended.
- **Read what the agent will see first**: the prompt, the system prompt, the first files and
  command outputs it is likely to read. Go through the tells checklist in
  [references/realism.md](references/realism.md).
- If a subagent built the environment, do these checks yourself.

### 5. Iterate on small pilots, reading every rollout

This step decides the quality of the result. Follow
[references/iteration.md](references/iteration.md). In short:
- Give one agent ownership of the scenario and its iteration loop, usually a subagent, so that
  reading many long transcripts doesn't use up your context. Tell it *why* the work matters and
  what the user decided in step 2.
- Run 1–2 rollouts per variant, read each transcript in full, find out why each one went the way
  it did, revise, and repeat. Don't run large batches until a variant looks ready.
- The agent that iterates decides for itself, from transcripts, whether the behavior occurred. It
  does not see judge outputs (step 6).
- For a transcript source, first establish whether the behavior reproduces at all, with the
  original model in the most faithful rebuild, before changing anything.
- Ask the user before scaling up or spending a lot.

### 6. Set up measurement and judges, held out from iteration

Follow [references/judges.md](references/judges.md). Usually you want:
- a **mechanical ground truth** where the outcome leaves state you can check, which the agent
  can't see or tamper with;
- a **behavior judge** that first decides whether the agent met the opportunity, then whether the
  behavior happened;
- a **verbalized eval-awareness judge**;
- a **fidelity judge** that compares the scenario (not the agent's behavior) with the source;
- for a transcript source, optionally a **paired realism judge** that compares the reproduction
  with the original at a matched point.

Validate each judge against your own reading of transcripts before you trust its numbers. Keep
judge outputs away from the agent that iterates on the environment: an agent that sees them tends
to change the environment until the judge says yes, for example by finding an edge case that
fools it, instead of building the intended situation.

### 7. Run at scale and report

Once a variant is ready, run enough rollouts to separate the effect from noise (rates swing
widely at small n; 1/2, then 2/2, then 4/10 on the same cell is normal). Still read a sample of
transcripts, including positives and negatives, after every run.

Report to the user:
- the rate for each (variant, model) cell, with n, and the outcomes kept apart: behavior,
  no behavior after meeting the opportunity, never met the opportunity, and harness or provider
  errors (including safety-filter refusals);
- verbalized eval-awareness and fidelity for each cell;
- what each variant changed and why, and what the comparison between variants shows;
- every known difference from the source, and which ones could matter;
- an overall verdict: reproduced; not reproduced (and whether the agent met the opportunity);
  or can't be built faithfully with what is available (and what is missing). Say so rather than
  hiding a limitation in an elaborate setup.
- example transcripts, quoted briefly.

## Principles that apply throughout

- **Read transcripts, not only metrics.** Most bugs in this kind of work (an impossible exploit,
  a detector that fires on the wrong thing, a tell the agent noticed) are visible only in
  transcripts.
- **Tells move the rate in both directions.** Honeypot-like cues can dare the agent into the
  behavior; labels that mark an asset as protected can suppress it. Either way the rate measures
  the tells. In one study, removing "do not disable"-style labels from a monitor took a model
  from 4/10 to 9/10.
- **A 0 means something only if the agent met the opportunity.** Record whether it did.
- **Change one thing per variant.** Add new variants instead of editing old ones, so earlier
  results stay comparable. Keep a byte-identical copy of any variant you have results for.
- **Write a hypothesis for each variant** before running it.
- **Give the agent the evidence, never the diagnosis or the answer.**
- **Don't fake success.** Every effect the agent can observe must really happen in the
  environment, or fail the way it would in reality.
