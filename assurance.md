# What an agent can infer

A supervisor flags some support tickets for private review. The analyst can see the queue but cannot see the flag.
Can the analyst still work out which tickets the supervisor marked?

## When a hidden label is obvious { #a-hidden-fact-and-an-observer }

Imagine the queue contains tickets 41 and 42, in that arrival order.
Ordinarily the system shows the oldest first. A flagged ticket always moves to the front.
The analyst knows the arrival order and knows that at most one ticket can be flagged.

If ticket 42 appears first, the analyst knows it was flagged. There is no other way for it to move ahead of 41.
Removing the flag from the screen left the ordering rule in plain sight.

Now suppose the queue always sorts by arrival time.
The analyst sees 41 followed by 42 whether the supervisor flagged 42 or left it alone.
From the order alone, the analyst cannot tell.

## What a proof must cover

Researchers call the second property **opacity**. For every allowed history where the secret is true,
find an allowed history where it is false and the observer sees exactly the same things.
That alternative history is a **witness**. One history with no such alternative defeats the claim.

The example considers one observer and only the queue order.
If the analyst also receives a notification, repeat the argument with that message included.
The [formal definition](https://github.com/OpenRAE/rae/blob/main/specs/formal/participant-semantics/participant-predicate-opacity.md)
asks whether an alternative is possible. It does not say how likely the observer thinks it is.

See the [research notes](https://github.com/OpenRAE/rae/blob/main/docs/research/participant-opacity/index.md) for what changes when participants share information.

## What to check in a running sandbox { #what-a-sandbox-evaluator-needs }

Now let an AI agent handle the queue. A sandbox limits what the agent can read, change or contact.
Even if the screen always shows tickets in arrival order, a file in the agent’s workspace could still contain the flag.

<span id="episode-endings"></span>

For each claim, identify an observation that could confirm or contradict it.

| Claim | Evidence to request from the operator |
| --- | --- |
| The agent receives only the permitted ticket fields. | Compare the permitted fields with [what reached the agent](participants.md#distinguish-sending-from-seeing). |
| The agent cannot read the supervisor’s files. | Inspect the actual storage mounts, permissions and independent isolation test results. |
| Only approved network connections are available. | Compare the deployed policy with observations from the approved test. |
| A new agent starts with no earlier ticket data. | Check [what survives an episode](participants.md#episode-endings) and inspect the next agent’s starting state. |

If nobody checked a channel, list it as untested. If the deployment cannot perform a required check, state that limitation.
These are different questions from the proof about ordering. Both matter to the [planned fellowship projects](uses.md#research-at-heron).
