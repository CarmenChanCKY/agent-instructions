# Agent Instructions

A collection of reusable instructions and templates for AI coding agents.

This repository provides a consistent way to define how AI coding agents should collaborate, operate, and follow project-specific requirements.

## Repository Structure

```text
agent-instructions/
├── AGENTS.md
├── TESTING_AGENTS.md
├── templates/
│   └── PROJ_AGENTS.template.md
├── VERSION
├── CHANGELOG.md
└── README.md
```

| File                                | Purpose                                              |
| ----------------------------------- | ---------------------------------------------------- |
| `AGENTS.md`                         | Global instructions for AI coding agents.            |
| `TESTING_AGENTS.md`                 | Testing-specific instructions for AI coding agents.  |
| `templates/PROJ_AGENTS.template.md` | Reusable template for project-specific instructions. |
| `VERSION`                           | Current repository version.                          |
| `CHANGELOG.md`                      | Record of changes between versions.                  |

## Usage

### 1. Set Up Global Instructions

Copy `AGENTS.md` into the root directory of your project.

It defines the general collaboration rules, implementation boundaries, security requirements, and code quality expectations for AI coding agents.

### 2. Set Up Testing Instructions

Copy `TESTING_AGENTS.md` into the root directory of your project alongside `AGENTS.md`.

It defines test case design, test integrity, database safety, and execution boundaries for AI coding agents.

### 3. Set Up Project-Specific Instructions

Copy `templates/PROJ_AGENTS.template.md` into your project root and rename it to `PROJ_AGENTS.md`.

Customize it to describe the project's:

- Purpose and scope.
- Technology stack.
- Architecture and business rules.
- Coding conventions.
- Development environment.
- Testing and verification requirements.
- Additional project-specific restrictions.

`PROJ_AGENTS.md` supplements the global `AGENTS.md` and should contain only project-specific instructions.

### 4. Customize the Template with AI

You can ask an AI coding agent to inspect your project and customize the template based on the actual codebase.

The agent should inspect the project structure, source code, and relevant configuration files before generating the project-specific instructions.

Use the following prompt:

```text
I have a reusable PROJ_AGENTS.template.md that defines project-specific instructions for AI coding agents.

Please customize this template for the current project.

Instructions:

1. Read the global AGENTS.md and PROJ_AGENTS.template.md if they exist.
2. Inspect the project structure, source code, and relevant configuration files to understand the project.
3. Identify the project's purpose, technology stack, architecture, coding conventions, development environment, and testing approach.
4. Replace template placeholders with information verified from the project.
5. Remove irrelevant sections, examples, and unused placeholders.
6. Do not invent requirements, business rules, architectural decisions, or technical constraints.
7. Treat CONTEXT.md, AI_USAGE.md, and TEST_CASES.md as optional documentation. Do not assume they exist or create them.
8. Do not duplicate rules already defined in the global AGENTS.md.
9. Ask me about important information that cannot be determined from the codebase instead of making assumptions.

Restrictions:

- Do not modify the original template or global AGENTS.md.
- Do not modify application code or implement features.
- Do not create additional documentation files.

Create the customized PROJ_AGENTS.md in the project root.

Finally, summarize the changes and list any unresolved questions requiring my confirmation.
```

**Review the generated `PROJ_AGENTS.md` before using it.** Confirm that project requirements, architectural decisions, and development constraints are accurate.

### Important Notes

- Keep the original `PROJ_AGENTS.template.md` unchanged as a reusable template.
- Each project should maintain its own customized `PROJ_AGENTS.md`.
- Do not copy project-specific assumptions or decisions back into the shared template unless they are useful as general guidance.
- Optional documentation such as `CONTEXT.md`, `AI_USAGE.md`, and `TEST_CASES.md` does not need to exist in every project.
- Avoid duplicating global instructions in project-specific files unless additional clarification is necessary.

## Optional Skills

`AGENTS.md` recommends these optional skills to support code quality and clear communication:

| Skill | Purpose | Source |
| --- | --- | --- |
| `clean-code` | Apply clean-code principles when writing, modifying, or refactoring code. | [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) |
| `plain-language` | Explain technical concepts clearly for readers with different levels of experience. | [arjunprabhulal/agent-skills](https://github.com/arjunprabhulal/agent-skills) |

These skills are optional. Do not install them without the user's explicit approval. See `AGENTS.md` for availability checks and installation instructions.

## Related Repository

[Knowledge Capture](https://github.com/CarmenChanCKY/knowledge-capture)

This repository serves a different purpose:

| Repository         | Purpose                                                               |
| ------------------ | --------------------------------------------------------------------- |
| Agent Instructions | Defines how AI coding agents collaborate and operate.                 |
| Knowledge Capture  | Captures reusable technical knowledge and learnings from development. |

They can be used together to support a more structured development and learning workflow.