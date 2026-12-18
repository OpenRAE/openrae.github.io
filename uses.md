# Where people use OpenRAE

A researcher may want another lab to repeat a result. An event organizer may want hundreds of participants to start with equivalent equipment.
Both need a description of the exercise that someone else can use.

The project history and accounts of field use come from the OpenRAE maintainer. The research links lead to public materials.

## Research at Heron

In early 2026, participants in the first Heron AI Security Research Fellowship cohort began working on the language that became OpenRAE SDL.
They wanted other labs to be able to reconstruct the environment an AI agent had worked in.
Read the [original proposals](https://github.com/Heron-AI-Security/agent-environments) and [the research behind the language](lineage.md).

The second cohort used OpenRAE to study purple-team agents, which bring together the perspectives of security testers and defenders.
A useful question for a similar study is [what each participant could see](participants.md) when it made a decision.

Two projects in the [third cohort](https://www.heronsec.ai/researchfellowship) plan to use OpenRAE SDL.

- Igor Krawczuk’s **formal-eval** project asks which security guarantees researchers can establish from a specification.
- Dhivya Chandramouleeswaran and Brad Edwards’ **agent-sandboxing** project studies how to isolate agents as they work.

The [ticket queue example](assurance.md) illustrates the difference between proving a property of a model and checking a running system.

## Events and published data

Organizers used OpenRAE to define and run capture the flag events where people worked with AI agents.
The maintainer reports more than 600 participants. To [plan your event](teaching.md), count teams that will need machines at the same time.

You can examine [OpenRAE Duels](duels.md) for records from 40 episodes at BSidesNYC 2026.
Each episode lets you compare the records of two roles in the same exercise.

## Decisions about real systems

After breaches, teams recreated customer environments to try different responses.
You can [compare recovery orders](operations.md) with a fictional hospital before deciding which parts of your own environment you would need to reproduce.

A small technology company uses OpenRAE to describe and run its IT infrastructure.
If you are evaluating it for operations, try [reviewing a proposed change](changes.md).
Check whether your team can explain every resource the plan would add, update or remove.

## Evaluating a standard

Regulators and industry groups are considering OpenRAE as a way to publish both a requirement and a reference implementation.
A useful pilot gives two suppliers [the same requirement and three sample records](standards.md).
Ask both to judge each record. Where their answers differ, look for a missing definition in the rule.
