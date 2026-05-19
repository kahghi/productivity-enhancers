# Prompts
## creating skills
based on my recent sessions, what tasks am i doing repeatedly that should be skills instead of one-off prompts? for each one, suggest a skill name and what context it would need

## audit
Audit my Claude Skills for:
1. Visibility:
    - Skills with high risk side effects (deploy, commit, send messages): add disable-model-invocation: true so Claude can't auto-fire.
    - Skills that are pure background knowledge users would never /run themselves: add user-invocable: false to hide from /menu

2. Deterministic vs non-deterministic:
    - Find any step inside a skill where AI is interpreting something that's actually a fixed, repeatable operation.
    - Suggest replacing those steps with a script saved inside the skill folder. Code = same result every time, no token cost.
    - Keep AI for the steps that need judgment.

3. Composability:
    - Flag any skill that duplicates logic another skill already has. Suggest extracting shared logic into a callable script or a smaller composable skill.

Show me the rewrites with a changelog of what changed and why.

## skill update
Review the back and forth I just had after using this skill, can we enhance the skill so this is handled automatically?

# Reference
https://youtu.be/qOvc9IUKEIc