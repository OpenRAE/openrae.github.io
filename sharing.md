# Review an environment pack

A colleague sends you a copy of the library exercise. Can you use it in tomorrow’s class?
First check that the files belong together. Then check who supplied them, what you may share and whether your students can run the exercise.

## Read the pack without running its code { #read-diagnostics-safely }

Use the [pack tools from the tutorial](pack.md) with a local directory. Replace the path below if your pack has a different name.

```bash
raes-pack-check environments/library --json
```

The [consumer check](https://github.com/OpenRAE/env-packs/blob/v7.3.0/docs/public/checking.md) reads local files without contacting a server or executing pack code.
For example, `provenance.name-mismatch` means the ledger names a different pack from the manifest.

| Exit code | Next step |
| --- | --- |
| 0 | Continue to the publisher checks. |
| 1 | Inspect the reported file. Fix your draft or ask the sender for a corrected release. |
| 2 | Check the arguments and directory you supplied. |
| 3 | Record the tool version and error. The check itself failed. |

Leave executable tests and adapters alone until you have approval to run that code.

## Decide whether to trust the release { #review-a-release }

Compare the pack’s name and version with the release you requested.
Check the files against the publisher’s inventory. A digest is a fingerprint calculated from a file’s contents. Compare it with the value you obtained from the publisher.
If someone substituted both the files and the digest, they could still match.

When your policy requires a signature, verify it against a publisher identity you trust.
A basic CLI installation has no configured signature verifier. Hold the release if the required check is unavailable.
Use the [distribution guide](https://github.com/OpenRAE/env-packs/blob/v7.3.0/docs/public/distribution.md) for the publisher’s side of this process.

## Add components from two kits { #add-reusable-components }

A kit lets an author reuse a group of declarations across scenarios.
In the [monitoring example](https://github.com/OpenRAE/env-packs/blob/v7.3.0/docs/public/defensive-tooling-composition.md), the Wazuh kit supplies a manager, an indexer and a dashboard.
The Suricata kit supplies a sensor. The names a kit makes available to other parts of the scenario are its **exports**.

1. Review the two 1.0.0 releases and record the exact source revision.
2. Follow the guide’s kit commands with `--preview`. Check where each exported name appears and which files would change.
3. After an approved change, compare the SDL, dependency versions and `kit.materializations.json` with the preview.
   Check that operator files remain private.

You can now review what the author requested. To establish that the sensor receives traffic, you still need a live test.
See [how to maintain a kit](https://github.com/OpenRAE/env-packs/blob/v7.3.0/docs/public/kits.md) when a release changes.

## Check what a catalog will show { #project-a-catalog-entry }

From the [practice catalog](pack.md), use a temporary revision label for a local preview.

```bash
raes-pack-catalog environments/library --source-id workshop --source-revision draft-1 --preview
```

The draft lists version 0.1.0. Look for the purpose you wrote in `pack.yaml`.
The preview can also say `unknown` for audience and difficulty. It shows no declared runtimes and reports trust as unverified.
Which of those would prevent an instructor from choosing the exercise?

## Decide what to publish

Replace placeholder names, license and authorship details. Confirm that you have rights to share each file.
Check the source ledger and complete the required reviews. Resolve any conflicting pack identities with the [catalog owner](https://github.com/OpenRAE/env-packs/blob/v7.3.0/docs/public/catalog.md).

Use the immutable revision of the actual release in the published listing.
State which runtime and pack versions you rehearsed together, or say that the exercise has only had a file check.
For a course, [inspect the student download](teaching.md) before announcing it.
