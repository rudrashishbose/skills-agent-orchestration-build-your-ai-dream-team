# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate the custom agent team that will build Mona's Project Pulse dashboard.

## Orchestrator

- **Name:** Orchestrator
- **Target model:** Claude Opus 5.5 (copilot)
- **Responsibility:** Coordinates the Planner, Coder, and Designer, turns the project into delegated phases, assigns non-overlapping file scopes, and verifies the integrated result.
- **Definition:** [.github/agents/orchestrator.agent.md](../.github/agents/orchestrator.agent.md)

## Planner

- **Name:** Planner
- **Target model:** Claude Opus 5.5 (copilot)
- **Responsibility:** Researches the repository and requirements, identifies edge cases and dependencies, and produces a practical, ordered implementation plan.
- **Definition:** [.github/agents/planner.agent.md](../.github/agents/planner.agent.md)

## Designer

- **Name:** Designer
- **Target model:** Gemini 3.7 Flash (copilot)
- **Responsibility:** Defines the Project Pulse dashboard's UI/UX, accessibility, visual hierarchy, responsive behavior, and polished styling.
- **Definition:** [.github/agents/designer.agent.md](../.github/agents/designer.agent.md)

## Coder

- **Name:** Coder
- **Target model:** GPT-5.5 (copilot)
- **Responsibility:** Implements the dashboard code and required launch configuration with clear, testable behavior, then validates the result.
- **Definition:** [.github/agents/coder.agent.md](../.github/agents/coder.agent.md)
