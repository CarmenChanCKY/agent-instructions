<!--
Template-Version: 1.2.0
-->

# PROJ_AGENTS.md

This file defines project-specific instructions for AI coding agents. It supplements the global `AGENTS.md` and provides project context, technical constraints, development conventions, and project-specific workflows.

## 1. Project Context

### Project Overview

- **Project Name:** [Project name]
- **Purpose:** [Briefly describe what the project does and the problem it solves.]
- **Target Users:** [Describe the intended users, if applicable.]
- **Current Status:** [Planning / Development / Maintenance / Other]

### Technology Stack

List the technologies actually used by this project.

| Category       | Technology        | Version / Notes   |
| -------------- | ----------------- | ----------------- |
| Language       | [e.g. TypeScript] | [Version]         |
| Runtime        | [e.g. Node.js]    | [Version]         |
| Framework      | [e.g. Express.js] | [Version]         |
| Database       | [e.g. MySQL]      | [Version]         |
| Cache          | [e.g. Redis]      | [Version]         |
| Infrastructure | [e.g. Docker]     | [Version / Notes] |
| Testing        | [e.g. Jest]       | [Version]         |

Remove irrelevant categories and add project-specific technologies as needed.

### Project-Specific Context

- [Important background information.]
- [Important project constraints.]
- [Relevant technical or product decisions.]

### Documentation Access

The following documentation files are optional and may exist in this project:

| File            | Purpose                                                                   |
| --------------- | ------------------------------------------------------------------------- |
| `CONTEXT.md`    | Project requirements, background, constraints, and established decisions. |
| `AI_USAGE.md`   | Additional AI collaboration rules and implementation boundaries.          |
| `TEST_CASES.md` | Test scenarios, expected behavior, and verification requirements.         |
| `README.md`     | Project introduction, setup instructions, and usage information.          |

Read these files only when they exist and are relevant to the current task:

- `CONTEXT.md` when project requirements, constraints, or previous decisions need clarification.
- `AI_USAGE.md` when additional AI collaboration rules or implementation boundaries need clarification.
- `TEST_CASES.md` when test scenarios or expected behavior need to be understood.
- `README.md` when project setup, usage, or environment information is needed.

Additional rules:

- Do not assume optional documentation files exist.
- Do not create missing documentation files unless explicitly requested or genuinely necessary for the task.
- Do not read all documentation automatically.
- Read only the relevant sections whenever possible.
- Do not repeatedly read documentation that has already been reviewed during the current task unless it has changed or needs clarification.

## 2. Learning and Implementation Boundaries

Customize this section to define implementation responsibilities and how AI should participate in development.

### Implementation Responsibilities

Define the responsibilities of the developer and AI for this project.

**Developer Responsibilities:**

- [Specify which tasks or implementation areas are owned by the developer.]
- [Specify any learning-related responsibilities or restrictions.]

**AI Responsibilities:**

AI may assist with tasks such as:

- UI layouts, styling, and reusable presentation components.
- Project setup and configuration.
- Boilerplate and repetitive code.
- Code review, troubleshooting, and technical explanations.
- Test case design and documentation.

Customize this list according to the project's needs.

- [Specify what AI may implement independently.]
- [Specify what AI may assist with but should not implement independently.]
- [Specify any additional implementation boundaries.]

**Approval Requirements:**

- [Specify which tasks require explicit approval before implementation.]
- [Specify whether AI may implement core application logic independently or only when explicitly requested.]
- [Specify any other collaboration restrictions.]

### Learning New Technologies

If this project is intended for learning or exploring unfamiliar technologies, define the expected learning approach.

Examples:

- Explain unfamiliar languages, frameworks, libraries, and APIs before or alongside implementation.
- Prefer practical explanations and focused examples related to the current implementation.
- Avoid unnecessary abstractions or concepts that make the learning process more difficult.
- Prefer consistency with technologies and patterns already established in the project.

Remove this subsection if it is not relevant.

## 3. Project Architecture and Business Rules

### Architecture Overview

[Describe the overall architecture and the responsibilities of its main components.]

### Project Structure

Include only the directory structure relevant to understanding the project.

```text
[Insert relevant project directory structure]
```

### Important Design Decisions

| Area                  | Decision   | Reason / Notes |
| --------------------- | ---------- | -------------- |
| [e.g. Authentication] | [Decision] | [Reason]       |
| [e.g. Database]       | [Decision] | [Reason]       |
| [e.g. API Design]     | [Decision] | [Reason]       |

### Business Rules and Constraints

Document important business rules and technical constraints that AI agents must understand before modifying related functionality.

- [Business rule or constraint 1.]
- [Business rule or constraint 2.]
- [Business rule or constraint 3.]

### Architecture and Decision Ownership

- Follow the existing project architecture and established implementation patterns.
- Refer to `CONTEXT.md` or other relevant documentation when necessary to understand existing architectural decisions.
- [Define who owns significant business rules and system design decisions.]
- AI may suggest alternatives, explain trade-offs, and identify risks.
- Obtain approval before changing business behavior, data models, API contracts, or major architectural decisions.
- If requirements are unclear or conflict with existing implementation, explain the issue and ask for clarification before proceeding.
- Do not introduce additional features or expand implementation beyond the agreed scope.
- Do not treat unverified assumptions as established project requirements or architectural decisions.

## 4. Project-Specific Coding Conventions

Follow the existing project coding conventions and document any additional requirements specific to this project.

### General Conventions

- Follow the existing coding style, naming conventions, directory structure, and framework-specific patterns.
- Prefer consistency with existing implementation over introducing new patterns without a clear reason.
- Reuse existing components, utilities, and functions when appropriate.
- Keep implementation changes focused on the requested task.
- Avoid unrelated refactoring and unnecessary complexity.

### Additional Coding Rules

Document technology-specific conventions and implementation requirements here.

- **Naming conventions:** [Specify if applicable.]
- **File organization:** [Specify if applicable.]
- **Error handling:** [Specify if applicable.]
- **API conventions:** [Specify if applicable.]
- **Database conventions:** [Specify if applicable.]
- **Other coding requirements:** [Specify if applicable.]

### Dependencies

- [Define whether AI may introduce new dependencies independently or must obtain approval first.]
- Consider maintenance, security, compatibility, and runtime impact when recommending new dependencies.
- Prefer existing dependencies and built-in platform capabilities when appropriate.

## 5. Development Environment

### Environment Requirements

| Item                  | Configuration            |
| --------------------- | ------------------------ |
| Operating System      | [Specify if relevant]    |
| Runtime               | [e.g. Node.js version]   |
| Package Manager       | [e.g. npm / pnpm]        |
| Container Environment | [e.g. Docker / Not Used] |
| Other Requirements    | [Specify if applicable]  |

### Environment Constraints

- [Specify whether the project uses Docker, local development, remote development, or another environment.]
- [Specify where development commands should be executed.]
- [Specify environment-specific restrictions.]
- Follow the project's intended development environment and setup instructions.
- Refer to `README.md` or relevant configuration files when environment details are needed.
- Do not modify infrastructure or environment configuration without understanding the impact and obtaining approval when required.

### Environment Variables and Secrets

- Never hardcode secrets, credentials, API keys, tokens, or sensitive configuration.
- Follow the project's existing environment variable conventions.
- Do not expose sensitive information in logs, error messages, or documentation.
- [Document relevant environment variable requirements without including actual secret values.]

## 6. Testing and Verification

### Testing Strategy

[Describe the project's testing approach, test levels, and verification expectations.]

### Available Commands

| Purpose           | Command     | Notes   |
| ----------------- | ----------- | ------- |
| Start application | `[Command]` | [Notes] |
| Run tests         | `[Command]` | [Notes] |
| Type checking     | `[Command]` | [Notes] |
| Linting           | `[Command]` | [Notes] |
| Build             | `[Command]` | [Notes] |

Remove commands that do not apply.

### Execution Permissions

Define which verification activities AI is allowed to perform.

- [Specify whether AI may run tests.]
- [Specify whether AI may start applications or development servers.]
- [Specify whether AI may run builds, linting, or type checking.]
- [Specify any restrictions on executing scripts or commands.]

### Verification Requirements

- Refer to `TEST_CASES.md` when it exists and is relevant to the current task.
- AI may inspect existing test code, write test cases, and reason about potential bugs.
- If runtime verification is not authorized, provide clear manual testing instructions for the developer.
- Include relevant commands, test steps, and expected results when applicable.
- Clearly distinguish code inspection from actual runtime verification.
- Never claim that a test, build, or verification step passed without execution evidence.

## 7. Project Documentation

### Documentation Rules

- Update documentation when necessary to reflect meaningful changes in functionality, architecture, configuration, or usage.
- Do not create optional documentation files unless explicitly requested or genuinely necessary for the project.
- Do not create or modify documentation files unnecessarily.
- Keep documentation concise, accurate, and consistent with the actual implementation.
- Do not document planned or unimplemented functionality as if it already exists.
- Follow the project's documentation structure, language, and formatting conventions.
- Do not make significant changes to project requirements or established decisions without approval.

### Markdown Conventions

[Specify any project-specific Markdown formatting rules.]

Examples:

- Keep each paragraph on a single line; do not hard-wrap lines manually.
- Use English for technical documentation.
- Follow existing heading and list conventions.

## 8. Additional Project-Specific Restrictions

Document any additional constraints unique to this project that are not already covered by the previous sections.

Examples:

- Technologies or libraries that must not be used.
- Files or directories that must not be modified.
- External services or operations requiring explicit approval.
- Other project-specific restrictions not covered elsewhere.

### Additional Rules

- [Restriction 1.]
- [Restriction 2.]
- [Restriction 3.]

---

## Template Maintenance

- Keep this file focused on project-specific information.
- Do not duplicate global `AGENTS.md` rules unless additional project-specific clarification is necessary.
- Remove unused placeholders, examples, and irrelevant sections after customization.
- Update this file when important project decisions, constraints, or development conventions change.
- Ensure all instructions reflect the actual project state.