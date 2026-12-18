# Technical roadmap

Reviewed December 17, 2026. These are engineering directions from the owning projects.
Milestones describe planned scope. Check the [version guide](sources.md) for the examples you can use today.

## OpenRAE SDL and runtime

The [Go migration plan](https://github.com/OpenRAE/rae/blob/d0a0fd403108ec94942763abe0da9693ab0923b1/docs/migration/go-cutover.md) keeps the SDL, schemas and machine-facing
command, MCP and HTTP contracts. The [Go implementation milestone](https://github.com/OpenRAE/rae/milestone/74)
tracks the cutover. The intended split puts the executable and control plane HTTP API in
`OpenRAE/runtime`. `OpenRAE/rae` retains the language, contracts, public Go modules and MCP server.

If your code imports Python modules, inventory those calls now.
Choose an equivalent command, API or Go module and compare fixtures before switching.
The plan removes the Python import API. Go cannot resume Python control-plane stores.
Finish or archive those runs with their original owner before migrating.

Other work covers [formal constraints and traces](https://github.com/OpenRAE/rae/milestone/80),
[validity](https://github.com/OpenRAE/rae/milestone/83), [conformance](https://github.com/OpenRAE/rae/milestone/61)
and [participant episodes](https://github.com/OpenRAE/rae/milestone/46).
For experiments, pin the contract revision alongside every claim.

## Environment packs

The [Go port](https://github.com/OpenRAE/env-packs/milestone/10) and [documentation work](https://github.com/OpenRAE/env-packs/milestone/11)
affect how authors compose, check and distribute packs.
Keep a representative pack, its lock data and expected diagnostics for comparison.
Track catalog and verifier limitations before changing a publishing process.

## LilRAE

Follow [sandbox work](https://github.com/OpenRAE/lilrae/milestone/42), [kit materialization](https://github.com/OpenRAE/lilrae/milestone/36)
and the [Go transition](https://github.com/OpenRAE/lilrae/milestone/44).
For local studies, retain the exact pack, adapter and host qualification.
Recheck containment and evidence collection on each candidate version.

## BigRAE

The shared range team tracks [on-premises design](https://github.com/OpenRAE/bigrae/milestone/46),
[AWS EKS](https://github.com/OpenRAE/bigrae/milestone/33) and [CTF communications](https://github.com/OpenRAE/bigrae/milestone/34).
The on-premises direction explores RKE2 and Proxmox/KVM.
Treat those targets as design work until deployment and teardown evidence covers your environment.
Use the [Google Cloud route](bigrae.md) only with operator qualification.

## Adapters, research data and documentation

Separate milestones cover [CybORG](https://github.com/OpenRAE/adapters/milestone/1),
[CyberBattleSim](https://github.com/OpenRAE/adapters/milestone/2) and [NASim](https://github.com/OpenRAE/adapters/milestone/3).
Check framework pins, task coverage and native reports independently.

The Hub’s next priorities are a recorded repeat across two labs and independent testing of the onboarding paths.
[Duels](https://github.com/OpenRAE/duels) supplies versioned research data. [Doc tools](https://github.com/OpenRAE/doc-tools)
supplies shared writing checks. Follow those repositories for changes to datasets and editorial tooling.
