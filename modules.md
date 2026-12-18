# Use a scenario module twice

You want to give two teams their own copies of the same briefing.
Copying the text by hand would make it hard to keep later corrections in sync.
An SDL module lets both teams refer to one file.

## Find the two uses of a shared file { #imports-and-reproducibility }

The [example scenario](https://github.com/OpenRAE/rae/blob/main/examples/scenarios/participant-control-context/twice-imported.sdl.yaml) imports `context-kit.sdl.yaml` twice.

```yaml
imports:
- source: local:context-kit.sdl.yaml
  namespace: alpha
- source: local:context-kit.sdl.yaml
  namespace: bravo
```

A **namespace** gives each use of the module a separate set of names.
For instance, both teams can have a participant called `red`.
To identify which one you mean, you also need the team’s namespace.

Open the [module](https://github.com/OpenRAE/rae/blob/main/examples/scenarios/participant-control-context/context-kit.sdl.yaml).
Find `privacy-instruction`. The file names versions `one` and `two` and records a digest for each.
Those digests let the reader check which version of the instructions a reference selects.

## Change one copy deliberately

If you edit the shared file, both imports still point to it.
To give only Alpha a revised module, publish a separate revision and change Alpha’s reference.
Check that Bravo still resolves to the original bytes. Review the selected and withheld instructions for both teams.

For a trusted checkout, the [Python reader](https://github.com/OpenRAE/rae/blob/main/implementations/python/packages/raes/parser.py)
can follow imports with `parse_sdl_file(Path("scenario.sdl.yaml"))`.
The single-file commands in the first lesson cannot load these dependencies.

## Read a submission without relying on local files

For a service that receives a collection of files, use `parse_sdl_sources` with the submitted paths, bytes and root filename.
This reader resolves local imports from that collection. It requires a digest pin and one matching entry in the importing file’s `raes.lock.json`.

The short example above shows namespaces. It omits those additional checks for submitted content.
For a test, omit one required file from an otherwise complete submission.
The parser should reject it even if your own checkout contains a copy.

See [how the parser resolves supplied sources](https://github.com/OpenRAE/rae/blob/main/docs/explain/sdl/supplied-source-parsing.md)
and [what to check when migrating to Go](roadmap.md#openrae-sdl-and-runtime).
