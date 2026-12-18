# Versions and project contacts

Choose the example you intend to run. Different projects can require different versions of the same Python package.
These are the combinations used by the guides, reviewed December 18, 2026.

## Choose compatible versions

| You want to use | Version to check | Why it matters |
| --- | --- | --- |
| [Library exercise](scenario.md) | [Core 11.0.2](https://github.com/OpenRAE/rae/tree/v11.0.2), CPython 3.14 | The expected commands and diagnostics use this version. |
| [Pack wizard](pack.md) | [env-packs 7.3.0](https://github.com/OpenRAE/env-packs/tree/v7.3.0), Linux and Python 3.14 | The wizard needs a Linux filesystem operation. |
| [Local TechVault](techvault.md) | [LilRAE 10.2.0](https://github.com/OpenRAE/lilrae/tree/v10.2.0) with [pack 7.2.4](https://github.com/OpenRAE/env-packs/tree/v7.2.4/packs/techvault) | A new pack release can fail the adapter’s digest check. |
| [Shared workspace](workspace.md) | [BigRAE 4.2.0](https://github.com/OpenRAE/bigrae/tree/v4.2.0) uses core 12 and pack tooling 7.2.3 | The operator controls the installed versions and images. |
| [CAGE-2 example](integration.md#evaluate-a-simulator-adapter) | [Research revision](https://github.com/OpenRAE/adapters/blob/0272949fa964920a7e06fb56f6d7051054756b5b/docs/researcher-guide.md) with core 3.3.0 | The native task is blocked in this revision. |

Use separate environments for the file exercises, local range and simulator.
For a language rule, refer to the [specifications](https://github.com/OpenRAE/rae/tree/main/specs) at the revision used by your project.

## Find the team that owns a problem { #where-to-ask-or-contribute }

| Where the problem occurs | Start here |
| --- | --- |
| SDL parsing, validation, experiment records or runtime behavior | [OpenRAE/rae](https://github.com/OpenRAE/rae) |
| The wizard, kit tools or first-party example packs | [OpenRAE/env-packs](https://github.com/OpenRAE/env-packs) |
| A pack supplied by another organization | The publisher listed in the original catalog |
| A local lab or its TechVault adapter | [OpenRAE/lilrae](https://github.com/OpenRAE/lilrae) |
| A shared workspace, event or range | Contact the operator for access, billing and cleanup. Report software defects to [OpenRAE/bigrae](https://github.com/OpenRAE/bigrae). |
| A simulator | [OpenRAE/adapters](https://github.com/OpenRAE/adapters) |
| Records from the BSidesNYC dataset | [OpenRAE/duels](https://github.com/OpenRAE/duels) |
| The shared writing checks | [OpenRAE/doc-tools](https://github.com/OpenRAE/doc-tools) |

## Send a useful report

Check the project’s existing issues and contribution guide.
Give the maintainer one example they can run, the version you used, what you expected and the exact message you received.

For instance, a useful validation report includes a small synthetic scenario and the line that triggered the diagnostic.
If the issue involves private data or a security concern, use the project’s private reporting instructions or your approved operator channel.
Leave customer files, credentials and private run histories out of public reports.
