# Compare recovery plans

Would the hospital have regained access to patient records sooner if the team had restored the database first?
A reconstruction lets you try both orders without interrupting the hospital a second time.

Use the [fictional hospital scenario](https://github.com/OpenRAE/rae/blob/main/examples/scenarios/hospital-ransomware-surgery-day.sdl.yaml) for this exercise.
For a real incident, work in an approved isolated environment with sanitized data.

## Reconstruct the starting conditions

List what was available when the team began recovery. Include the backup version, failed services, remaining staff and dependencies between systems.
Replace customer records with synthetic equivalents. Keep production credentials and endpoints outside the lab.

Save a starting snapshot that you can restore before each attempt.
If the backup or a critical dependency differs between attempts, record that difference before comparing times.

## Test two restoration orders { #compare-two-recovery-orders }

Use the [three clinical checks](standards.md#connect-the-clause-to-a-scenario).
In the first attempt, restore access to records first. In the second, start with imaging.
If either order violates a dependency, explain why the team could not have used it.

Here are two invented results. In each case the backup catalog remained intact and each service stayed available once restored.

| First service restored | Records available | Images available | Both available |
| --- | --- | --- | --- |
| Records | 8 minutes | 27 minutes | 27 minutes |
| Imaging | 15 minutes | 20 minutes | 20 minutes |

## Explain what the comparison tells you

Restoring records first helped anyone who needed only a record. Restoring imaging first let staff use both services seven minutes sooner.
Which matters more depends on the hospital’s priorities.

Report both times and the assumptions that made the test possible.
A different result in a reconstruction cannot establish exactly what would have happened during the incident.

<span id="read-a-change-plan"></span>

For a change to the machines themselves, [compare two infrastructure plans](changes.md).

## Decide whether a rollback worked { #set-a-rollback-test }

The [satellite service example](https://github.com/OpenRAE/rae/blob/main/examples/scenarios/satcom-release-poisoning.sdl.yaml)
has separate objectives for withdrawing a release and preserving service.
Use the same distinction when testing a rollback.

For example, require the previous version to be active within ten minutes and user requests to fail for at most one minute.
Record the active version and the results of repeated user requests.
A rollback that finishes in six minutes but interrupts service for three fails the second requirement.
Keep both measurements with the test result.
