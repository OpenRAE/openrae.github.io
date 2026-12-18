# How the SDL works

The Scenario Definition Language describes a world and the constraints that matter to an author.
YAML is one way to write it. The [section reference](https://github.com/OpenRAE/rae/blob/main/specs/sdl/sections.md)
defines its vocabulary. The [authority map](https://github.com/OpenRAE/rae/blob/main/specs/authority/authority-boundary.yaml)
locates the rules, schemas and examples that govern each part.

## From description to a run

| Stage | Question | Example |
| --- | --- | --- |
| Parse | Does the input have an accepted structure? | A list of links contains a name. |
| Validate | Do references and rules hold together? | The named network must exist. |
| Instantiate | Which member of the scenario family did we choose? | Bind a host choice and recheck constraints. |
| Compile and plan | What must a backend provide and observe? | Separate provisioning, orchestration and evaluation. |
| Realize | What did the backend actually supply? | Record the image and assigned resources. |
| Evaluate | What evidence bears on the objective? | Compare service observations with the required window. |

In the [first scenario](scenario.md), `nodes.web` describes a resource.
`infrastructure.web` requests a count and a link. A participant describes who can act.

A policy can restrict what that participant sees. Events can change the world during a run.
An objective states a result to evaluate. Authors can omit sections they do not need.

## Why two faithful runs can differ

An **exact** requirement fixes a value. A **constrained** choice permits alternatives within a boundary.
An **open** choice delegates a decision to the backend. For instance, an author could fix memory,
restrict the permitted images to a family and leave physical placement open.
An omitted field can also have a defined default. Check its contract before assuming freedom.

A backend may supply a value without offering a way to observe it.
Record that evidence gap separately from the allowed choice.
See [realization rules](https://github.com/OpenRAE/rae/blob/main/specs/formal/realization/README.md) and
[design intent](https://github.com/OpenRAE/rae/blob/main/docs/research/language-extensibility/design-intent.md).

## Imports and reproducibility

Open the [twice-imported scenario](https://github.com/OpenRAE/rae/blob/main/examples/scenarios/participant-control-context/twice-imported.sdl.yaml).
Follow the [shared descriptor](https://github.com/OpenRAE/rae/blob/main/examples/scenarios/participant-control-context/context-kit.sdl.yaml)
through `alpha` and `bravo`. Look for the pinned `privacy-instruction` asset and its revised version.
The namespaces keep the declarations separate even when their source bytes match.
Compare the participant context with the intent the author withholds.

For a trusted checkout, use the [Python file parser](https://github.com/OpenRAE/rae/blob/main/implementations/python/packages/raes/parser.py)
with `parse_sdl_file(Path("scenario.sdl.yaml"))`. For supplied files, use `parse_sdl_sources`
with the complete source set. Match each import to its digest and supply the adjacent `raes.lock.json`
where required.

Reject missing bytes or mismatched pins. Keep imports within the supplied set.
The single-file semantic commands in the first lesson cannot resolve this example.
See [supplied-source parsing](https://github.com/OpenRAE/rae/blob/main/docs/explain/sdl/supplied-source-parsing.md).

## Python and the Go port

The Python reader limits YAML input, builds typed models and checks references and cross-section rules.
It checks constraints again after parameter binding. A structurally valid family can still lack a selected member.

In the reviewed [Go package](https://github.com/OpenRAE/rae/blob/d0a0fd403108ec94942763abe0da9693ab0923b1/implementations/go/sdl/scenario.go), `sdl.Parse`
validates by default. `AuthoredScenario` exposes authored structure and `ParseSources` handles supplied inputs.
The typed document keeps internal state private. A caller works with copies.
The [infrastructure validator](https://github.com/OpenRAE/rae/blob/d0a0fd403108ec94942763abe0da9693ab0923b1/implementations/go/internal/sdl/authoring/semantic_infrastructure.go)
also checks the network link from our example. A matching diagnostic on one example has limited scope.

For migration, compare the same source, bindings, diagnostics and resulting plan on both sides.
Read the [roadmap](roadmap.md) before relying on a ported interface.
For deeper examples, see the [scenario collection](https://github.com/OpenRAE/rae/blob/main/examples/README.md).
