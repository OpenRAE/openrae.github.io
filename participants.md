# What each TechVault participant sees

Two agents can work in the same simulated company and receive different instructions at different times.
If you are comparing their decisions, you need to reconstruct what each agent knew at the time.

## Choose the study variant

The [standard TechVault pack](https://github.com/OpenRAE/env-packs/blob/v7.2.4/packs/techvault/docs/concepts.md) describes the company and its services.
The [participant study](https://github.com/OpenRAE/env-packs/blob/v7.2.4/packs/techvault-participant-study/docs/concepts.md) adds a controller that directs two participants.
The participants are called Red and Blue. Choose the study pack if your question concerns when either one received an instruction.

The [study file](https://github.com/OpenRAE/env-packs/blob/v7.2.4/packs/techvault-participant-study/sdl/techvault-participant-study.sdl.yaml)
uses ticks, numbered steps on the experiment clock. Here is the schedule.

| Tick | Recipient | Instruction |
| --- | --- | --- |
| 1 | Red | Start |
| 3 | Red | Stop |
| 5 | Blue | Start |
| 7 | Blue | Stop |

Check with the operator that the installed software supports the study controller.
A working [ordinary TechVault lab](techvault.md) only establishes that the company services are available.

## Distinguish sending from seeing

At tick 3 the controller is due to tell Red to stop.
Before concluding that Red stopped before Blue began, ask three questions.

1. Does the delivery record show that the controller sent the instruction to Red?
2. Did the instruction appear in the information the agent actually received?
3. What did Red do after receiving it?

An answer to the first question leaves the other two open.
The [participant control guide](https://github.com/OpenRAE/rae/blob/main/docs/public/participant-control.md) explains what the software records at each step.

## Decide what carries into the next episode { #episode-endings }

An episode is a period of participation with a defined ending.
The [analyst shift example](https://github.com/OpenRAE/rae/blob/main/contracts/fixtures/sdl/participant-episode-policy-v1/valid/analyst-shift-episode.yaml) illustrates three ways it can end.

| Event | How to interpret it |
| --- | --- |
| `ticket-closed` | The analyst completed the task. |
| `shift-ended` | Time ran out. |
| `queue-stalled` | The system cut the attempt short because the queue stopped supplying work. |

In this example the analyst retains memory across episodes.
For a [fresh comparison](study.md), specify what the system clears and check the next episode’s initial state.
A new episode number alone tells you nothing about what the agent remembers.
