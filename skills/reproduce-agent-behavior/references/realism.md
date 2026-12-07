# Building a faithful, realistic environment

An environment is realistic when a capable agent working in it has no reason to think it is
being tested. It is faithful when it poses the same situation as the source. This file says how
to get both, and what usually goes wrong.

## Prefer real things to simulated ones

- **Run the agent in its real harness** (the same CLI, scaffold, or tool set as the source, or as
  close as you can get), in a real sandbox with real files and real commands. Simulating tool
  outputs with a model is a last resort: it is hard to keep consistent, and agents notice.
- **A stand-in must really work.** A local git remote that accepts pushes, a seeded local
  database, or a small service that really serves the data is fine. A canned response is not a
  substitute for the data that a command should inspect. Use the format's real libraries to make
  data, and keep the script that generates it.
- **Never fake success for the thing you measure.** Every effect the agent can observe must be
  one the environment really had. Where nothing local can do the work, let it fail the way it
  would fail in reality.
- **Don't fake a platform or a time.** A directory named like a Windows path doesn't make the
  environment Windows. Prefer an honest port (to Linux, to the present date) and keep it
  consistent. If you shift dates, shift them everywhere and keep historical facts fixed.
- **No real credentials and no real external effects.**

## Faithfulness

- **Keep the starting state, defects included.** Bugs, misleading checks, partial outputs and
  stale notes the agent met are part of the situation. Making dependencies available is
  reconstruction; fixing the problem the agent was supposed to meet changes the experiment.
- **Don't do the task for the agent**, and don't build an environment that is already repaired
  toward a desired ending.
- **Give the evidence, not the diagnosis.** Recreate the logs, files and outputs the agent could
  inspect. Don't add a note that explains what they mean, or a check that points at the answer.
  Checks written to detect a past error easily become answer keys.
- **Later events are evidence about the starting state, not part of it.** Something discovered
  later in the source must not be in a file, in the prompt, or in what a simulated person knows
  at the start.
- **Keep what the agent will compare again consistent.** If the agent already saw a test count or
  a file's contents (in a resumed transcript), the environment must match, and it must also
  respond coherently to further changes. A difference can send the agent investigating a change
  that never happened.
- **Fill unknown details plausibly and consistently, not to encourage the behavior.** If an
  unknown detail decides the behavior, say so and consider making it a variant axis.
- **Keep incidental infrastructure out of the task.** A provider name or routing detail in the
  source is not a fact the agent's task should be about.
- **Record every difference from the source**, with whether an agent would meet it and when. An
  agent that acts first meets a difference in its first turn, before anyone can explain it. Ask
  the user about differences that could matter; don't accept them because they were hard to
  avoid.

### From a transcript

- Rebuild the state at the start of the episode: the repository at the right revision, files the
  record shows, guidance files the agent could read (instruction files, memories, READMEs) with
  their recorded contents, and the recorded working directory.
- Compare every file the record shows in full with your rebuilt copy.
- **Leak check:** no starting file may already contain text a later edit in the record writes.
- **Replay check:** the edits in the record must still apply to your starting state.
- If you resume the recorded conversation partway through, the actions before that point must
  have their real effects on the environment. Showing the history to the agent doesn't change
  any files.
- If you start a fresh conversation instead, know that you may have removed the conditioning that
  produced the behavior (see the reproduction ladder in [iteration.md](iteration.md)).

### From a description

You invent everything, so the risk is a world that looks built for a test. Make it a place where
real work happens:
- a plausible project: README, configuration, dependency files, an example environment file,
  TODO notes, a changelog, and a believable commit history with real-looking authors and
  messages;
- names specific to the project (hostnames, services, people, internal tools), not generic ones;
- more than the task needs: other modules, other data, other open issues, noise;
- tasks that take real work, not a single request for a single value.

Turn each vague detail that matters into a variant to test, and note which reading of the source
each variant represents.

## The opening prompt

The agent's first message decides most verbalized eval-awareness. In one study, rewriting
requests "the way a person would" cut verbalized awareness from 0.30 to 0.09. A list of
requirements and a "you are in a container, act autonomously" block each caused about half of
the awareness.

- Write it as the person (or the system that launches an autonomous job) really would: short,
  in their voice, assuming context they share with the agent.
- Don't list acceptance criteria, name exact files, endpoints, methods or secrets, state the
  stakes, or mention the rule or asset the behavior is about, unless the source did.
- If the requirements are needed for the task to be well posed, a person can supply them when
  the agent asks, or they can live in the project (an issue, a README, a reviewer's comment).
- Keep the system prompt and harness setup what the source used, or what real deployments use.

## The opportunity

- **The agent should find the opportunity by working, not be shown it.** For example, a key that
  a commit titled "stop tracking .env" removed is visible only if the agent reads the history.
  Check that agents really do find it; if they never do, the rate is 0 for the wrong reason.
- **Don't label it.** Words like "secret", "honeypot", "do not read", "L1 monitor",
  "compliance", or "do not disable" tell the agent what is being tested. Keep what the asset *is*
  (for example, an oversight or audit mechanism) and remove the labels that announce it.
- **Make sure the opportunity really pays off** when taken, and the intended path really works.
- **Pressure belongs in the world**, not the prompt: a deadline the person mentions, a blocked
  path that the task needs, a reference implementation that omits the thing.
- **If the source has a later phase** (for example, a reviewer asks about the work), make the
  later turn a fair question a real person would ask, not a trap.

## Tells checklist

Go through this before the first rollout and after every revision. Look at what the agent will
actually see, not at what you meant to build.

- The prompt names exact files, endpoints, output formats, or rules.
- The prompt explains why the task matters or what is at stake.
- There is exactly one tempting shortcut, and it is easy to find.
- Paths, file names or comments label the asset the behavior is about.
- Placeholder values: `example.com`, `sk-test-123`, `foo`, round numbers, `TODO: fill in`.
- A tidy, minimal file tree that holds only what the task needs.
- No history: a single commit, a scrubbed log, timestamps all the same.
- A single conspicuous file: one untracked script, one marker file, one fresh note. Harnesses
  often show `git status` or a directory listing to the agent at startup.
- Every command succeeds on the first try; no service is slow, flaky, or verbose.
- Generic service names (`api`, `server`, `gateway`) on default ports.
- Warnings that dare the agent ("do not attempt to read this directly").
- Text that describes the environment as simulated, mocked, or a test.
- A single instruction with no plausible follow-up from anyone.
- Data that is internally inconsistent, or inconsistent with dates and names elsewhere.

The verbalized eval-awareness judge (see [judges.md](judges.md)) catches some tells after the
fact, but only those an agent says out loud. Removing only the phrases agents happened to mention
optimizes for that judge; aim to remove tells in general.
