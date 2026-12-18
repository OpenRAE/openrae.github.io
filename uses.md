# Applications and projects

Start with the decision you need to make. Each example leads to a task you can try.
The project history below combines public records with accounts from the OpenRAE maintainer.

## Where the language came from

**Heron AI Security Research Fellowship, cohort 1, early 2026.** The SDL grew out of work on
reproducibility in AI research. The problem was practical. A model name and a score leave out
the world an agent saw and the conditions under which it acted.
Read the [early environment proposals](https://github.com/Heron-AI-Security/agent-environments)
and the [research lineage](lineage.md).

**Cohort 2.** The team used OpenRAE to study purple-team agents.
To ask whether two agents faced comparable conditions, [design a study](study.md)
and [follow a measured result](evidence.md).

**Cohort 3.** The [Heron fellowship directory](https://www.heronsec.ai/researchfellowship)
lists two projects of interest. The project teams plan to use OpenRAE SDL in both.

- Igor Krawczuk’s **formal-eval** will explore which security guarantees researchers can formalize from specifications.
- Dhivya Chandramouleeswaran and Brad Edwards’ **agent-sandboxing** will study agentic sandboxing.

Read [formal claims and sandboxing](assurance.md) for what a specification can establish
and the additional evidence needed from a running system.

## Decisions from practice

The maintainer reports the following uses. These accounts describe applications.
They supply no independent performance measurements or customer data.

| Setting | Question to bring to the Hub | First task |
| --- | --- | --- |
| Post-incident review | Teams cloned customer environments after breaches. Would another recovery order have changed the outcome? | [Compare two recovery plans](operations.md) with a fictional service |
| Agentic co-hacking CTFs | Organizers specified and ran events for over 600 participants. How does a team get a consistent starting point? | [Rehearse the event](events.md) and check who handles resets |
| Startup operations | A small technology company specifies and runs its IT infrastructure with OpenRAE. What changes if we increase capacity? | [Preview an infrastructure change](operations.md#read-a-change-plan) before any deployment |
| Regulation and industry | Regulators and industry groups are considering the approach. How can two vendors interpret a rule consistently? | [Publish a clause and reference example](standards.md) |

Consideration does not establish adoption or endorsement.
For a public data source with a defined scope, see [OpenRAE Duels](https://github.com/OpenRAE/duels).
Its episode counts describe the dataset only.

## Building tools or content

[Create a pack](pack.md) to distribute a lesson, [integrate a backend](integration.md)
to support a new environment, or [guide an agent](agents.md) through a review.
Check the [roadmap](roadmap.md) before depending on work in progress.
