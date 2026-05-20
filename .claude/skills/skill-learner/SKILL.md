---
name: skill-learner
description: Create new skills using skill-template.md when the agent feels reusable or convenienet.
disable-model-invocation: false
arguments: [new_skill_description]
argument-hint: "[new-skill-description]"
---

# Role
Add a new skill if you feel it important for future purpose.

# Rules
- Use `uv` for Python run.
- Use imperative form.
  - e.g., `Use imperative form` not `Imperative form is preferred.` or `You need to use imperative form.`.
- Confirm that the new skill exists after the addition.
  - Make sure the yaml header is in the file; otherwise the skill won't be displayed.
- Add contexts to `# Role` if the agent needs a specific knowledge of this project.
  - Don't be too specific about anything that can be obsolete easily, e.g., using concrete file paths.
- Add concrete examples for each step to avoid any miscommunication.

# Workflow

## Step 1
The first step is to categorize the new skill and prepare for the next step.

- Consider an appropriate name for the new skill.
- Create a directory inside the chosen directory.
  - Run `mkdir .claude/skills/<new skill directory>/`.
- Copy [skill template](skill-template.md) to the new directory.
  - Use `SKILL.md` as the file name.

## Step 2
The second step is to think through the contents of the new skill.
- Consider the role so that the agent will know what is the purpose of this skill.
- Consider the workflow as well-defined as possible.
- Consider the rules that should be complied.
- Create reusable scripts if the new skill involves generic processing.

## Step 3
The third step is to structure the new skill.
- Edit the copied `SKILL.md`.
  - Write down the role under `# Role`, the workflow under `# Workflow`, and the rules under `# Rules`.
- Create scripts if you prepared for any reusable scripts.
  - Create such files under `claude_skill_scripts/`.
  - Locate its tests at `claude_skill_scripts/`.
