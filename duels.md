# Use the Duels dataset

[OpenRAE Duels](https://github.com/OpenRAE/duels) gives you records of two roles in the same exercise.
Version 1.0.0 covers BSidesNYC 2026. The exercise used [TechVault](participants.md) on LilRAE.
You can study these records without setting up a lab.

## Choose the unit of analysis

Start with the `episodes` table. The dataset contains 40 episodes and 80 role traces.
A trace records what happened for one role. The two traces from the same episode share the same exercise.

Suppose your question is “In how many episodes did both roles complete their tasks?”
Use one row per episode and compare its two role records. Even with complete data, the largest possible count is 40.

## Decide which episodes to include

Read the qualification information for each episode before calculating a rate.
State which values your analysis accepts. For a question that needs both traces, check that you have usable observations for both roles.

Keep the IDs of excluded episodes with the reason for each exclusion.
An episode can belong in the published collection and still lack an observation you need.

## Report what you counted

Report the dataset version, selection rule, number of episodes retained and number of pairs you could evaluate.
For example, suppose two episodes lacked a required observation. You could analyze at most 38 complete pairs.
A reader would need to know why the other two were missing to judge whether that affected the result.

Use the attribution information in the [dataset repository](https://github.com/OpenRAE/duels) when reusing the material under CC BY 4.0.
