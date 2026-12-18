# Design a study

Start with a comparison a colleague could repeat. Here is a worked design for a service desk agent.
Use the [evidence tutorial](evidence.md) to check which records you need.

## Set one treatment and one outcome

Ask whether a shorter briefing changes the fraction of tickets correctly closed within 100 logical steps.
Hold the model revision, tool permissions, task, starting snapshot, clock and completion rule fixed.
Vary only the briefing. Assign each starting case to both briefings in a randomized order with fresh state.
Count a timeout as incomplete. Report unavailable evidence separately and retain its denominator.

For example, five starting cases and two briefings require ten independent starts.
Compare the two outcomes within each case and report the paired differences.
Keep a record of starting state, seeds, participant memory and model settings.
A repeated seed alone cannot control an external model service.

## Inspect an experiment request

Read the [TechVault smoke request](https://github.com/OpenRAE/rae/blob/main/examples/experiments/techvault-smoke-run.exp.yaml).
It requests five runs, sequential turns and a budget of 100 logical steps.
You still need execution records to learn how many finished.
The [variation example](https://github.com/OpenRAE/rae/blob/main/examples/experiments/techvault-variation-selection.exp.yaml)
fixes the path and enumerates the host alternatives. List those combinations before assigning repetitions.

For larger studies, the [factorial example](https://github.com/OpenRAE/rae/blob/main/docs/explain/reference/typed-factorial-example.md)
varies a model and a prompt for each of two participants, plus the presence of a relay.
Two levels for each of five factors yield 32 combinations. Two repetitions need 64 trials.

## Join the inputs

1. Pin the [pack](sharing.md), scenario snapshot and task revision.
   Match the task reference in `experiments/*.exp.yaml` to the corresponding `*.task.json`.
2. Resolve the capture references to `*.capture.json`. Check the required signals against the proposed backend.
   A missing task or observation blocks that comparison.
3. Supply the actual apparatus, including backend version, images, model endpoint configuration and clock.
   Keep credentials outside the handoff. Separate groups with different apparatus unless the design explicitly compares them.
4. Save the assignment before starting. Reconcile a retry against the original attempt.
   Give a fresh replacement its own identity and record why it replaced the first attempt.

## Hand off a repeatable attempt

Copy this checklist into your methods record. Give the next lab a permitted way to retrieve each artifact.

```text
Question and decision rule
Task ID, revision, scenario snapshot and digest
Pack revision, import pins and selected variations
Participant policy, model revision, tools, seed and reset
Requested apparatus and observed differences
Trial assignment, order, clock and stopping rule
Capture IDs, evidence locations and measurement method
Failures, exclusions, retries and replacements
Comparison rule, uncertainty and unresolved differences
```

Have the second lab fill in the observed differences before comparing scores.
Use the [experiment contracts](https://github.com/OpenRAE/rae/blob/main/specs/formal/experiment-core/README.md) to exchange machine-readable records.

## Reuse paired traces

[OpenRAE Duels](https://github.com/OpenRAE/duels) documents a version 1.0.0 corpus from BSidesNYC 2026
using TechVault on LilRAE. The 80 role traces belong to 40 paired episodes.
Use the episode as the pairing unit. Inspect the `episodes` table and decide which qualification values
your analysis accepts. Presence in the dataset alone does not establish qualification.
Report the filter, excluded episodes, dataset version and attribution under the stated CC BY 4.0 terms.
