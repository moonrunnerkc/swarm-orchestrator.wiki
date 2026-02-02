# Execution Plans

Plans define what the orchestrator will execute. They're JSON files with a specific structure.

## Plan Structure

```json
{
  "goal": "Build a todo app with React frontend and Express backend",
  "createdAt": "2026-01-25T00:00:00.000Z",
  "steps": [
    {
      "stepNumber": 1,
      "agentName": "BackendMaster",
      "task": "Create Express server with CRUD endpoints for todos",
      "dependencies": [],
      "expectedOutputs": ["server.js with /api/todos endpoints"]
    },
    {
      "stepNumber": 2,
      "agentName": "FrontendExpert",
      "task": "Build React todo list component",
      "dependencies": [],
      "expectedOutputs": ["TodoList.tsx component"]
    },
    {
      "stepNumber": 3,
      "agentName": "TesterElite",
      "task": "Write integration tests",
      "dependencies": [1, 2],
      "expectedOutputs": ["Test suite with passing assertions"]
    }
  ],
  "metadata": {
    "totalSteps": 3,
    "estimatedDuration": "10-15 minutes"
  }
}
```

## Step Fields

| Field | Description |
|-------|-------------|
| `stepNumber` | Unique identifier for the step |
| `agentName` | Which agent executes this step |
| `task` | Specific, actionable task description |
| `dependencies` | Array of step numbers that must complete first |
| `expectedOutputs` | Artifacts this step should produce |

## Goal Type Detection

The plan generator analyzes goals and creates appropriate step sequences:

| Goal Type | Detection Keywords | Typical Steps |
|-----------|-------------------|---------------|
| API | rest, api, endpoint, graphql | Backend → Security → Tests → Integration |
| Web App | react, vue, frontend, dashboard | Frontend + Backend → Tests → DevOps → Integration |
| CLI Tool | cli, command-line, terminal | Backend → Tests → Integration |
| Library | library, package, sdk | Backend → Tests → Integration |
| Infrastructure | deploy, docker, kubernetes | DevOps → Security → Tests → Integration |

## Creating Plans

### From a Goal String

```bash
npm start plan "build a REST API for user authentication"
```

### From Bootstrap Analysis

```bash
npm start bootstrap ./my-repo "add rate limiting"
```

### Manual Editing

Plans are JSON files in `plans/`. You can edit them directly to adjust tasks, reorder steps, or change agent assignments.

## Validation

Plans are validated before execution:
- All referenced agents must exist
- Dependencies must reference earlier step numbers
- No circular dependencies allowed
- Maximum 20 steps per plan