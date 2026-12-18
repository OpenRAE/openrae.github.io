# Choose a range

A cyber range provides the machines and services for an exercise. The same scenario can ask for
capabilities that only one backend offers. Check the specific pack, adapter and version together.

| Your situation | Start here | What you need |
| --- | --- | --- |
| You want to read, edit or validate | [Local scenario tutorial](scenario.md) | Python 3.14 for the CLI, or a browser for the [evidence exercise](evidence.md) |
| You have an isolated lab host | [LilRAE and TechVault](techvault.md) | An approved VM, container runtime, compatible content and enough memory |
| You have access to a shared workspace | [BigRAE](bigrae.md) | An operator-qualified deployment, workspace access and quota |
| You have an event invitation | [Participant instructions](events.md) | The organizer’s event URL, identity and assigned team |
| You have a simulator | [Integration guide](integration.md) | A supported adapter, declared capabilities and versioned tests |

## Check the local option

LilRAE manages a project on a dedicated host. Its adapter translates a supported pack into local services.
For full TechVault, budget **more than 20 GB of RAM**, at least 20 GB of disk plus room for images,
rootful Docker 28 and cgroup v2. Check the [host requirements](https://github.com/OpenRAE/lilrae/blob/v10.2.0/docs/getting-started/host-requirements.md)
for the complete system profile. Default outbound access is not contained.
Use an operator-approved isolated lab and review the [execution boundaries](https://github.com/OpenRAE/lilrae/blob/v10.2.0/docs/getting-started/execution-boundaries.md).

## Check the shared option

BigRAE separates the person requesting a range from the services that manage access,
allocate machines and retain evidence. A participant in an existing deployment needs no cloud installation.
An operator hosting one must budget for infrastructure, image storage and evidence retention.

If neither path fits, use [the change planning exercise](operations.md#read-a-change-plan).
It creates no running infrastructure.
