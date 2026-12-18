# Package a classroom exercise

A second instructor wants to teach the [library exercise](scenario.md). You have the network file.
They also need to know what students should change, where the example came from and how to check it.

An **environment pack** is a directory that keeps those pieces together.
You will build a draft and test it before sharing it with another instructor.

## Create an empty catalog

Use Linux, Git, Bash and Python 3.14. The wizard uses a Linux operation to write the finished directory.
Start outside the previous lesson’s virtual environment. Keep the library file handy.

```bash
git init class-exercises
cd class-exercises
mkdir environments
python3.14 -m venv .venv
source .venv/bin/activate
python -m pip install 'raes-env-packs==7.3.0'
```

The new Git repository is a catalog of exercises. Each exercise gets its own directory under `environments/`.

## Preview and create the draft

```bash
raes-pack-new library --route minimal --yes --preview
```

Look for `pack.yaml` and `sdl/library.sdl.yaml` among the five proposed files.
The preview leaves `environments/` empty. If a folder called `library` already exists, start in a fresh catalog.

```bash
raes-pack-new library --route minimal --yes
```

Expect `created environments/library`. Open the new SDL file. It contains the name of the pack.
At this point the wizard can validate the draft, even though students have no network to inspect.

## Give the next reader a task

1. Save a fresh copy of [first.yaml](first.yaml){ download="library.sdl.yaml" } over the draft’s `sdl/library.sdl.yaml`.
   Use the original with 2 GiB of RAM so everyone starts with the same amount.
2. Open `pack.yaml`. Change the description to “Check which network the catalog uses and double the server memory.”
3. In `docs/concepts.md` ask students to identify the switch, change the memory and check the new plan.
4. Replace the placeholder in `docs/attack-path.md` with the steps for this file-only exercise.
5. In `docs/provenance-ledger.yaml`, set the first entry’s `name` under `sources` to “OpenRAE Hub library exercise”.
   Review the remaining source and license fields against the [pack format](https://github.com/OpenRAE/env-packs/blob/v7.3.0/docs/public/environment-packs.md).

## Test the handoff

```bash
raes-pack-check environments/library --json
```

Look for `"ok": true` and an empty diagnostics list. If the check reports a problem, start at the file it names.
Confirm that the scenario and pack both use `library`.

Now try the student instructions using only the draft. Can someone identify the original memory and tell whether it doubled?
Keep the answer key separate. Run `deactivate` when finished.
[Review the release details](sharing.md) before publishing the exercise.
