# Run a local TechVault lab

TechVault is a fictional company with a customer portal, database, directory and shared files.
LilRAE can run these services together on a dedicated host.
Before collecting results, you will check that the monitoring system receives fresh data from all eight required hosts.

<span id="select-the-right-scenario"></span>

For a study involving instructions to two agents, [compare the two TechVault packs](participants.md) first.

## Check the host and pack version { #check-the-release-before-startup }

Use an isolated, rebuildable lab machine. The default setup allows outbound connections.
Read the [execution boundaries](https://github.com/OpenRAE/lilrae/blob/v10.2.0/docs/getting-started/execution-boundaries.md) before allocating a host.
Keep unrelated work and credentials off the machine.

For the full lab, allow more than 20 GB of RAM and at least 20 GB of disk, plus room for images and evidence.
Check the [complete requirements](https://github.com/OpenRAE/lilrae/blob/v10.2.0/docs/getting-started/host-requirements.md), including Python 3.14, rootful Docker Engine 28 or newer and cgroup v2.

Follow the [installation guide](https://github.com/OpenRAE/lilrae/blob/v10.2.0/docs/getting-started/installation.md) for the version your operator approved.
For LilRAE 10.2.0, check that its own environment has `raes-env-packs` 7.2.4.
The [TechVault adapter](https://github.com/OpenRAE/lilrae/blob/v10.2.0/src/aptl_techvault/pack_identity.py) checks both the version and the digest of the installed content.
If either differs, stop. The newer tools in the pack tutorial belong in a separate environment.

## Select the company network

Once you have installed LilRAE, create a fresh project on the lab host.

```bash
lilrae lab init company-lab
cd company-lab
```

Open `aptl.json`. Set the value of the existing `scenario` field to the following object.
The [TechVault adapter](https://github.com/OpenRAE/lilrae/blob/v10.2.0/docs/getting-started/installing-packs.md) comes with LilRAE.

```json
{"source": "env-pack", "identity": "techvault"}
```

Save the file. Check the project and confirm which scenario LilRAE found.

```bash
lilrae doctor
lilrae lab scenarios
```

Resolve every `FAIL` and read the warnings. Confirm that `techvault` appears.
If the catalog is empty, check that you edited the file in the project you are using.

## Decide whether the lab is ready { #read-a-start-result }

With approval to create services and storage, follow the [startup guide](https://github.com/OpenRAE/lilrae/blob/v10.2.0/docs/getting-started/quick-start.md).

```bash
lilrae lab start --json
lilrae lab status
lilrae lab info
```

Read the startup outcome even if the command exits successfully. A degraded lab may be missing a service your study depends on.
Keep the connection details private. If startup fails, check for remaining containers, networks and volumes before trying again.

For example, [TechVault’s monitoring requirement](https://github.com/OpenRAE/env-packs/blob/v7.2.4/packs/techvault/docs/concepts.md) covers eight hosts.
Look for fresh data from `webapp`, `ad`, `dns`, `fileshare`, `victim`, `workstation`, PostgreSQL and Suricata.
Each needs a unique active Wazuh enrollment. An available dashboard alone cannot tell you whether all eight are reporting.

## Keep the evidence you need { #preserve-evidence-and-finish }

For a run with a local archive, choose a private output directory outside the run tree.
Follow [the export instructions](https://github.com/OpenRAE/lilrae/blob/v10.2.0/docs/reference/evidence-bundle-operations.md) for `lilrae runs export-bundle`.
Use `lilrae runs verify-bundle` on the saved copy.

Record any missing items and the seal status. An integrity check can pass on an `UNSEALED` bundle.
Check whether the intended recipient may see the contents before sending anything.

## Stop the lab or clear its data

Run `lilrae lab stop` to end a session and retain the data volumes.
If you need to discard persistent state, review the [reset procedure](https://github.com/OpenRAE/lilrae/blob/v10.2.0/docs/deployment.md) first.
Confirm that all required evidence is safe and that you have permission to delete the data.

Check the remaining containers and volumes against what you meant to retain.
Report any unexpected resources to the operator with the project name and the last operation.
