# Usage

## Commands

| Command | Description |
|---------|-------------|
| `npm start demo-fast` | Two-step parallel demo |
| `npm start demo dashboard-showcase` | Four-step analytics dashboard |
| `npm start demo todo-app` | Four-step React + Express app |
| `npm start demo list` | List all available demos |
| `npm start plan "goal"` | Generate an execution plan |
| `npm start swarm plan.json` | Execute a saved plan |
| `npm start quick "task"` | Single-agent quick task |
| `npm start bootstrap ./repo "goal"` | Analyze a repo and generate a plan |

With a global install, replace `npm start` with `swarm`.

## Demo Scenarios

| Scenario | Steps | Approximate Duration |
|----------|------:|---------------------:|
| `demo-fast` | 2 | 3 min |
| `dashboard-showcase` | 4 | 5 min |
| `todo-app` | 4 | 15 min |
| `api-server` | 6 | 25 min |
| `full-stack-app` | 7 | 30 min |
| `saas-mvp` | 8 | 40 min |

Duration varies based on model latency and task complexity.

## Generating a Plan

To create an execution plan from a goal description:

```bash
npm start plan "build a REST API for user management"
```

This outputs a JSON plan file to `plans/` that you can review and edit before execution.

## Executing a Plan

Once you have a plan file:

```bash
npm start swarm plans/my-plan.json
```

The orchestrator will:
1. Parse the plan and build a dependency graph
2. Group independent steps into waves
3. Execute each wave in parallel on isolated branches
4. Verify each step's transcript for evidence
5. Merge verified branches to main

## Quick Mode

For single tasks that don't need a full plan:

```bash
npm start quick "add input validation to the signup form"
```

This runs one agent session and commits the result directly.

## Bootstrap Mode

Analyze an existing repository and generate a plan based on its structure:

```bash
npm start bootstrap ./my-project "add authentication"
```

Bootstrap mode examines the codebase, identifies the tech stack, and creates a plan tailored to the project.