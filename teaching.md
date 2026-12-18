# Teach a lesson with two levels of help

Your students should be able to explain why a network description can look correct and still refer to a missing network.
You can teach this lesson from a printed sheet, in a browser or with the OpenRAE command line.

## Give both groups the same problem

Use the [library network](scenario.md). Change its last line to `- stacks` and leave everything else as written.
Give every student the same file. Ask them to identify where the server connects and which line they would change.

Decide how you will mark the answer before distributing the materials.
A good answer names the missing destination, identifies the declared network and explains why the change works.

## Prepare hints and an answer key

Give one group a hint to compare the last line with the names under `nodes`. Let the other group work without a hint.
Follow the [audience bundle guide](https://github.com/OpenRAE/env-packs/blob/v7.3.0/docs/public/two-audience-bundles.md) to keep the scenario and objectives identical.

Keep the solution in the instructor materials. The link needs to name `reading-room`.
The file can parse because `stacks` is a valid name, but validation cannot find a network with that name.

## Rehearse the lesson without a terminal

Open each finished download with student permissions.
Confirm that a keyboard user can read the entire file and that neither group can open your answer key.

For students without Python, supply the two outputs `parse: success` and `validate: invalid` in plain text.
Ask for the same explanation. If a lab is unavailable on the day, everyone can still complete the lesson.

## Size a live event and plan recovery { #rehearse-a-shared-event }

For a BigRAE event, assign staff to handle sign-in problems and lab replacements.
Budget for the maximum simultaneous demand. Twelve teams with one lab each, two spares and one staff lab require capacity for 15 ranges.

Rehearse a team move before the event. Confirm what happens to scores and files, who tells the team and how they find the replacement.
Give participants the [event sign-in instructions](events.md).

## Account for every range at close

Compare the organizer inventory with the original assignments, replacements, staff labs and unused spares.
Record the final state of each range. Keep unresolved cleanup on the staff list until the operator confirms removal.

Use the [organizer manual](https://github.com/OpenRAE/bigrae/blob/v4.2.0/docs/features/ctf-organizer-guide.md) for staff permissions and event controls.
Check [retained evidence](hosting.md) separately from the machines.
