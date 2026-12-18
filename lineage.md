# Research lineage

A useful way to read the SDL is to ask what a second laboratory would need to reconstruct an experiment.
The [lineage account](https://github.com/OpenRAE/rae/blob/main/docs/explain/sdl/lineage.md) distinguishes direct ancestry from
design precedents and comparisons. The [provenance ledger](https://github.com/OpenRAE/rae/blob/main/contracts/provenance/sdl-lineage-ledger-v2.json)
records the connections at a finer level.

## Influences on language design

| Design question | Work to follow | How it helps read OpenRAE |
| --- | --- | --- |
| How can authors describe a range? | [Open Cyber Range SDL](https://documentation.opencyberrange.ee/docs/sdl/reference/) v0.21.2 | Direct ancestry includes section structure and translated checks. Syntax overlaps only in part. Validate each source against its own language. |
| How can machines exchange structured descriptions? | [STIX](https://docs.oasis-open.org/cti/stix/v2.1/stix-v2.1.html) typed relationships and [CACAO](https://docs.oasis-open.org/cacao/security-playbooks/v2.0/security-playbooks-v2.0.pdf) workflow variables | Look for typed links and explicit inputs. These comparisons do not imply interchangeable formats. |
| Can a scenario be analyzed before deployment? | CyRIS, KYPO, VSDL and [CRACK](https://doi.org/10.1109/NCA.2018.8548324) | Separate environment construction from constraints one can reason about. |
| What must a second lab record? | DETER testbed research | A scenario description leaves out parts of the apparatus. Preserve what the backend provided. |
| What does each agent know? | Partially observable decision processes and [Oliehoek and Amato](https://doi.org/10.1007/978-3-319-28929-8) | Two participants can act in one world with different observation histories. |
| Can an observer infer a hidden fact? | Goguen and Meseguer on noninterference | State the observer and permitted flows before making a claim about disclosure. |
| What happened first? | Lamport on logical clocks and Allen on temporal intervals | A sequence of turns and an elapsed-time deadline answer different questions. |
| How should we compare agents? | Cybench and [AI Agents That Matter](https://arxiv.org/abs/2407.01502) | Publish evaluation conditions, resource budgets and measurement choices with the score. |

Use the [precedents bibliography](https://github.com/OpenRAE/rae/blob/main/docs/explain/sdl/precedents.md) for primary sources.
The [related work comparison](https://github.com/OpenRAE/rae/blob/main/docs/explain/sdl/related-work-comparison.md) explains
which questions the systems share and where their aims diverge.

## Follow one design decision

Open Cyber Range put scoring concepts alongside the scenario. OpenRAE keeps graded scoring in the evaluator.
This choice lets two studies apply different measures to the same observations.
If a team changes the scoring function, compare its version and inputs before comparing scores.
See the [scoring decision](https://github.com/OpenRAE/rae/blob/main/docs/decisions/adrs/adr-073-scoring-reward-language-scope.md)
and [trace a measure](evidence.md).

## Cite what you used

For a methods section, start with the [core citation guide](https://github.com/OpenRAE/rae/blob/main/docs/public/citation.md).
Use the release or immutable commit you ran. Cite the pack, dataset and backend separately.
If you discuss a design influence, cite the original work alongside the ledger entry.

```text
We used OpenRAE SDL at [release or commit] to describe [task].
We selected [variation] from [pack revision and digest].
[Backend and version] realized [image and settings] with [deviations].
We computed [measure and version] from [evidence IDs] under [rule].
The following observations were unavailable [list and impact].
```

Read the [fellowship history](uses.md) or follow one idea into [participant opacity](assurance.md).
