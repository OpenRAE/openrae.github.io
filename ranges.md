# Which tools do I need

You can start with one file. A **cyber range** is a lab where you can start machines and services for an exercise.
Choose the row that describes what you already have.

| What you have | First useful step |
| --- | --- |
| A browser | [Check a research result](evidence.md) |
| Python and a text editor | [Describe a library network](scenario.md) |
| An isolated machine you can rebuild | [Check the local requirements](#check-the-local-option) |
| A BigRAE workspace | [Try the two-machine example](workspace.md) |
| An event invitation | [Find your team](events.md) |

## No machines to start

A researcher can read an existing [dataset](duels.md) and a standards author can [test a clause on paper](standards.md).
Neither task requires a lab account. To check a scenario on your laptop, install the command-line tools in the tutorial.
They can catch mistakes in the description before you spend money on infrastructure.

## A lab on your own host { #check-the-local-option }

LilRAE runs a lab on a host you control. The TechVault example models a small company, including its website, database and monitoring services.
The full exercise needs more than 20 GB of RAM and at least 20 GB of disk, plus space for images and evidence.

Use an approved, isolated machine that you can discard. A default installation can send traffic outside the lab.
Read the [host requirements](https://github.com/OpenRAE/lilrae/blob/v10.2.0/docs/getting-started/host-requirements.md) before [setting up TechVault](techvault.md).

## A workspace or an invitation

BigRAE lets an operator provide workspaces to multiple teams. If the operator gave you an account,
start with [your assigned workspace](workspace.md). For an event, use the link in your invitation.

If you will provide the machines, check [hosting and retention costs](hosting.md) before promising places.
A catalog listing alone cannot tell you whether your deployment can launch that exercise.

## A simulator you already use

An adapter connects a simulator to OpenRAE. Check [the supported tasks and versions](integration.md#evaluate-a-simulator-adapter)
before deciding that a simulator can replace the lab in a study.
