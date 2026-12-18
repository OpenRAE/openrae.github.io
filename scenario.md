# Validate a scenario

Create one Linux host description, find a broken link and inspect a proposed change.
This lesson writes local files only. You need no range or cloud account.

## Set up the lesson

Use Bash with standard CPython 3.14 and internet access for installation.
Start in a fresh directory. The published package and command use the identifier `raes`.
This lesson pins the [core example version](https://github.com/OpenRAE/rae/blob/v11.0.2/docs/public/_static/examples/first-scenario.sdl.yaml).

```bash
python3.14 -m venv .venv
source .venv/bin/activate
python -m pip install 'raes==11.0.2'
```

If the installer finds no compatible distribution, check `python --version`
and the active environment before changing the version pin.

## Save the scenario

[Download first.yaml](first.yaml){ download="first.yaml" } or copy the example below to `first.yaml`.
Use spaces for indentation. See the [example license](assets/first-scenario-LICENSE.txt).

```yaml
name: first-scenario
description: A small network with one Linux host.

nodes:
  lab-network:
    type: Switch
  web:
    type: compute
    os: linux
    resources:
      ram: 2 GiB
      cpu: 1

infrastructure:
  lab-network:
    count: 1
    properties:
      cidr: 10.0.0.0/24
      gateway: 10.0.0.1
  web:
    count: 1
    links:
      - lab-network
```

Run the check from the same directory.

```bash
raes semantic validate first.yaml
```

Expect `validate: success`. Under `nodes` you defined the two kinds of resources.
Under `infrastructure` you requested one instance of each and joined them.

## See a useful failure

Change **only the last line** to `      - missing-network`. Keep the six spaces.
Run each command separately.

```bash
raes semantic parse first.yaml
raes semantic validate first.yaml
```

Parsing succeeds. Validation returns `validate: invalid` with `sdl.validation`.
The link has the right shape, but its destination does not exist.
Restore `lab-network` on the last line. If parsing fails too, compare the indentation with the original.

## Double the memory

Change `2 GiB` to `4 GiB`. Inspect the declarations and write a plan to a new file.

```bash
raes semantic validate first.yaml
raes semantic inspect first.yaml --contract sdl-yaml/v1 --output json
raes processor plan first.yaml --format json > plan.json
```

Expect five declarations including the scenario itself.
Open `plan.json` and find `"ram": 4294967296`. The planner represents memory in bytes.

**The last command exits with status 1 in this example.** The reference backend reports
`provisioner.unsupported-operating-system` and `realization.under-observed-exact-requirement`.
It lacks the required OS match and evidence for a requested property.
The diagnostics explain why a valid file can still lack a usable deployment plan.
Stop here. No host exists to remove.

Keep the YAML if you want to compare edits. Run `deactivate` and discard the scratch directory when done.
Next, [explore the language stages](language.md), [create a reusable pack](pack.md)
or [check a backend](integration.md).
