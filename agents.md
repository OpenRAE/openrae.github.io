# Ask an agent to review a scenario

Suppose a teammate asks an agent to fix a file that fails validation.
A small review assignment lets you see what the agent checked before you give it permission to change anything.

Agents can start with [llms.txt](llms.txt). Each relative URL points to a Markdown guide under the same site root.

## Give the agent a specific assignment

Use a copy of the [library example](scenario.md#see-a-useful-failure) with the broken link to `stacks`.
Give the agent the file and this request.

```text
Review the supplied file. Leave the file and lab unchanged.
Identify the broken reference and propose a one-line patch.
If the validator is available, check the original file.
Report the tool version, command, exit status and diagnostic code.
Tell me which parts of your proposed repair you have tested.
If a required file or tool is missing, name it and stop.
```

## Check the proposed repair

The agent should point to the last entry in `infrastructure.catalog.links`.
Compare this proposed patch with its answer.

```diff
-      - stacks
+      - reading-room
```

For the broken file, the tutorial validator exits with status 1 and reports `sdl.validation`.
If the agent only read the file, it should label that as an expected result.
You can [test the edit yourself](scenario.md#see-a-useful-failure) without starting a lab.

## Find the tools installed on the host { #discover-the-available-tools }

If your application uses Model Context Protocol (MCP), ask the installed server which tools it provides.
The [core tool guide](https://github.com/OpenRAE/rae/blob/main/specs/agent-guidance/agent-guidance.yaml) describes the order of use.

| Question | Tools to request |
| --- | --- |
| What is installed and what uses has the project assessed? | `raes_tool_surface`, `raes_agent_guidance`, `raes_intended_use_profiles` |
| Which fields can I write? | `sdl_overview`, `sdl_section_reference` |
| Does the file pass the checks? | `sdl_validate`, then `sdl_design_assessment` for design feedback |
| What can a target provide and which claims have support? | `sdl_plan`, `sdl_claims_assessment` |

Preserve `not-assessed` in your report. If a standalone installation lacks files a tool needs,
record the missing dependency and use the command line for checks it supports.

## Approve a pack change in two steps { #review-a-pack-proposal }

The [pack server](https://github.com/OpenRAE/env-packs/blob/v7.3.0/docs/public/mcp.md) lets a host expose specific folders under short names.
Start with approved sources and writes disabled. Use `pack_search` and `pack_inspect` to find the intended release.
Read `pack_validate` and `pack_explain` before proposing an edit.

1. Review the inputs and scratch directory from `pack_compose`.
   With separate approval and `--allow-prepare`, `pack_prepare` creates temporary copies to calculate the changes.
2. Show the complete difference, destination and original revision to the person approving the write.
   Only use `pack_apply` with approval for those exact changes and a host configured with `--allow-writes`.

The server’s proposal handle identifies the changes. Only the human reviewer can authorize them.
If the base files change, prepare a new proposal. Validate the pack after applying it.
