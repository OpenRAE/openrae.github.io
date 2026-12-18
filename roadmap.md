# What is changing in OpenRAE

If you are choosing tools for a class or study, start with the [versions used in the guides](sources.md).
The links below point to the projects’ engineering plans as reviewed on December 18, 2026.
A milestone groups work that may still change. Check the release you intend to use before committing to a date.

## Moving from Python to Go { #openrae-sdl-and-runtime }

The [migration plan](https://github.com/OpenRAE/rae/blob/d0a0fd403108ec94942763abe0da9693ab0923b1/docs/migration/go-cutover.md) changes how applications call OpenRAE.
After the planned transition, `OpenRAE/runtime` will publish the `raes` executable and the administration HTTP API.
`OpenRAE/rae` will publish the Go modules, SDL, contracts and MCP server.

If your code imports `raes` or `raes_*`, list those imports now.
The plan removes the Python import API. Decide which calls can use the command line, HTTP, MCP or a Go module.

For example, the [Python reader](https://github.com/OpenRAE/rae/blob/main/implementations/python/packages/raes/parser.py) provides `parse_sdl_file`.
In the [Go implementation](https://github.com/OpenRAE/rae/blob/d0a0fd403108ec94942763abe0da9693ab0923b1/implementations/go/sdl/scenario.go), `sdl.Parse` validates by default.
`AuthoredScenario` represents the written structure and `ParseSources` reads a supplied collection of files.

Test the [library file and its broken link](scenario.md#see-a-useful-failure) in both implementations.
Compare the diagnostic location and code with the [Go reference check](https://github.com/OpenRAE/rae/blob/d0a0fd403108ec94942763abe0da9693ab0923b1/implementations/go/internal/sdl/authoring/semantic_infrastructure.go).
Then compare your own imports, selected values and plans before switching.

**Finish or archive active Python runs first.** The planned Go runtime cannot resume a run from a Python control-plane store.
Follow the [Go milestone](https://github.com/OpenRAE/rae/milestone/74) for the release that makes the change.

## Language and research

Work on [formal constraints and traces](https://github.com/OpenRAE/rae/milestone/80) and [validity](https://github.com/OpenRAE/rae/milestone/83)
affects the conclusions you can draw from a run.
If your study depends on a particular observation, record the rule and version you used.
Check [participant episodes](https://github.com/OpenRAE/rae/milestone/46) for changes to how a trial ends
and [conformance](https://github.com/OpenRAE/rae/milestone/61) for which capabilities a test covers.

## Packs and authoring tools

The pack project tracks its own [Go implementation](https://github.com/OpenRAE/env-packs/milestone/10)
and [author documentation](https://github.com/OpenRAE/env-packs/milestone/11).
Before changing tools, keep a known pack, its dependencies and the diagnostics you expect.
Use them to check that your next release still gives recipients the same files.

## LilRAE

The team is working on [isolation](https://github.com/OpenRAE/lilrae/milestone/42),
[turning kit choices into lab files](https://github.com/OpenRAE/lilrae/milestone/36) and [the Go transition](https://github.com/OpenRAE/lilrae/milestone/44).
For a course, keep the tested host and pack versions available until you have rehearsed startup, evidence collection and reset on the candidate release.

## BigRAE

The [on-premises design](https://github.com/OpenRAE/bigrae/milestone/46) considers RKE2 and Proxmox/KVM.
Other milestones cover [AWS EKS](https://github.com/OpenRAE/bigrae/milestone/33) and [event communications](https://github.com/OpenRAE/bigrae/milestone/34).
The [shared lab guide](workspace.md) assumes a qualified Google Cloud installation.
If a different platform is essential, ask for a deployment demonstration there before booking an event.

## Simulator adapters

The adapter projects track [CybORG](https://github.com/OpenRAE/adapters/milestone/1),
[CyberBattleSim](https://github.com/OpenRAE/adapters/milestone/2) and [NASim](https://github.com/OpenRAE/adapters/milestone/3) separately.
For a paper, look for a completed run of your particular task and a record of how the team collected the results.

## Hub and documentation

The Hub team plans to record a second lab repeating a published exercise and test the instructions with independent readers.
Until then, the [repeat checklist](repeat.md) gives both labs a place to record differences.
Use [the project directory](sources.md#where-to-ask-or-contribute) to report gaps in a specific tool.
