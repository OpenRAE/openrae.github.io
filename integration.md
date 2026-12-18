# Test a backend integration

You wrote software that turns a scenario into requests for machines.
Before telling users which features work, separate the tests you ran against examples from those you ran against your own equipment.

## Run the example checks { #read-the-conformance-report }

Activate the virtual environment from [the library lesson](scenario.md).

```bash
raes conformance backend --profile provisioning-only --format text
```

The `provisioning-only` profile covers operations for supplying resources.
With version 11.0.2 you should see 38 checks pass. Look for `fixture-only` and `native conformance: false`.

A fixture supplies controlled inputs for a test. You could run this command on a laptop with no connection to your infrastructure.
That explains why the report cannot tell you whether your own software created a machine.

## Test the actual implementation

Choose the [profile](https://github.com/OpenRAE/rae/blob/main/docs/public/backends.md) that covers the operations you intend to support.
Name the implementation, release and profile revision in the report.

For a supported request, record the operation ID, status and resource you can observe.
For a request outside the profile, keep the diagnostic and check which field it identifies.
After an authorized live test, confirm that you can remove the resources and record what remains.

Compare failures with the [contract schemas](https://github.com/OpenRAE/rae/tree/main/contracts/schemas).
Publish the test conditions alongside the result so readers can tell which operations you exercised.

## Check simulator support { #evaluate-a-simulator-adapter }

For CybORG CAGE-2, the [adapter team’s research guide](https://github.com/OpenRAE/adapters/blob/0272949fa964920a7e06fb56f6d7051054756b5b/docs/researcher-guide.md)
describes the `cage2-research` pack. The reviewed revision uses core 3.3.0.
Keep it separate from the Python installation in the Hub lessons.

The pack includes a scenario and task, but the pinned core cannot verify a required part of the task’s reward calculation.
That blocks the native task in this revision. If your paper needs completed simulator runs,
check for a later [adapter release](roadmap.md#simulator-adapters) with evidence for that exact task before choosing it.

## Choose where to keep administrative access { #select-the-runtime-interface }

| What your application needs | Interface | Who holds state |
| --- | --- | --- |
| One local session | P0 | The running process |
| Recovery after a restart | P1 | One service with a private persistent store |
| Remote administration | P2 | An authenticated HTTP service in front of the P1 owner |

If a student asks for the next instruction, your application checks the student’s identity and assigned role.
It requests the permitted information from the service and returns only what that student may see.
Keep administrative tokens and direct access to the store inside the trusted service.
See the [control plane guide](https://github.com/OpenRAE/rae/blob/main/docs/public/guides/control-plane.md) before exposing any interface.
