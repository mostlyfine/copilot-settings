# copilot-settings

GitHub Copilot customization assets for this workspace: reusable agents, prompts, skills, and supporting instructions for consistent development workflows.

## Quick Repository Map
- `.github/agents/` — packaged agent definitions for Copilot Chat.
- `.github/prompts/` — reusable prompt templates.
- `.github/skills/` — skills with instructions and bundled resources.
- `.github/instructions/` — global guidance (spec-driven workflow, Python standards).
- `.vscode/` — workspace settings.

## Assets

### Agents
- `code-review` agent for thorough reviews with security, quality, and testing focus: see [.github/agents/code-review.agent.md](.github/agents/code-review.agent.md).

### Prompts
- Explanation helper: [.github/prompts/explain-code.prompt.md](.github/prompts/explain-code.prompt.md).
- Prompt authoring guide with tool usage: [.github/prompts/prompt-builder.prompt.md](.github/prompts/prompt-builder.prompt.md).

### Skills
- Persistent memory for saving and recalling notes: [.github/skills/agent-memory/SKILL.md](.github/skills/agent-memory/SKILL.md).
- Guidance for creating new skills and bundled resources: [.github/skills/skill-creator/SKILL.md](.github/skills/skill-creator/SKILL.md).

### Instructions
- Copilot guidance for Python projects (structure, uv-based env, testing/linting): [.github/instructions/python.instructions.md](.github/instructions/python.instructions.md).
- Specification-driven workflow and documentation rules: [.github/instructions/spec-driven-workflow-v1.instructions.md](.github/instructions/spec-driven-workflow-v1.instructions.md).

## Quickstart
1. Browse assets above to find the agent, prompt, or skill that fits your task.
2. For prompts, open the file under `.github/prompts/`, adjust inputs, and reuse within Copilot Chat.
3. For skills, follow the `SKILL.md` guidance to trigger, save, or organize memories and to craft new skills with references and scripts.
4. Adding a new asset: mirror existing naming (`kebab-case`), keep instructions concise, and place files under the matching directory.
5. Commit using Conventional Commits (e.g., `docs(readme): add repository overview`).

## Contribution Guardrails
- Keep documentation concise and ASCII-only unless existing files require otherwise.
- Link to source files instead of duplicating large excerpts; prefer references in `SKILL.md` for detailed workflows.
- Preserve directory conventions under `.github/` and avoid adding auxiliary docs inside skills unless required by the skill.
- Follow Conventional Commits and repository coding standards documented in the instructions files.

## Reference
- [GitHub Copilot in VS Code settings reference](https://code.visualstudio.com/docs/copilot/reference/copilot-settings)
- [github/awesome\-copilot: Community\-contributed instructions, prompts, and configurations to help you make the most of GitHub Copilot\.](https://github.com/github/awesome-copilot)
- [anthropics/skills: Public repository for Agent Skills](https://github.com/anthropics/skills)

## License
This repository is licensed under the [MIT License](LICENSE).
