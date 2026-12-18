# Turn a requirement into a test

Suppose a working group asks suppliers to demonstrate that a hospital can recover its clinical systems after an outage.
One supplier shows that its servers started. Another demonstrates that staff can retrieve records and images.
Would both pass your test?

## Find the ambiguity

A draft that says “restore clinical services promptly” leaves two decisions to the supplier.
Which services must work? When does the allowed time expire?

The [hospital scenario](https://github.com/OpenRAE/rae/blob/main/examples/scenarios/hospital-ransomware-surgery-day.sdl.yaml)
gives us a concrete starting point. Its objective `blue-restore-clinical-services` names three checks and a recovery window.
The rule below is an illustration for a working group.

## Write a clause two suppliers can test

> Within 30 minutes of the declared start of recovery, the test client must retrieve the specified patient record and image.
> At the final check, the backup catalog must match the approved baseline.

Supply synthetic records, the expected response to each request, a clock and the baseline catalog.
Specify when to start the timer and how the client records a successful response.
Leave the choice of storage system and machine placement to the supplier if neither matters to the requirement.

The 30 minutes belong to this example. The scenario’s `recovery-window` has its own timing parameters.
Check that the configured window and the lab clock implement the published time limit before assessing a supplier.

## Connect the clause to a scenario

| What to check | Identifier in the example | What an assessor needs |
| --- | --- | --- |
| Access to medical records | `ehr-api-healthy` | A timestamped response with the expected record |
| Access to images | `pacs-archive-healthy` | A timestamped response with the expected image |
| Integrity of the backup catalog | `backup-catalog-intact` | A comparison with the baseline at the final check |

A health check might test only whether a service answers.
Inspect what each check does before using it as evidence that the client retrieved the right record.

In SDL, a **proposition** states a fact, such as “the catalog matches the baseline.”
A **postcondition** requires a fact at the end. An **invariant** requires it throughout an interval.
If you require continuous integrity, one final comparison is insufficient.
The [assertion rules](https://github.com/OpenRAE/rae/blob/main/specs/formal/objectives/proposition-and-assertion-semantics.md)
explain which assertions a scenario objective can use.

## Demonstrate one implementation

Publish the clause with a [versioned pack](pack.md) and a reference implementation.
For this example, supply a test client that uses the agreed patient and image IDs. Have it record each request, response and time.
Include the catalog comparison and instructions for starting the clock.

Label the parts other suppliers may replace. Give an independent reviewer the three cases below and ask them to reproduce your verdicts.

## Judge three submissions { #define-the-assessment }

Assume the catalog matched in every case.

| Records returned | Image returned | Verdict |
| --- | --- | --- |
| Minute 12 | Minute 24 | True. Both requests met the deadline. |
| Minute 12 | First success at minute 34 | False. The image was late. |
| Minute 12 | Log missing | Unknown. Request the client record. |

If a supplier cannot record image retrieval at all, report that capability as unsupported.
An issuing body can decide how to treat an unknown result in its certification process.

## Describe support for a shared vocabulary { #publish-the-comparison-package }

A domain profile gives a group a shared set of terms and rules. Identify the profile by namespace, publisher, revision and digest.
A name like “Clinical recovery” alone cannot tell an assessor which version a supplier used.

Ask the supplier to list each operation it supports. For example, a tool might read the profile and check its fields,
while a separate runner performs the timed requests.
Use the [profile reference](https://github.com/OpenRAE/rae/blob/main/docs/explain/reference/domain-profiles.md) and [backend tests](integration.md) to document that distinction.
