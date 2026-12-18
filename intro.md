# OpenRAE in two minutes

Suppose two teams ask an agent to restore a web service. One reports a recovery in four minutes.
The other reports twelve. Did the agents behave differently? Did one team start with a smaller database?
Did the first team stop its clock when the process started, before anyone could use the service?

**OpenRAE helps teams describe the same experiment in enough detail to repeat it.**
Its [Scenario Definition Language (SDL)](language.md) expresses an environment, the participants, what can change
and how to judge the result. A small scenario can describe only the starting environment.

## Read your first request

Here is part of a scenario. Read it like an order for equipment.

```yaml
nodes:
  web:
    type: compute
    os: linux
    resources:
      ram: 2 GiB
      cpu: 1
```

You have a Linux machine description. Can you tell which Linux image ran? How many machines were created?
Did the service recover?

**None of those answers follow from this excerpt.** The infrastructure section requests instances.
A backend selects resources within the allowed choices. A measurement tells you whether a user could reach the service.
Now ask both teams for the image, the instance count and the same service check.
Those three questions can change what you conclude from the times.

## Follow one specification

| When you need to… | Use | Keep |
| --- | --- | --- |
| Describe the initial world | [OpenRAE SDL](language.md) | The file, imports and validation result |
| Give the scenario to someone else | [An environment pack](pack.md) | Manifest, instructions, dependencies and origin |
| Provide a running environment | [LilRAE or BigRAE](ranges.md) | The actual image, configuration and readiness result |
| Explain a difference | [An experiment and its evidence](evidence.md) | Trial assignments, observations, failures and comparison rule |

You can stop after any row. A standards group can publish a [reference example](standards.md) without operating a lab.
A researcher can [inspect existing data](study.md#reuse-paired-traces) without installing a range.

[Validate the complete file →](scenario.md){ .md-button .md-button--primary }
[Find your use case](uses.md){ .md-button }
