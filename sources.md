# Versions, sources and support

Choose versions per task. The rows below describe separate examples reviewed on December 17, 2026.
Installing all of them together can select incompatible dependencies.

| Task | Version or source | What to check |
| --- | --- | --- |
| [First scenario](scenario.md) | [OpenRAE/rae v11.0.2](https://github.com/OpenRAE/rae/tree/v11.0.2) | Published `raes==11.0.2` on Python 3.14 |
| Current language and experiments | [Core source](https://github.com/OpenRAE/rae/tree/main) | Pin the specification revision when citing a rule |
| [Pack authoring](pack.md) | [env-packs v7.3.0](https://github.com/OpenRAE/env-packs/tree/v7.3.0) | Linux, Python 3.14 and a separate catalog |
| [TechVault](techvault.md) | [LilRAE v10.2.0](https://github.com/OpenRAE/lilrae/tree/v10.2.0) | [Pack 7.2.4](https://github.com/OpenRAE/env-packs/tree/v7.2.4/packs/techvault) with matching digest |
| [Shared range](bigrae.md) | [BigRAE v4.2.0](https://github.com/OpenRAE/bigrae/tree/v4.2.0) | Core 12 and pack tooling 7.2.3 in the reviewed stack. Confirm the deployment revision. |
| [Simulator integration](integration.md) | [Adapters research revision](https://github.com/OpenRAE/adapters/blob/0272949fa964920a7e06fb56f6d7051054756b5b/docs/researcher-guide.md) | Keep its core 3.3.0 environment separate |

## Where to ask or contribute

- For language rules, parsing, experiment contracts or the runtime, start with [OpenRAE/rae](https://github.com/OpenRAE/rae).
  Use the [migration roadmap](roadmap.md) to check where a component will live.
- For pack structure, kits and first-party content under `packs/`, use [OpenRAE/env-packs](https://github.com/OpenRAE/env-packs).
  For an independent catalog, contact the publisher named by the source revision.
- For local services or TechVault startup, use [OpenRAE/lilrae](https://github.com/OpenRAE/lilrae).
  For shared deployments or event management, use [OpenRAE/bigrae](https://github.com/OpenRAE/bigrae).
  Send access, cost and cleanup questions to your operator first.
- For simulator support, use [OpenRAE/adapters](https://github.com/OpenRAE/adapters).
  For paired research traces, use [OpenRAE/duels](https://github.com/OpenRAE/duels).
  For shared documentation checks, use [OpenRAE/doc-tools](https://github.com/OpenRAE/doc-tools).

For an ordinary defect, check existing issues in the owning project.
Include the public example, versions, expected outcome, actual diagnostic and smallest reproducible input.
For sensitive concerns, use the repository’s private security reporting instructions or your approved operator channel.
Keep customer information, tokens and raw private evidence out of public issues.
