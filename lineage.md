# Where the Scenario Definition Language came from

The OpenRAE team wanted researchers to be able to repeat an agent experiment in a different lab.
Cyber range designers had already solved part of that problem. They had a way to write down the machines, connections and events in an exercise.

That earlier work also gave instructors a way to grade the exercise. This raised a question for researchers.
If two labs score the same run differently, do they need two scenario files?

## What OpenRAE borrowed from Open Cyber Range

The starting point was [Open Cyber Range SDL](https://documentation.opencyberrange.ee/docs/sdl/reference/) version 0.21.2.
OpenRAE adopted its way of organizing a file into sections and translated some of its validation checks.
You can see that inheritance in the [library example](scenario.md).
The `nodes` section describes a server. The `infrastructure` section says how many to create and where to connect them.

Early versions of OpenRAE also inherited Open Cyber Range’s grading system.
An instructor could include the marking scheme in the same file as the exercise.
That meant editing the scenario to change how many points a student earned.

<span id="follow-one-design-decision"></span>

## Why the scenario and the score are separate

In the [library exercise](intro.md), the catalog must return the correct book within ten minutes.
After eight minutes, a reader finds the book. The agent met the objective.

Now imagine two people grading that run.

| Who is grading | Rule | Grade for the same eight-minute recovery |
| --- | --- | --- |
| An instructor checking whether the class met the deadline | Award ten points for a correct result within ten minutes. | 10 out of 10 |
| A researcher comparing recovery speeds | Start at ten points and deduct one per minute until zero. | 2 out of 10 |

The difference between 10 and 2 tells you how the graders value speed. The agent did exactly the same work.
If the lab kept the search result and the time it took, either grader can calculate a score later.

That is why **the scenario describes success and the experiment defines how to score it**.
An evaluator is the software that applies the scoring rule to the recorded observations.
The [design record on scoring](https://github.com/OpenRAE/rae/blob/main/docs/decisions/adrs/adr-073-scoring-reward-language-scope.md)
explains why OpenRAE removed the inherited grading rules from the SDL.

What if the agent sees a point counter dropping every minute?
The agent might try a quicker repair. To learn how that feedback changes behavior, you need a new run.

## How other research shaped the language

**What could the agent have known?** Imagine the library server comes back online at 09:03.
A technician watching the server sees the restart. A reader still sees an error until the catalog can answer a search.
Judging the reader’s decisions from the technician’s screen would give the reader information they never had.

[Oliehoek and Amato](https://doi.org/10.1007/978-3-319-28929-8) describe how several decision makers can act in one environment while each observes only part of it.
OpenRAE applies this idea by keeping [each participant’s observations](participants.md) separate from the record of everything that happened.

**Did one event cause another?** Suppose the catalog returns a result one second after an agent restarts the server.
The timestamps tell you the order. The database could also have finished an automatic recovery in that interval.
To give the agent credit, you need evidence connecting the restart to the successful search.

[Lamport’s work on event ordering](https://systems.cs.columbia.edu/ds2-class/papers/lamport-time.pdf)
informs how OpenRAE describes the order of events.
The [design notes](https://github.com/OpenRAE/rae/blob/main/docs/explain/sdl/precedents.md) explain why the project requires additional evidence for a claim about cause.

**What can we check before a run?** Earlier systems such as [VSDL](https://arxiv.org/abs/2001.06681)
and [CRACK](https://iris.imtlucca.it/handle/20.500.11771/15672) explored how to analyze a range description before building it.
In the library exercise you can discover that [a network is missing](scenario.md#see-a-useful-failure) without starting a machine.
Finding out whether a reader can retrieve a book still takes a running service.

## Choose a source to cite { #cite-what-you-used }

For an idea, cite the original paper. Use the [comparison of earlier systems](https://github.com/OpenRAE/rae/blob/main/docs/explain/sdl/related-work-comparison.md) to identify the relevant work.

For a claim that OpenRAE adapted a specific check or file format,
look up the entry in the [source ledger](https://github.com/OpenRAE/rae/blob/main/contracts/provenance/sdl-lineage-ledger-v2.json).
It distinguishes work that influenced the design from material the team translated or reused.

For a paper about your own experiment, use the [software citation](https://github.com/OpenRAE/rae/blob/main/docs/public/citation.md)
and [describe the setup someone would need to repeat it](repeat.md#write-the-methods-and-data-availability-statements).
