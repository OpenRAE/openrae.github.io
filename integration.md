# Integrate a backend

Start with the capabilities your scenario needs. A backend can support provisioning while leaving
orchestration, evaluation or evidence collection to other components.

## Read the conformance report

In the pinned [scenario environment](scenario.md), run the fixture suite.

```bash
raes conformance backend --profile provisioning-only --format text
```

In 11.0.2 the report shows 38 passing checks, `fixture-only` and `native conformance: false`.
This verifies how the example handles those named cases.
It gives no live result for your implementation.

1. Choose the [backend profile](https://github.com/OpenRAE/rae/blob/main/docs/public/backends.md) that corresponds to your operations.
   Record the target and version, profile digest and contract versions.
2. Map each requested operation to a supported capability, a receipt, status and observable end state.
   Include cleanup and unavailable observations.
3. Check one accepted and one unsupported request. Preserve diagnostics and compare their addresses.
   For a failed case inspect the relevant [contract schema](https://github.com/OpenRAE/rae/tree/main/contracts/schemas) and fixture together.
4. Report fixture and native results separately. Require evidence against the actual target
   before advertising a deployment capability.

## Select the runtime interface

| Profile | Appropriate use | Boundary |
| --- | --- | --- |
| P0 | A short-lived local process | State belongs to the running process |
| P1 | A durable owner that can recover state | Use the owner’s private store and recovery rules |
| P2 | Authenticated administration over HTTP | A trusted service fronts the durable owner |

Keep participant identity and authorization in the host application.
Give each participant only the view and operations their role allows.
Keep administrative tokens, store access and control objects with the host.
If the chosen interface cannot enforce that separation, stop.
Read the [control plane guide](https://github.com/OpenRAE/rae/blob/main/docs/public/guides/control-plane.md).

## Evaluate a simulator adapter

The [adapters researcher guide](https://github.com/OpenRAE/adapters/blob/0272949fa964920a7e06fb56f6d7051054756b5b/docs/researcher-guide.md)
describes the CybORG CAGE-2 research path. It uses a separate environment with the older core 3.3.0.
Treat this as unreleased research. The native task remains blocked.

A simulator demonstration and a native conformance report answer different questions.
Keep the pinned environment separate from current authoring tools.
Check the [adapter roadmap](roadmap.md) before committing a study to this path.
