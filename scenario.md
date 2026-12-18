# Model a library network

Your library wants to try a new catalog on a small network. You need to tell a colleague how much memory the server should have and where to connect it.
You will write that request in OpenRAE’s Scenario Definition Language (SDL) and see what the planning tool would ask for.

This exercise creates files on your computer. It does not install a library application or start a server.

## Set up a scratch directory

Use Bash and CPython 3.14. You need access to a package source for the installation.
If you cannot install software, [try the browser exercise](evidence.md).

```bash
mkdir library-lesson
cd library-lesson
python3.14 -m venv .venv
source .venv/bin/activate
python -m pip install 'raes==11.0.2'
```

The published command is `raes`. If installation fails, check that `python --version` shows 3.14 in this directory.

## Connect a catalog server to a network

[Download first.yaml](first.yaml){ download="first.yaml" } into `library-lesson` or save this text there as `first.yaml`.

```yaml
name: library
nodes:
  reading-room:
    type: switch
  catalog:
    type: compute
    resources:
      cpu: 1
      ram: 2 GiB
infrastructure:
  reading-room:
    count: 1
    properties:
      cidr: 10.40.0.0/24
      gateway: 10.40.0.1
  catalog:
    count: 1
    links:
      - reading-room
```

Start at the last line. The catalog server connects to `reading-room`.
You can find that name twice above it. Under `nodes` it describes a switch. Under `infrastructure` it requests one copy of that switch.

```bash
raes semantic validate first.yaml
```

You should see `validate: success`. The checker found the switch that the last line refers to.

## Find and fix a broken connection { #see-a-useful-failure }

Change only the last line from `- reading-room` to `- stacks`. Keep the spaces before the dash.
Predict which of these commands will catch the mistake, then run them separately.

```bash
raes semantic parse first.yaml
raes semantic validate first.yaml
```

The first prints `parse: success`. The file still contains a list of network names.
The second prints `validate: invalid` with `sdl.validation`. There is no network called `stacks` in the file.

Restore `- reading-room` and validate again. If parsing fails, check that the dash still sits under `links`.

## Check a proposed memory upgrade { #double-the-memory }

Your colleague wants to test twice as much memory. Change `ram: 2 GiB` to `ram: 4 GiB`.
Run the following commands in the scratch directory. The second replaces any existing `plan.json`.

```bash
raes semantic validate first.yaml
raes processor plan first.yaml --format json > plan.json
```

Open `plan.json` and search for `"ram"`. You should find `4294967296`.
The plan expresses memory in bytes. Four groups of 1,073,741,824 bytes give you 4 GiB.

The plan now requests twice as much memory for the same server on the same network.
Run `deactivate` to leave the Python environment. You can keep your file to compare it with [the pack exercise](pack.md).
To see how adding a single requirement can change the plan, [try specifying Linux](language.md#why-a-valid-file-can-still-fail).
