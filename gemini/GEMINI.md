# Agent Configuration Hub

## Project Purpose
This repository is a centralized collection of specialized instructions, system prompts, and configuration settings for various AI agents. It serves as a library of "agent brains" that can be plugged into different LLM interfaces.

## Repository Structure
Each sub-folder represents a specific agent or a specific domain of expertise.

- `gemini/`
  - `<agent-name>/`
    - `instructions.md`: The core system prompt and behavioral guidelines.
    - `README.md`: Short description of the agent's purpose and usage examples.
    - `CHANGELOG.md`: A record of updates to the agent's instructions or configuration.
    - `config/`: (Optional) Any specific parameters (temperature, model choice, etc.).

## Contribution & Use
1. **Adding Agents:** Create a new directory named after the agent's function.
2. **Standardization:** Every agent folder should at minimum contain an `instructions.md` and a `CHANGELOG.md`.
3. **Versioning:** When you adjust a prompt to fix a behavior (e.g., "Reduced word count"), document it in the agent's local `CHANGELOG.md`.
3. **Public Nature:** Since this is a public/shared resource, avoid any hardcoded personal data or secrets in the instruction files. Use placeholders like `{{USER_NAME}}` or `{{API_KEY}}` if necessary.

## Active Agents
- **e-mail-agents**: Specialized in drafting, sorting, and managing professional and personal correspondence.
