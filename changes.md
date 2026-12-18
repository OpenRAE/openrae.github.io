# Review an infrastructure change

A colleague proposes adding a cache, increasing database memory and retiring a machine.
The plan reports two updates. Can you explain the second one before approving the change?

## Compare two revisions offline

Activate the Python environment from [the library lesson](scenario.md).
Save the raw YAML from [the original configuration](https://github.com/OpenRAE/rae/blob/v11.0.2/examples/scenarios/reconciliation-demo-v1.sdl.yaml)
as `v1.yaml` and [the proposed configuration](https://github.com/OpenRAE/rae/blob/v11.0.2/examples/scenarios/reconciliation-demo-v2.sdl.yaml) as `v2.yaml`.

```bash
raes processor reconcile v1.yaml v2.yaml --format json > changes.json
```

Open `changes.json`. The `actions` summary should show one creation, one deletion, two updates and ten unchanged entries.
The command uses the first file to simulate the existing installation. It makes no changes to any machines.

## Explain the second update

| Entry | Reason for the action |
| --- | --- |
| `cache` | Only the new file requests it. |
| `retired` | Only the original file requests it. |
| `database` | The request increases RAM from 2 GiB to 4 GiB. |
| Database health check | Its definition is unchanged, but it depends on the database. The planner refreshes it. |
| `web` | Neither the request nor its dependencies require a change. |

The health check accounts for the second update. A line-by-line comparison of the two files would miss that work.

## Check the proposal against the installation

Ask the operator to compare the original file with the current inventory.
If someone already removed `retired`, this report describes a starting point that no longer exists.
Correct the baseline and review the plan again before authorizing a real change.
