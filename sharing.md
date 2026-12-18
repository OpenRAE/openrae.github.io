# Review and share a pack

Start with a [local draft](pack.md) or an intact release directory from an approved source.
Keep the original bytes available for comparison.

## Read diagnostics safely

```bash
raes-pack-check environments/example-pack --json
```

The [consumer check](https://github.com/OpenRAE/env-packs/blob/v7.3.0/docs/public/checking.md) reads local material offline.
Exit 0 means the static check passed. Exit 1 indicates content problems.
For 2 check the command and arguments. For 3 record the tool failure and version.

Use the diagnostic location to repair your own draft. Request a replacement for a defective release.
Reserve author tests and executable adapters for code you have independently approved.

## Add reusable components

A kit contains declarations you can add to a pack. Its exports are the names other components may use.
In the [defensive composition tutorial](https://github.com/OpenRAE/env-packs/blob/v7.3.0/docs/public/defensive-tooling-composition.md),
Wazuh exports a manager, indexer and dashboard. Suricata exports a sensor.

1. Pin the source commit. Inspect both 1.0.0 releases, parameters, license and visibility.
2. Use the guide’s kit add commands with `--preview`. Review namespaces, exported names,
   local assets, dependencies and proposed changes. Resolve conflicts before accepting a write.
3. Compare the resulting SDL, lock information and `kit.materializations.json` with the proposal.
   Preserve operator-only asset visibility. Repeat the static check.

The result is ordinary SDL. Live telemetry still needs a backend and a separate test.
See the [kit guide](https://github.com/OpenRAE/env-packs/blob/v7.3.0/docs/public/kits.md) for updates.

## Project a catalog entry

Use this sample revision only for a local preview of the tutorial draft.

```bash
raes-pack-catalog environments/example-pack --source-id my-catalog --source-revision 1111111111111111111111111111111111111111 --preview
```

Expect one draft, with unknown audiences and difficulty, no declared runtimes and unverified trust.
For a real entry use the immutable source revision containing the pack.
Resolve conflicting identities with the catalog owner. Keep restricted metadata in its authorized catalog.
The [catalog guide](https://github.com/OpenRAE/env-packs/blob/v7.3.0/docs/public/catalog.md) defines these fields.

## Review a release

Check that the identity, version, inventory, declared rights and ledger match the intended source.
A digest tells you which bytes you received. To authenticate the publisher you also need a verified
signature and a trusted identity. The basic CLI installation alone lacks a configured signature verifier.
If policy requires one, stop until the approved verifier can establish the result.

Record the verifier result, rehearsal environment, unresolved limitations and support contact.
Follow the [distribution guide](https://github.com/OpenRAE/env-packs/blob/v7.3.0/docs/public/distribution.md) for the publisher’s process.
For a classroom, [separate the audience bundles](events.md).
