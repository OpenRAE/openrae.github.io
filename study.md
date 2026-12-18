# Compare two versions of an agent

You are considering a shorter prompt for an agent that handles support tickets.
It costs less to send. Before you adopt it, you want to know whether the agent still resolves the same tickets.

Here is a small example you can adapt. The numbers are illustrative.

## Choose cases and decide what counts { #set-one-treatment-and-one-outcome }

Select five tickets with known solutions. Include at least one case where the correct answer is to ask a person for help.
Write down the expected outcome for each ticket before testing either prompt.

Give the agent 100 turns per ticket. Count a case as successful if the agent reaches the expected outcome within that limit.
Count a timeout as incomplete. If the record of what happened is missing, mark the result unknown.

## Give both versions the same starting cases

Run each ticket once with prompt A and once with prompt B. That gives you ten starts.
Randomize which prompt goes first for each ticket. Use the same model version, tools, permissions and starting data.

Restore the ticket queue and clear the agent’s memory between starts.
Otherwise, the second agent may find the ticket already closed or remember an answer from the first attempt.
[Check the episode rules](participants.md#episode-endings) if you cannot tell what survives a reset.

## Read a set of paired results

| Ticket | Original prompt A | Short prompt B |
| --- | --- | --- |
| 1 | Correct | Correct |
| 2 | Correct | Timed out |
| 3 | Timed out | Correct |
| 4 | Correct | Correct |
| 5 | Correct | Missing record |

On tickets 1 through 4, each prompt succeeded three times. Look at tickets 2 and 3.
The prompts solved different cases. If ticket 2 required escalation, find out why the shorter prompt missed it before changing the service.

For ticket 5, [request the missing record](evidence.md). Report that you could compare four of the five pairs.
This small exercise tells you which cases to investigate. It gives little basis for predicting a result across the entire queue.

## Estimate the number of runs

The [TechVault trial request](https://github.com/OpenRAE/rae/blob/main/examples/experiments/techvault-smoke-run.exp.yaml)
specifies five runs with sequential turns and a limit of 100 logical steps per run.
To find out how many finished, look for the run records.

For a larger design, count each choice that can vary independently.
In the [two-participant example](https://github.com/OpenRAE/rae/blob/main/docs/explain/reference/typed-factorial-example.md), each participant can use two models and two prompts.
That gives four choices per participant. The study also tests with and without a message relay.
You need 4 × 4 × 2 = 32 combinations. Repeating each twice requires 64 starts.

## Check the experiment files before scheduling { #join-the-inputs }

1. Open the pack’s `experiments/*.exp.yaml` file. Match the task ID and version to the corresponding `*.task.json`.
2. Check which scenario choices vary. The [TechVault example](https://github.com/OpenRAE/rae/blob/main/examples/experiments/techvault-variation-selection.exp.yaml) fixes one path and tries each listed host.
3. Find the requested observations in `*.capture.json`. Ask the lab operator which of them the system can collect.
4. Identify the lab software, machine images, model settings and clock you will supply. Record the versions.

If the task asks for a correct resolution but the lab records only that the ticket closed, revise the measurement plan first.
Keep the assignments with the [materials for a second lab](repeat.md).

<span id="hand-off-a-repeatable-attempt"></span>
<span id="reuse-paired-traces"></span>

If you already have results, [plan a repeat](repeat.md) or [analyze the paired Duels records](duels.md).
