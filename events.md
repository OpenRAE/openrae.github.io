# Teach or join an event

## Join a capture the flag event

Use the organizer’s BigRAE CTF sign-in link. Your normal workspace login may lead to a different interface.
Check the event name, team, assigned range, clock and permitted activities in the briefing.

Locate the staff help channel before starting. If the assignment is missing or the environment stalls,
give staff the event and team identifiers. Leave recovery and lifecycle actions to the organizer.
See the [participant guide](https://github.com/OpenRAE/bigrae/blob/v4.2.0/docs/features/ctf.md).

## Prepare a class

Give students one observable task. For example, identify why the [first scenario](scenario.md)
passes parsing and fails validation after the edit. The learner should be able to restore the missing link.
Offer a text copy of the YAML and diagnostics for students who cannot use a live terminal.

Build a guided version with hints and an unguided version without them.
Follow [two-audience bundles](https://github.com/OpenRAE/env-packs/blob/v7.3.0/docs/public/two-audience-bundles.md).
Compare the scenario bytes and shared objective references across the two bundles.
Keep facilitator notes and answers restricted. Inspect the finished student bundle from a student account.
Withdraw any copy that includes the solution.

Rehearse with keyboard navigation, readable text and a fresh account.
If the lab is unavailable, use the [evidence exercise](evidence.md) and have pairs explain one missing observation.

## Rehearse a shared event

1. Determine the largest concurrent team count. Add the recovery pool and facilitator ranges.
   For 12 teams, two spares and one rehearsal range, check quota and budget for 15 ranges.
2. In a rehearsal tenant, verify enrollment, team isolation, briefing access and staff escalation.
   Check how a team learns that its assignment changed.
3. Rehearse recovery with a spare. Explain that scores can persist while guest state is lost.
   Confirm the replacement assignment before releasing the old one.
4. At close, reconcile the active, replaced and unused spare ranges against the operator inventory.
   Retain approved scores. Track teardown failures until the operator verifies cleanup.

Use the [organizer guide](https://github.com/OpenRAE/bigrae/blob/v4.2.0/docs/features/ctf-organizer-guide.md) for event-specific controls.
For capacity planning use measured results from your deployment. Historical attendance does not predict concurrent capacity.
