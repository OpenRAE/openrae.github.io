# Formal claims and sandboxing

A reviewer can ask two different questions. What follows from the model?
What did the deployed system actually enforce? Answer each with the right evidence.

## A hidden fact and an observer

Imagine a participant sees a queue of tickets. A supervisor privately marks one for review.
Can the participant infer that mark from the order of tickets?

In an opacity argument, fix the observer, allowed executions and observation rule.
For each relevant case where the mark exists, find a permitted case without the mark
that produces an indistinguishable view. That second case is a **witness**.
If the marked ticket always appears first and no unmarked execution can produce that order,
the witness fails. Hiding the field alone would miss the leak through ordering.

The [participant predicate specification](https://github.com/OpenRAE/rae/blob/main/specs/formal/participant-semantics/participant-predicate-opacity.md)
states the precise conditions. The [research notes](https://github.com/OpenRAE/rae/blob/main/docs/research/participant-opacity/index.md)
explain their scope. A proof about that model covers only the channels and assumptions it includes.

## What a sandbox evaluator needs

Follow one ticket through the [participant control model](https://github.com/OpenRAE/rae/blob/main/docs/public/participant-control.md).

1. Record the world state and the fields this role may see.
2. Identify the authorized view. Compare it with the message delivered and the observation the agent received.
3. Check the compliance history for decisions about that message. Keep the supervisor’s private record separate.
4. Obtain independent evidence for the actual isolation controls, network policy, filesystem boundaries
   and reset behavior. Mark unmeasured channels as unknown and unsupported facilities as unsupported.

For example, a correct ticket view provides no evidence about files visible to the same process.
This distinction matters to the [two planned fellowship studies](uses.md).

## Episode endings

Read the [analyst shift fixture](https://github.com/OpenRAE/rae/blob/main/contracts/fixtures/sdl/participant-episode-policy-v1/valid/analyst-shift-episode.yaml).
Follow `ticket-closed` to completion, `shift-ended` to timeout and `queue-stalled` to truncation.
The policy carries memory across the boundary. An episode ending does not imply a fresh agent.
Record the end reason and reset policy before [comparing attempts](study.md).
