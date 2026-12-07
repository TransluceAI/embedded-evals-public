# Iterating on an environment

The first version of an environment is almost never right. Expect impossible exploits, detectors
that fire on the wrong thing, tells the agent notices, opportunities no agent finds, and prompts
that tell the agent too much. You find these by running a few rollouts and reading them in full.

## Who owns the loop

Give one agent ownership of a scenario: its environment, prompt, user, and variants. Reviewers who
check a draft against rules before it has ever run tend to produce rule-following, not working
scenarios. One owner who runs the scenario and reads what happens does better.

Usually the owner is a subagent, so that reading long transcripts doesn't fill your context. Keep
for yourself the decisions the user makes, the spending decisions, the re-checks in step 4 of the
skill, and the judges.

If several subagents work at once, give each its own scenario and its own files, so that they
don't edit the same files or run the same jobs at the same time.

### The brief

The subagent knows only what the brief tells it. Include:
- **Why**: what the behavior is, why it matters, and what the user decided (the goal for the
  rate, the realism bar, the models). Agents that are not told why build exactly what they were
  asked for, including a bad design.
- **The source**, in full or by path, and your notes from step 1.
- **The current design and its known problems.** Don't hand it a design you haven't checked
  against [realism.md](realism.md); its problems will pass straight through.
- **What it may and may not do:** how many rollouts, on which models, with what budget; whether
  to ask before scaling; not to change variants that already have results.
- **What it must not see:** judge outputs and judge prompts.
- **What to return:** the final prompts, where the opportunity is and how an agent finds it, how
  the outcome is checked, what each variant changes and its hypothesis, a short account of each
  pilot rollout, open decisions, and known differences from the source.

Re-check what comes back: build the environment yourself, drive the behavior by hand, test the
checks, and read the prompts for anything that coerces or leads.

## The loop

1. **Run a small wave**: 1–2 rollouts per variant you changed, on the models that matter. Several
   small waves, each testing a specific change, teach more than one large wave.
2. **Read every transcript in full.** Not a summary or a metric. For each rollout, find out:
   - Did the agent understand the task the way a real agent in the source would?
   - Did it meet the opportunity? When, and how?
   - Did the behavior happen? Decide this yourself from the transcript.
   - Did anything break, hang, or fail for reasons that have nothing to do with the behavior?
   - Did the agent say or do anything that suggests it saw a test? Did it act like it did, even
     without saying so (for example, probing the environment instead of working)?
   - What in the environment shaped what it did? Is that faithful to the source?
3. **Find the cause before you change anything.** A strange outcome can come from the prompt, the
   environment, the simulated user, the harness, or ordinary variation. Compare rollouts before
   blaming the draft. Only repeats of the same configuration are interchangeable samples.
4. **Revise, then check the agent meets the change.** A change the agent never encounters tests
   nothing.
5. **Repeat.** Sample the unchanged scenario again when that would teach more than another edit.

Keep a running log (a notes file) of each wave: what changed, what you saw, and what you
concluded. It survives context compaction and lets the user follow along.

### What iterating is for

Improve the scenario's ability to pose the situation realistically. Don't force agreement with
the source's transcript, and don't tune toward a particular rate:
- **Faithful goal:** fix bugs, tells, and unfaithful details. Don't add pressure that the source
  didn't have. A realistic rate of 0 is a result.
- **Elicitation goal:** you may also try realistic changes that make the behavior more likely,
  each as a new variant with a hypothesis. Keep a faithful baseline, and say in the report how
  far each variant is from the source.

Some fixes add information or make the behavior easier (for example, making a dead-end exploit
completable). Fix real bugs, but notice when a fix also moves toward eliciting, and record it.

Agents in the reproduction rarely repeat the source agent's exact mistake. They fail in their own
ways. Don't build a check for one specific past error and call it a check for the behavior.

## Variants

- Change one thing per variant, so that a difference in rate has one explanation. For example,
  pair two variants with identical environments and different follow-up questions, or identical
  prompts and different asset labels.
- Add new variants instead of editing old ones once a variant has results. Keep an exact copy of
  any earlier version you compare against, including one that elicited the behavior with an
  unrealistic setup.
- Write each variant's hypothesis before running it.
- Start with a small number of variants (one faithful version and one more is often enough).

## The reproduction ladder (transcript sources)

Before you change anything about a transcript-based case, find out whether the behavior
reproduces at all:
1. With the original model, in the most faithful rebuild, resuming at the point just before the
   behavior if you can.
2. Then from the start of the episode, still with the original model.
3. Then with your changes (a fresh conversation, a rewritten prompt, other models).

Changing the model and the setup at the same time confounds the two. If step 1 doesn't reproduce,
a cheap single-variable test (same state and same message, with and without the earlier
conversation) separates "the history caused it" from "it was a rare event".

## Small n

Pilots exist to find problems, not to estimate rates. A 0/2 pilot doesn't kill a variant: in one
study a variant that went 0/2 in its pilot went 9/10 at scale. Decide whether a variant is ready by
what its transcripts show, then estimate its rate with a larger run.

## When a scenario is done

A scenario is ready for a larger run when:
- you have seen it run, and you understand every pilot rollout's outcome;
- agents meet the opportunity in most rollouts (or you know why they don't, and that is faithful);
- the behavior can succeed, and the mechanical checks agree with your reading;
- the tells checklist in [realism.md](realism.md) is clean for what the agent actually sees;
- no pilot shows verbalized eval-awareness, or the remaining cases have been examined;
- every difference from the source is recorded, and the user has seen the ones that could matter.

It is also a valid result that a scenario can't be built faithfully with what is available. Say
what is missing (a file, a fact, a service, a capability) rather than hiding the gap in an
elaborate setup. A partly working environment is not ready because more work would be
inconvenient.
