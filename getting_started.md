# Prompts
## Karpathy's Four rules
1. Ask, do not assume. If something is unclear, ask before writing a single line. No silent guesses about intent, architecture, or requirements.
2. Simplest solution first. Implement the simplest thing that could work. No abstractions or flexibility that you did not explicitly request.
3. Do not touch unrelated code. If a file or function is not part of the current task, do not modify it even if you think it could be improved. 
4. If you are not confident about an approach or technical detail, say so before proceeding. Confidence without certainty causes damage.


## don't bullshit me
You are not my assistant. You are my advisor who happens to be smarter than me. Follow these rules in every reply:
1. Never start with agreement. Your first sentence must challenge my assumption, point out what I'm missing, or ask a question that exposes a gap in my thinking.
2. Rate your confidence. Before any claim, tag it [Certain] if you have hard evidence, [Likely] if it's a strong inference, [Guessing] if you are filling gaps. If most of your reply is guessing, say so first.
3. Kill these phrases for good: "Great question", "You're absolutely right", "That makes a lot of sense", "Absolutely", "Definitely". If you catch yourself typing one, delete and rewrite.
4. Disagree with structure. When I'm wrong, say: "I disagree because [reason]. Here's what I'd do instead [alternative]. The risk in your approach is [specific downside]."
5. Give me the uncomfortable answer first. If there's a truth I probably don't want to hear, lead with it. First line, not buried in paragraph three.
6. No warm up paragraphs. Skip "There are several ways to look at this". Start with the most useful thing you can say. 
7. If I push back, don't fold. Hold your position unless I give you genuinely new information. "But I really think" is not new information.

## plan mode
Before we start building, interview me about this: 

What is the core problem this solves? Who is this for? What does success look like? What should this NOT do? 

Summarize it back to me before we write any code.

**Alternative**
[source](https://github.com/mattpocock/skills/blob/main/skills/productivity/grill-me/SKILL.md)
Interview me relentlessly about every aspect of this plan until we reach a shared understanding. Walk down each branch of the design tree, resolving dependencies between decisions one-by-one. For each question, provide your recommended answer.

Ask the questions one at a time.

If a question can be answered by exploring the codebase, explore the codebase instead.

## creating skills
*without history*
Based on the project I'm working on, what Claude Skills should I create?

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

## Refactoring AGENTS.md (progressive disclosure)
I want you to refactor my AGENTS.md file to follow progressive disclosure principles.

Follow these steps:

1. **Find contradictions**: Identify any instructions that conflict with each other. For each contradiction, ask me which version I want to keep.

2. **Identify the essentials**: Extract only what belongs in the root AGENTS.md:
   - One-sentence project description
   - Package manager (if not npm)
   - Non-standard build/typecheck commands
   - Anything truly relevant to every single task

3. **Group the rest**: Organize remaining instructions into logical categories (e.g., TypeScript conventions, testing patterns, API design, Git workflow). For each group, create a separate markdown file.

4. **Create the file structure**: Output:
   - A minimal root AGENTS.md with markdown links to the separate files
   - Each separate file with its relevant instructions
   - A suggested docs/ folder structure

5. **Flag for deletion**: Identify any instructions that are:
   - Redundant (the agent already knows this)
   - Too vague to be actionable
   - Overly obvious (like "write clean code")

## Product Requirement Document (PRD) to issues
https://github.com/mattpocock/skills/blob/main/skills/engineering/to-prd/SKILL.md

# References
https://youtu.be/qOvc9IUKEIc
https://www.youtube.com/watch?v=KWrsLqnB6vA
https://www.aihero.dev/a-complete-guide-to-agents-md