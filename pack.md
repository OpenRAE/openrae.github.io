# Create a pack

An environment pack gives a colleague a scenario, a manifest and the context to use it.
Create a draft in a disposable local Git repository. This tutorial uses its own example scenario.

## Prepare a catalog

Use Linux, Git, Bash and CPython 3.14. The wizard uses a Linux filesystem operation.
The published dependencies for this version require a newer Python than some guides list.
Start in an empty working directory and install into a separate environment.

```bash
python3.14 -m venv .venv
source .venv/bin/activate
python -m pip install 'raes-env-packs==7.3.0'
git init lesson-catalog
cd lesson-catalog
mkdir environments
```

## Inspect before writing

```bash
raes-pack-new example-pack --route minimal --yes --preview
```

The preview names five files. It leaves `environments/` empty.
If the wizard cannot find the catalog, check that you are in `lesson-catalog` and that `environments/` exists.

```bash
raes-pack-new example-pack --route minimal --yes
raes-pack-check environments/example-pack --json
```

Expect `created environments/example-pack` and then `"ok": true` with zero diagnostics.
If the name already exists, use a fresh catalog to preserve your earlier work.

## Read the draft like a recipient

1. Open `pack.yaml`. Find the identity, draft status and version. Replace the placeholder purpose with one task.
2. Open `sdl/example-pack.sdl.yaml`. Match the starting environment to the task.
3. Check `docs/concepts.md` and `docs/attack-path.md` for context and audience.
   Review `docs/provenance-ledger.yaml` for the origin of the material.
4. Repeat the check. A static pass still leaves authorship, rights, runtime support and live behavior to review.

Keep the catalog for [review and sharing](sharing.md).
When finished, run `deactivate` and discard only the scratch directory.
No remote or lab was created.

See the [wizard routes](https://github.com/OpenRAE/env-packs/blob/v7.3.0/docs/public/new-pack-script.md)
and [pack format](https://github.com/OpenRAE/env-packs/blob/v7.3.0/docs/public/environment-packs.md).
