# Glossary

## Describing a world

| Term | Meaning in OpenRAE |
| --- | --- |
| OpenRAE | The project connecting the language, authoring tools, environments and research workflows. [Start here](intro.md). |
| SDL | Scenario Definition Language. The [rules](language.md) for describing a scenario and its constraints. |
| Scenario | A description of a starting world, with optional participants, changes and objectives. |
| Node | A named description of a resource such as a host or network. |
| Infrastructure | Requests for instances of nodes and their relationships, such as links. |
| Import | A reference to another source. A namespace separates reused names. A pin identifies the expected content. |
| Variation point | A declared choice in a scenario family. Selecting values produces a particular member. |
| Realization | What a backend actually supplies under exact, constrained or open requirements. |
| Profile | A named set of requirements for a purpose. Identify its owner, revision and supported operation. |

## Packaging and running

| Term | Meaning in OpenRAE |
| --- | --- |
| Environment pack | A [versioned directory](pack.md) containing a manifest, scenario and supporting material. |
| Kit | Reusable declarations and assets that an author can add to a pack. |
| Materialization | Writing the selected kit content into ordinary pack files and recording its origin. |
| Catalog | A publisher’s collection of packs or the metadata view used to find them. |
| Digest | A fingerprint of bytes. Matching a digest alone cannot authenticate a publisher. |
| Provenance | The recorded origin, revisions and transformations of an artifact. |
| Backend | A system that carries out supported operations for a scenario. |
| Adapter | Code that connects a contract to a specific runtime, pack family or simulator. |
| Range | A managed environment for an exercise. [LilRAE](techvault.md) manages local labs. [BigRAE](bigrae.md) manages shared deployments. |
| TechVault | A fictional company represented by a family of environment packs. |
| CTF | Capture the flag. An [event](events.md) with scoped tasks, scoring and organizer-managed environments. |
| MCP | Model Context Protocol. A way for an [agent host](agents.md) to discover and call tools. |

## Studying outcomes

| Term | Meaning in OpenRAE |
| --- | --- |
| Participant | An actor with an assigned role, permitted observations and actions. A person or software can fill the role. |
| Episode | A bounded period of participation with an end reason and rules for retained state. |
| Opacity | A property about whether a particular observer can infer a hidden fact. See [the witness example](assurance.md). |
| Proposition | A fact that can be declared or evaluated from observations. |
| Assertion | A requirement on a proposition at a stated time or across an interval. |
| Objective | An intended result with conditions used to assess success. [See a worked clause](standards.md). |
| Apparatus | The actual equipment, software and settings used for an experiment. |
| Trial | An assigned experimental case, including choices and a repetition. A run records an execution. |
| Capture specification | The observations a study asks the apparatus to collect. |
| Evidence record | A reference to a collected observation with its context and origin. |
| Derived measure | A value computed from evidence by an identified method. [Trace one result](evidence.md). |
| Study | A [comparison](study.md) linking questions, assigned conditions, runs, measures and analysis rules. |
| Conformance | A claim about meeting a particular contract within the tested scope. Check the [profile and evidence](integration.md). |
