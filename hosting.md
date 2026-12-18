# Plan a shared BigRAE deployment

Before offering a shared lab, agree on the largest number of simultaneous teams, the exercises they need and how long you must retain results.
Those decisions affect both the infrastructure bill and what you can remove afterward.

## Check the proposed installation

Read [the Google Cloud installation guide](https://github.com/OpenRAE/bigrae/blob/v4.2.0/docs/getting-started/install-gcp.md) against the release you intend to use.
Confirm a billed project, a domain, sufficient quota and an approved source for each machine image.
Ask for the result of a launch and teardown on that deployment before promising a date.

If you need an on-premises installation, check the [BigRAE roadmap](roadmap.md#bigrae).
An example for a different platform cannot establish that the same installation procedure will work for you.

## Estimate costs after the event

Start with [the simultaneous range count](teaching.md#rehearse-a-shared-event).
For each range, list the number of machines, their sizes and hours of use.
Add the shared services, image storage and retained evidence separately.

The documented Google Cloud setup includes a locked 90-day evidence bucket.
Confirm that the retention period suits the records you intend to collect.
Destroying the practice machines can leave storage costs for the rest of that period.

## Recover an interrupted trial

A batch of trials uses disposable workers. If a worker stops responding, first check whether BigRAE accepted the trial.
Keep three questions separate.

| Question | Where to look |
| --- | --- |
| Was the trial assigned? | Check the [admission record](https://github.com/OpenRAE/bigrae/blob/v4.2.0/docs/technical/shifter_platform/experiment-admission.md) for the entry ID. |
| Which worker handled it? | Check [dispatch](https://github.com/OpenRAE/bigrae/blob/v4.2.0/docs/technical/shifter_platform/experiment-dispatch.md) for the original claim. The same attempt token identifies the same worker. |
| Did the archive arrive? | Check the [custody receipt](https://github.com/OpenRAE/bigrae/blob/v4.2.0/docs/technical/shifter_platform/trial-archive-custody.md). The management service keeps receipt details and the tenant stores the scientific records. |

Recover the status of the original attempt before creating a replacement.
Verify worker cleanup separately. A receipt can exist while a worker is still running.
