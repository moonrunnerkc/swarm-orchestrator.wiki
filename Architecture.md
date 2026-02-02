# Architecture

## Execution Flow

```
Goal → Plan Generator → Wave Scheduler → Agent Branches → Verifier → Merge
```

### 1. Plan Generation

A goal is broken down into discrete steps, each assigned to a specialized agent. Steps declare dependencies on other steps.

### 2. Wave Scheduling

The scheduler analyzes the dependency graph and groups independent steps into waves. Steps within a wave execute in parallel.

Example:
- Wave 1: Steps 1, 2 (no dependencies, run in parallel)
- Wave 2: Step 3 (depends on Step 1)
- Wave 3: Steps 4, 5 (depend on Step 3, run in parallel)

### 3. Branch Isolation

Each step runs on its own git branch: `swarm/<execution-id>/step-N-agent`. This prevents conflicts between parallel agents.

### 4. Copilot CLI Execution

The orchestrator invokes `copilot -p` with a detailed prompt. The prompt includes:
- Task description
- Agent scope and boundaries
- Commit message guidelines
- Done definition criteria

Each session captures its transcript via the `--share` flag.

### 5. Transcript Verification

After execution, the verifier parses the transcript looking for evidence:
- Git commits made
- Tests executed with output
- Build commands run
- Files created or modified

Claims without supporting evidence are flagged as drift.

### 6. Merge

Verified branches merge to main. Failed steps retry up to three times before the run is marked incomplete.

## Key Modules

| Module | Purpose |
|--------|---------|
| `cli.ts` | CLI entry point, command parsing |
| `swarm-orchestrator.ts` | Parallel execution engine |
| `plan-generator.ts` | Plan creation and validation |
| `session-executor.ts` | Copilot CLI invocation |
| `verifier-engine.ts` | Transcript verification |
| `share-parser.ts` | Transcript parsing |
| `demo-mode.ts` | Demo scenario definitions |

## Dependency Graph

Plans form a directed acyclic graph (DAG). The scheduler performs topological sorting to determine execution order. Circular dependencies cause validation errors.