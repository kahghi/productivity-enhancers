# Prompts
## plan mode
Before we start building, interview me about this: 

What is the core problem this solves? Who is this for? What does success look like? What should this NOT do? 

Summarize it back to me before we write any code.

## creating skills
*without history*
Based ont he project I'm working on, what Claude Skills should I create?

*with history*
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

*Claude.md*
Based on this conversation, update Claude.md so this doesn't happen again.

*if Claude.md starts to bloat:*
Update Claude.md to remove anything that's no longer needed, contradictory, duplication information or unnecessary bloat impacting effectiveness.

## Result verification
Before you do any work, mention how you could verify that work.

*OR*
Please go back and verify all your work so far. 
Make sure you used best practices, were efficient, and didn't introduce any issues.

# References
https://youtu.be/qOvc9IUKEIc
https://www.youtube.com/watch?v=KWrsLqnB6vA