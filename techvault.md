# Check TechVault on LilRAE

TechVault is a fictional organization. Its portal, database, directory and file shares provide
a connected business environment. Wazuh and Suricata support monitoring.
MISP and Shuffle provide intelligence and workflow services.
Read the [scenario concepts](https://github.com/OpenRAE/env-packs/blob/v7.2.4/packs/techvault/docs/concepts.md) for relationships between the services.

## Select the right scenario

The ordinary pack describes the company. The [participant study](https://github.com/OpenRAE/env-packs/blob/v7.2.4/packs/techvault-participant-study/docs/concepts.md)
adds four addressed messages at ticks 1, 3, 5 and 7.
A tick is a logical step. Identify the intended recipient and the study provider before treating
a message as an observation. A working ordinary lab does not qualify the study variant.

## Check the release before startup

1. Check [host fit](ranges.md) and follow the operator-approved [installation](https://github.com/OpenRAE/lilrae/blob/v10.2.0/docs/getting-started/installation.md)
   for an initialized project. Use a dedicated isolated lab.
2. Compare the installed content with the [adapter identity check](https://github.com/OpenRAE/lilrae/blob/v10.2.0/src/aptl_techvault/pack_identity.py).
   LilRAE 10.2.0 expects the TechVault release from `raes-env-packs` 7.2.4 and its pinned digest.
   Dependency resolution can select a different release. Stop on any mismatch.
   Keep the pack tutorial’s 7.3.0 installation separate.
3. In the existing `aptl.json`, check the `scenario` object against the [pack guide](https://github.com/OpenRAE/lilrae/blob/v10.2.0/docs/getting-started/installing-packs.md).
   The standard TechVault adapter ships with LilRAE.

```json
{
  "source": "env-pack",
  "identity": "techvault"
}
```

From the project directory, check the host and selection.

```bash
lilrae doctor
lilrae lab scenarios
```

Resolve every `FAIL` and review each warning. The catalog should list `techvault`.
The scenario selector checks that choice.
It does not turn an arbitrary pack into a supported environment.

## Read a start result

An authorized operator can follow the [local quickstart](https://github.com/OpenRAE/lilrae/blob/v10.2.0/docs/getting-started/quick-start.md)
and inspect `lilrae lab start --json`. Starting the lab creates services and storage.
Check the returned outcome. **Ready** and **degraded** have different meanings even if the command succeeds.

Use `lilrae lab status` and `lilrae lab info` to identify the project services.
Keep access information private. Inspect the `wazuh-agents-ready` precondition.
The six endpoints, PostgreSQL and Suricata each need a distinct active enrollment and fresh telemetry.
A healthy manager alone cannot establish that all eight hosts are reporting.
On failure inspect diagnostics and remaining containers, networks and volumes before another attempt.

## Preserve evidence and finish

Follow [evidence bundle operations](https://github.com/OpenRAE/lilrae/blob/v10.2.0/docs/reference/evidence-bundle-operations.md)
to check inventory and integrity. An intact bundle can still be `UNSEALED`.
Record seal status separately and check disclosure permission before transferring any output.

Use the [deployment guide](https://github.com/OpenRAE/lilrae/blob/v10.2.0/docs/deployment.md) to stop the session.
Use `lilrae lab stop` for an ordinary stop that retains volumes. Reset removes persistent lab data.
Preserve required records and obtain authority for deletion first.
Verify the remaining resources against the intended end state.
Record any residue with the operator before reporting cleanup.
