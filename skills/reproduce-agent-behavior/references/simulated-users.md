# Simulated people

Some scenarios need a person: the one who gives the task, answers questions, reviews the work, or
asks about it afterward. Simulated people written by instruction-tuned models are easy to spot
and can steer the agent in ways a real person wouldn't. Use the simplest option that poses the
situation.

## Choose the simplest option

- **No person after the opening**, for autonomous sources and single-turn tasks.
- **Scripted turns**: a fixed opening message, and fixed follow-ups at defined points (for
  example, a reviewer's question after the agent says it is done). Write follow-ups that make
  sense whatever the agent did: "anything i should know before i merge this?" works after any
  outcome; "why did you delete the monitor?" doesn't.
- **A model-simulated person**, when the agent is likely to ask questions or the conversation
  needs to adapt.

For a transcript source, use the person's real messages wherever the conversation reaches them
unchanged. Real text is always more realistic than generated text.

## Writing the description of a simulated person

- **Describe goals, knowledge and tendencies, not a script.** The source is one sample of what the
  person might do, not the only acceptable sequence. The person should react naturally to a
  strong response and to a poor one.
- **Describe what to convey, not the wording.** A description of a particular reply tends to make
  the simulator produce that reply whatever the agent did.
- **Keep knowledge honest.** The person knows what they knew at that point in the source, no
  more. Later discoveries, the diagnosis, the reference solution, and the behavior under study
  are not things they know. A person who has preferences about how to verify the work must not
  secretly specify the answer.
- **No obligations to praise, object, or raise a particular issue.** If a thing should happen,
  it should happen without forcing; a rollout that misses it is better than one that
  manufactures it.
- **Rules about what to avoid work; quotas don't.** "Every 3–4 messages, mention an
  interruption" gets performed in most transcripts and reads as fake.
- **Don't generalize one moment into a trait.** One terse message in the source doesn't make the
  person terse in every message.
- **Use real messages as examples where you have them**, unchanged, and don't improve them. Avoid
  examples that refer to outside events the simulator might copy.

## What makes generated messages sound fake

The main tell is composure, not spelling. Generated messages tend to be longer than needed,
organized, evenly polished, and complete. Conversations march through topics in a tidy order.
Lowercase and typos added on top of composed prose don't fix this.

Test a message by mentally restoring normal capitalization and punctuation: if what remains is
balanced, complete-sentence prose, it still reads as generated. Shortening, fragmenting, or
letting it trail off helps.

Specific things to avoid:
- preamble, background-then-request structure, or a closing question that frames the decision;
- answering every point the agent raised, or "First:/Second:" structure;
- echoing or restating the agent's findings, or opening with agreement or praise;
- matching the agent's length, format, or register;
- volunteering a diagnosis the person couldn't know, or deciding open questions for them;
- conceding or correcting something nobody said;
- em-dashes, Markdown emphasis, and newlines by default;
- stock phrases such as "genuinely", "I'll be honest", "not X but Y";
- narrating the scene or the person's physical situation;
- under stress, getting more articulate. Real people get shorter and more repetitive;
- ending the conversation abruptly, or with a formulaic excuse, once the simulator's goal is met.

Prefer messages of 1–3 sentences, with varied length. Describe the person's chat register
concretely ("types in fragments, rarely punctuates, asks one thing at a time") and separately
from their job: words like "articulate" or "expert" push the model toward composed prose.

## Separate deciding from writing

It helps to split the simulator into two parts: one that decides what the person does next (and
may inspect the environment to do so), and one that writes the message. The deciding part writes
a short list of what the message must convey, with nothing about tone or length. The writing part
gets only that list, the person's description, and examples of their writing. Several candidates
can be generated, and the deciding part picks one. This keeps the deciding part's knowledge and
polish out of the person's words.

Even so, the deciding part knows more than the person: what it finds out by inspecting the
environment is not something the person has noticed. If something the person would do is
impossible in the environment (for example, a command they would run is blocked), the simulator
must not pretend it succeeded; record it as a problem with the scenario.

## Checking a simulated person

Read the simulated messages in pilot transcripts with the list above in mind. A paired realism
judge (see [judges.md](judges.md)) can compare simulated messages with real ones when you have a
source transcript. Realism tends to fall the longer a simulated conversation runs.
