# Repeat a published experiment

Before starting a repeat, decide what would make the original result comparable with yours.
For the [ticket experiment](study.md), the question is whether changing the prompt affects the same agent on the same cases.
Switching model versions at the same time would leave two explanations for any difference.

## Request the original materials { #hand-off-a-repeatable-attempt }

Ask the first lab to fill in this list. Give the second lab a way to retrieve each item it has permission to use.

```text
Question and rule for counting success
Scenario and pack versions, source digests and imported files
Starting data and selected variations
Task ID, expected results and case assignments
Model revision, prompts, tools, permissions and memory policy
Lab software, machine images, clock, time limit and seeds
Observations, measurement code and versions
Runs excluded or replaced and the reason for each
Access contact for restricted material
```

If a private dataset is unavailable, ask whether the authors have a public substitute.
State which part of the original claim you can test with it.

## Record what your lab actually ran

Record the versions you obtained alongside the versions you requested. Note each difference before looking at the results.
The same random seed cannot guarantee identical replies from an external model service.

If a request times out, check whether the lab started the trial.
A retry may return the same attempt. Count that attempt once.
Give a replacement its own ID and link it to the original failure.

## Explain a difference in the results

Consider a case where your agent takes 105 turns and the original took 95.
With a limit of 100, the new attempt times out. Raising the limit to 110 answers a different question.
Report that additional test separately and keep the original timeout in your comparison.

The [experiment specifications](https://github.com/OpenRAE/rae/blob/main/specs/formal/experiment-core/README.md)
describe the records for exchanging trial assignments, observations and results.

## Write the methods and data availability statements

Start with the [software citation](https://github.com/OpenRAE/rae/blob/main/docs/public/citation.md). Include the pack and dataset citations where relevant.
Adapt this example to the records you actually have.

> We ran both prompts on the same five tickets with [model revision] in [lab version].
> We reset the queue and agent memory before each run. We allowed 100 turns per ticket.
> We could verify four pairs. One record was missing, so we excluded that pair from the paired comparison.

Tell readers where to find the scenario, expected answers and measurement method.
For restricted records, name the access process and what an independent reviewer can inspect.
Keep private prompts, credentials and case data out of public supplements.
