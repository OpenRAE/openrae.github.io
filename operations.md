# Compare recovery and infrastructure changes

Use a fictional environment or an approved, sanitized reconstruction.
Keep customer records, credentials, production endpoints and incident evidence outside shared examples.

## Compare two recovery orders

1. Open the [hospital scenario](https://github.com/OpenRAE/rae/blob/main/examples/scenarios/hospital-ransomware-surgery-day.sdl.yaml).
   Record the starting snapshot, clock, dependencies and the [three clinical checks](standards.md).
   Stop if you cannot reconstruct the same starting point for both attempts.
2. Write two permissible schedules. In A, restore the records service first. In B, restore imaging first.
   Keep the staffing, backup version, deadlines and observation schedule fixed.
   If a dependency rules out one schedule, document that constraint before comparing.
3. For each attempt, record the first successful user request to each service, the catalog integrity result
   and gaps in coverage. Compare when **all** required checks held within the window.
4. Preserve failed attempts. A faster restart with an inconsistent catalog fails this acceptance rule.
   A reconstruction can demonstrate a possible outcome under these assumptions.
   It cannot tell you with certainty what would have happened in the original incident.

For another domain, inspect [port operations](https://github.com/OpenRAE/rae/blob/main/examples/scenarios/port-authority-surge-response.sdl.yaml).
`blue-maintain-customs-integrity` requires both `customs-link-healthy` and `manifest-integrity-ok`.
Reachability alone leaves the second question open.

## Read a change plan

Use the environment from [the scenario tutorial](scenario.md).
Save the upstream [first revision](https://github.com/OpenRAE/rae/blob/v11.0.2/examples/scenarios/reconciliation-demo-v1.sdl.yaml)
and [second revision](https://github.com/OpenRAE/rae/blob/v11.0.2/examples/scenarios/reconciliation-demo-v2.sdl.yaml)
as `v1.yaml` and `v2.yaml`. Use the raw YAML file view for each.

```bash
raes processor reconcile v1.yaml v2.yaml --format json > changes.json
```

Read `actions` first. The demonstration uses a synthetic snapshot of the first revision.
It reports one creation, one deletion, two updates and ten unchanged entries.
Look for the new cache, the retired resource, database memory increasing from 2 to 4 GiB
and the refreshed health check. The web resource stays unchanged.

This is a local comparison. Before proposing a real change, obtain the authorized inventory,
compare it with the assumed baseline and resolve any drift. Keep the report or discard the three scratch files.

## Set a rollback test

The [satellite example](https://github.com/OpenRAE/rae/blob/main/examples/scenarios/satcom-release-poisoning.sdl.yaml)
separates `blue-revoke-artifact` from `blue-preserve-service`.
For a release test, record the artifact version before and after rollback.
Agree on an observation window and the maximum permitted interruption.
Declare success only with both version and service evidence. [Keep the run record](study.md).
