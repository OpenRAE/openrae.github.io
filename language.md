# Why the same scenario can produce different labs

Suppose two librarians run a catalog exercise. One lab uses a newer operating system than the other.
Did someone set up the wrong machine? The answer depends on what the scenario required.

## What the author fixes

The [library file](scenario.md) requests one catalog server with one CPU and 2 GiB of memory.
If a lab supplies 1 GiB, it has failed an **exact** requirement. The catalog might still start.
A successful start would tell you nothing about whether the lab supplied the requested memory.

For a controlled study, decide which differences could affect your result.
If you are comparing search times, use the same starting data and specify which search to run.
Infrastructure automation can build the machines. The scenario also lets you describe who performs that search and what result counts as success.

## What the lab chooses { #why-two-faithful-runs-can-differ }

Imagine three possible instructions to the operator.

| Instruction | What the operator can choose |
| --- | --- |
| Use this image with this exact digest. | Only the specified image qualifies. |
| Use either of these two images. | Either choice meets the constraint. Record which one ran. |
| Choose where to place the server. | Placement is open to the operator. |

A **backend** is the software that carries out a request on a particular platform.
It can fill in choices the author left open. Some omitted settings have defaults.
Check the [rules for those choices](https://github.com/OpenRAE/rae/blob/main/specs/formal/realization/README.md) before assuming an omission gives the backend permission to choose.

## Why a valid file can still fail

Try adding `os: linux` directly below `type: compute` in a copy of the library file.
Indent both lines equally. Repeat the [validation and planning commands](scenario.md#double-the-memory).

The file is valid. In the tutorial version, the planner now exits with status 1.
With no target specified, it uses an example description of a backend’s capabilities.

- `provisioner.unsupported-operating-system` means the example backend offers no matching operating system for this request.
- `realization.under-observed-exact-requirement` means it lacks a way to confirm a required property.

If Linux matters to your study, ask the operator for a compatible backend and a way to confirm the installed system.
Deleting the requirement to get a clean plan would change the experiment.
See the [planning guide](https://github.com/OpenRAE/rae/blob/v11.0.2/docs/public/sdl/validate-compile-plan.md) for using a specific backend description.

## What to compare after a run

For each difference, write down the requested value, the value the operator observed and how they checked it.
If you cannot determine which image ran, record that uncertainty. A choice can be allowed and still affect the result.

The [SDL reference](https://github.com/OpenRAE/rae/blob/main/specs/sdl/sections.md) lists the sections you can use to describe a scenario.
For a question about which rule applies, check the [index of specifications](https://github.com/OpenRAE/rae/blob/main/specs/authority/authority-boundary.yaml).
For a repeated study, [compare the two lab records](repeat.md).

<span id="imports-and-reproducibility"></span>

If two copies of a file produce different instructions, [check which modules they import](modules.md).
