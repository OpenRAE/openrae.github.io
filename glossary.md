# OpenRAE glossary

Start with the sentence you are trying to understand. For example, “the pack passed validation” tells you that the files met the checker’s rules.
To find out whether the exercise ran, ask for a run record.

## Describing a scenario

| Term | Meaning | Example |
| --- | --- | --- |
| OpenRAE | The open-source project that develops the language and tools for describing and running exercises. | One team writes an exercise and another repeats it. |
| Scenario | A description of an environment and, when needed, the people, agents and events involved. | A library catalog goes offline during opening hours. |
| SDL | Scenario Definition Language, the rules for writing a scenario. | [The library file](scenario.md) expresses part of the exercise in YAML. |
| Node | A named description of a resource. | A server with 2 GiB of RAM. |
| Infrastructure | The part of the scenario that requests copies of resources and connects them. | One server connected to the reading room network. |
| Module | A set of declarations another file can import. | [A briefing shared by two teams](modules.md). |
| Namespace | A name that distinguishes one use of a module from another. | Alpha and Bravo each have their own copy. |
| Variation point | A choice the author deliberately leaves for the experimenter. | Select one of two approved starting configurations. |

## Sharing files

| Term | What it tells you |
| --- | --- |
| Environment pack | Which scenario, instructions and supporting files belong together. [Create a draft](pack.md). |
| Manifest | The pack’s name, version and contents in `pack.yaml`. |
| Catalog | Where a publisher lists packs. The library catalog in the tutorial is the fictional service inside the exercise. |
| Kit | Which components an author can reuse, such as a monitoring system. |
| Materialization | How a tool writes the selected kit components into the receiving pack. |
| Digest | Whether a file’s bytes match a known value. A single change can produce a different digest. |
| Provenance | Where the material came from, which version the author used and how they changed it. |
| Pin | The specific version or digest a reference must match. |

## Running an exercise

| Term | Meaning |
| --- | --- |
| Cyber range | A managed lab for running exercises. [Compare the options](ranges.md). |
| LilRAE | The software that manages a lab on a dedicated host. |
| BigRAE | The software that manages shared workspaces and ranges for teams. |
| TechVault | A fictional company whose network and services form a practice environment. |
| CTF | Capture the flag, a competition with tasks, points and rules set by the organizer. |
| Backend | The software responsible for carrying out requests such as creating machines. |
| Adapter | Code that connects OpenRAE to a particular system or family of packs. |
| Realization | What the backend actually supplied for a scenario. |
| Participant | A role in the exercise that a person or program can play. |
| Episode | A period of participation with a defined end, such as an analyst’s shift. |
| MCP | Model Context Protocol, a way for an application to discover and call [tools for an agent](agents.md). |

## Interpreting results

| Term | The question it helps answer |
| --- | --- |
| Objective | What is the participant trying to achieve? |
| Proposition | Which fact can be true or false, such as whether an image is available? |
| Assertion | When must that fact hold? |
| Trial | Which combination of case, settings and repetition did the study assign? |
| Run | What happened during one execution of that trial? |
| Apparatus | Which machines, software, models and settings did the lab use? |
| Capture specification | What did the study ask the lab to observe? |
| Evidence record | Where is the observation and how did the lab obtain it? |
| Derived measure | What value did a method calculate from [those observations](evidence.md)? |
| Opacity | When [a secret fact](assurance.md) is true, could the observer see the same thing if it were false? |
| Profile | Which named set of requirements and operations applies to this test? |
| Conformance | Which requirements did the implementation meet under the [tested conditions](integration.md)? |
