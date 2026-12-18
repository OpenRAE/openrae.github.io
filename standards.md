# Specify a standard and a reference example

Use a scenario to make a requirement reviewable. Publish the requirement, an example implementation
and a way to assess evidence separately. The following clause is illustrative.

## Map one clause to observations

> During the recovery window, restore access to clinical records and imaging while retaining an intact backup catalog.

Read [the hospital example](https://github.com/OpenRAE/rae/blob/main/examples/scenarios/hospital-ransomware-surgery-day.sdl.yaml).
Find `blue-restore-clinical-services`. Trace the following checks back to the named services.

| Clause element | Example identifier | Evidence to request |
| --- | --- | --- |
| Records available | `ehr-api-healthy` | A timestamped service check |
| Imaging available | `pacs-archive-healthy` | An archive availability observation |
| Catalog intact | `backup-catalog-intact` | A check against the agreed baseline |
| Time boundary | `recovery-window` | Start and end events on the declared clock |

Freeze the required outcomes, clock, measurement method and acceptance rule.
List the choices that vendors may vary, such as placement. State which inputs must remain exact.
An implementation can meet the rule with a different layout if the rule permits it.

## Define the assessment

A proposition expresses a fact that can come from a declaration or observation.
A precondition concerns the starting state. An invariant must hold across the stated interval.

A postcondition concerns the required result. In `objectives.success.assertions` use the permitted
invariant or postcondition references. A condition can probe a fact. Define any graded score separately.
Check the [assertion semantics](https://github.com/OpenRAE/rae/blob/main/specs/formal/objectives/proposition-and-assertion-semantics.md)
for the applicable revision.

- **True** means the available evidence establishes the assertion under the rule.
- **False** means the evidence contradicts it. Retain the observation that failed.
- **Unknown** means the evidence cannot decide it. Request the missing observation.
- **Unsupported** describes a facility the assessor lacks. Report the capability gap separately.

## Publish the comparison package

Include a normative clause, a versioned [pack](pack.md), a reference implementation,
an expected passing trace, a failing trace and a case with missing evidence.
Ask another implementer to classify all three before adopting the rule.

For domain-specific vocabulary, publish the namespace, owner, revision and digest.
List support for each operation separately. Reject a submission that gives only a profile name.
See [domain profiles](https://github.com/OpenRAE/rae/blob/main/docs/explain/reference/domain-profiles.md) and
[backend conformance](integration.md). Any certification decision belongs to the issuing body.
