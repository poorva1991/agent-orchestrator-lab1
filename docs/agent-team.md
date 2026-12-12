# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate the build of Mona's Project Pulse dashboard. The custom agent team will separate planning, implementation, visual design, and coordination responsibilities.

| Agent | Target model | Responsibility | Agent definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 (copilot) | Coordinates the team, obtains a plan, divides the work into dependency-aware phases, delegates explicit file scopes, and verifies the integrated dashboard. | [.github/agents/orchestrator.agent.md](../.github/agents/orchestrator.agent.md) |
| Planner | Claude Opus 5.5 (copilot) | Researches the codebase and requirements, identifies dependencies and edge cases, and produces a practical implementation plan for the Orchestrator. | [.github/agents/planner.agent.md](../.github/agents/planner.agent.md) |
| Designer | Gemini 3.7 Flash (copilot) | Defines and implements the dashboard's user experience, accessibility, visual hierarchy, responsive layout, project cards, status badges, and priority treatment. | [.github/agents/designer.agent.md](../.github/agents/designer.agent.md) |
| Coder | GPT-5.5 (copilot) | Implements assigned application logic and support configuration, follows repository patterns, and validates the runnable dashboard implementation. | [.github/agents/coder.agent.md](../.github/agents/coder.agent.md) |
