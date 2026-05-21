# HVE Core, simplified

HVE Core is a set of ready-made AI helpers for GitHub Copilot. Think of it as a toolkit that teaches Copilot how your team wants work done. It includes four kinds of building blocks that work together. The full library lives at https://github.com/microsoft/hve-core.

- Prompts: short commands that start a task
- Agents: specialist helpers that do multi-step work
- Instructions: coding rules that apply automatically
- Skills: small tools the agents can run when they need to do something specific

## How it works (in plain terms)

When you ask Copilot for help, HVE Core routes the request through a simple flow:

1. A prompt starts the workflow
2. The prompt calls an agent
3. The agent follows any relevant instructions
4. The agent can run skills if needed

This keeps work consistent and easier to repeat across projects.

## First-time setup (quick)

1. Install the HVE Core or HVE Core All extension in VS Code
2. Open your project and open Copilot Chat
3. Pick an agent from the agent picker
4. Start a conversation

You can start immediately. The full power comes from RPI: Research, Plan, Implement. Instead of "write code now," you ask for research first, then a plan, then implementation.

## Simple examples for each type (real files from HVE Core)

### Prompt example

Use a slash command to start a guided workflow:

/task-research

This is backed by the prompt file:
https://github.com/microsoft/hve-core/blob/main/.github/prompts/hve-core/task-research.prompt.md

### Agent example

Pick the Task Researcher agent and ask:

"Research how login with email and password should fit into this codebase."

It produces a research summary and can hand off to planning. Agent details:
https://github.com/microsoft/hve-core/blob/main/.github/agents/hve-core/task-researcher.agent.md

### Instruction example

Instructions apply automatically based on file type or location. Example rule:

- applyTo: **/.copilot-tracking/pr/**

This instruction guides how PR tracking files are written. Details:
https://github.com/microsoft/hve-core/blob/main/.github/instructions/pull-request.instructions.md

### Skill example

Skills are tools agents can run. Example: a video to GIF conversion skill using FFmpeg. It can run scripts instead of giving manual steps. Details:
https://github.com/microsoft/hve-core/blob/main/.github/skills/experimental/video-to-gif/SKILL.md

## Which collection should I install?

- HVE Core All: everything, best for exploring
- HVE Core: the flagship RPI set
- Installer: pick specific collections for your team

## Quick start workflow (RPI in 3 lines)

1. Ask: "Research how this feature should work in this codebase."
2. Ask: "Create a plan with steps and files to change."
3. Ask: "Implement step 1 and show the diff."

That is HVE Core in simple terms: a clear way to turn Copilot into a predictable, team-friendly workflow.

## Want to go deeper (still simple)

- Start here: https://microsoft.github.io/hve-core/
- Getting started guide: https://github.com/microsoft/hve-core/blob/main/docs/getting-started/README.md
- RPI workflow overview: https://github.com/microsoft/hve-core/blob/main/docs/rpi/README.md
- Agents catalog: https://github.com/microsoft/hve-core/blob/main/docs/agents/README.md
- How prompts, agents, instructions, skills connect: https://github.com/microsoft/hve-core/blob/main/docs/architecture/ai-artifacts.md
