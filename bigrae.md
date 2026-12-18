# Use a BigRAE workspace

A workspace is the part of a shared BigRAE installation where your team can request and manage labs.
This exercise uses `smoke-linux`, a small range with two virtual machines. You will check both and release them.

## Check your access

Ask the operator for the Mission Control address, workspace name and permission to launch and destroy a range.
Confirm the cost and time allowed for the exercise. If you have an event invitation, [join through the event page](events.md).

The [BigRAE walkthrough](https://github.com/OpenRAE/bigrae/blob/v4.2.0/docs/getting-started/quickstart.md) assumes a working Google Cloud installation.
Its release note predates v4.2.0. Ask the operator which release and images they tested together.

## Launch one range { #follow-one-range-through-the-system }

1. Open **Ranges**. If you already have an active range, identify it before starting another exercise.
2. From **No active range**, choose **Launch a range**. Select your workspace and `smoke-linux`.
3. Select **Launch range** once. Save the operation ID and wait for **Ready**.

The [scenario file](https://github.com/OpenRAE/bigrae/blob/v4.2.0/shifter/environment-packs/smoke-linux/sdl/smoke-linux.sdl.yaml) requests Kali Linux and Ubuntu on one network.
It requires no endpoint installer. If the form asks for one, check the selected scenario with the operator.

While you wait, BigRAE checks your permissions and quota, then assigns jobs to create the machines.
If the page stops responding, [check the existing operation](https://github.com/OpenRAE/bigrae/blob/v4.2.0/docs/features/retry-safe-range-operations.md) before submitting another request.

## Check both machines and finish

Open **Terminal** and select each of the two assigned devices in turn.
Confirm that the expected guest opens and displays a test message as described in the walkthrough.
If only one guest responds, record which device failed and the range ID.

Save any work you need. **Destroy** removes guest data.
Return to [Ranges](https://github.com/OpenRAE/bigrae/blob/v4.2.0/docs/features/ranges.md), check the range ID and confirm **Destroy**.
Wait for **Destroyed** in the history and **No active range** on the range page.
If it stays at **Destroying**, give the operator the range ID before starting another exercise.

## Investigate a disabled launch { #check-the-deployment }

If you manage the catalog, open **Author → Scenarios** and select **Catalog**.
Find the scenario in the affected workspace. Compare **Availability** and **Launchable**.

A team can see the entry even when BigRAE cannot create its machines.
Open [the scenario details](https://github.com/OpenRAE/bigrae/blob/v4.2.0/docs/scenarios/index.md) and check the package version, image mappings and any missing prerequisites.
Report the specific gap along with the workspace and available quota.

<span id="assess-hosting-costs"></span>
<span id="coordinate-an-experiment"></span>

For a new installation, [estimate the hosting requirements](hosting.md) first.
For a stalled batch, [check which worker received the trial](hosting.md#recover-an-interrupted-trial).
