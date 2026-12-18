# Use a shared BigRAE range

If you have a CTF invitation, follow [the event route](events.md).
For a normal range, ask the deployment operator for the Mission Control address,
approved workspace, scenario and permission to launch and destroy a range.

## Check the deployment

The [first range guide](https://github.com/OpenRAE/bigrae/blob/v4.2.0/docs/getting-started/quickstart.md) describes a Google Cloud deployment.
Its release note predates v4.2.0. Confirm the deployment revision and local qualification with the operator.
A source walkthrough alone cannot establish that a given tenant is ready.

Content managers can open **Author → Scenarios → Catalog** and review the scenario detail.
Check visibility, image mappings, prerequisites and reported gaps in the selected workspace.
A visible [catalog entry](https://github.com/OpenRAE/bigrae/blob/v4.2.0/docs/scenarios/index.md) may still lack an image or permission.

## Follow one range through the system

The [smoke-linux specification](https://github.com/OpenRAE/bigrae/blob/v4.2.0/shifter/environment-packs/smoke-linux/sdl/smoke-linux.sdl.yaml)
requests two virtual machines, Kali Linux and Ubuntu, on one LAN with SSH access.
This example requires no endpoint installer. Stop if the form asks for one.

1. In Mission Control, open **Ranges**. Confirm **No active range**.
   Choose **Launch a range**, the approved workspace and `smoke-linux`.
   Check quota and cost authorization before selecting **Launch range**.
2. Keep the accepted operation. The management service checks scope and quota.
   The engine dispatches work to provisioning jobs. Pending and Provisioning are intermediate states.
   If a response goes missing, recover the original operation using the [retry guide](https://github.com/OpenRAE/bigrae/blob/v4.2.0/docs/features/retry-safe-range-operations.md).
3. Wait for **Ready**. Open the authorized terminal for each assigned guest.
   Confirm that both sessions reach their expected guest and that a harmless test message appears in each.
   Record failures with the range ID.
4. Preserve required evidence. Destroy your exercise range using the [range controls](https://github.com/OpenRAE/bigrae/blob/v4.2.0/docs/features/ranges.md).
   Check for **Destroyed** and then **No active range**. Escalate unresolved resources to the operator.

## Assess hosting costs

Operators should review [Google Cloud installation](https://github.com/OpenRAE/bigrae/blob/v4.2.0/docs/getting-started/install-gcp.md)
before committing funds. Confirm a billed project, domain, quota, accepted image provenance
and the implications of the locked 90-day evidence bucket.
A range teardown can leave retained evidence and ongoing storage costs.

## Coordinate an experiment

Follow the accepted entry from [admission](https://github.com/OpenRAE/bigrae/blob/v4.2.0/docs/technical/shifter_platform/experiment-admission.md)
through [dispatch](https://github.com/OpenRAE/bigrae/blob/v4.2.0/docs/technical/shifter_platform/experiment-dispatch.md).
Keep the entry and claim identifiers together. The attempt token determines the disposable worker identity.
After a lost response, reconcile the original claim to find the same worker.

The management service retains receipt metadata. Original scientific records stay in approved tenant object storage.
Check [archive custody](https://github.com/OpenRAE/bigrae/blob/v4.2.0/docs/technical/shifter_platform/trial-archive-custody.md)
for collection and retention records. Record resource cleanup independently of archive receipt.
