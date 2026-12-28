# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate Mona's Project Pulse dashboard build.

## Orchestrator

- **Target model:** Claude Opus 5.5 (copilot)
- **Responsibility:** Coordinates the specialist agents, turns the Planner's strategy into phased tasks, delegates explicit file scopes, manages dependencies and parallel work, and verifies the integrated result.
- **Definition:** [.github/agents/orchestrator.agent.md](../.github/agents/orchestrator.agent.md)

## Planner

- **Target model:** Claude Opus 5.5 (copilot)
- **Responsibility:** Researches the repository and requirements, identifies dependencies and edge cases, and produces an ordered implementation plan for the Orchestrator.
- **Definition:** [.github/agents/planner.agent.md](../.github/agents/planner.agent.md)

## Designer

- **Target model:** Gemini 3.7 Flash (copilot)
- **Responsibility:** Defines and implements the dashboard's UI/UX, accessibility, responsive layout, visual hierarchy, and polished Project Pulse styling within assigned design files.
- **Definition:** [.github/agents/designer.agent.md](../.github/agents/designer.agent.md)

## Coder

- **Target model:** GPT-5.5 (copilot)
- **Responsibility:** Implements assigned application code and support configuration, follows repository patterns, and validates that behavior is clear and testable.
- **Definition:** [.github/agents/coder.agent.md](../.github/agents/coder.agent.md)
