# Agents

## Principles

Agents are defined by function, not persona. Chat-layer presentation styles may exist in the live system, but they are intentionally abstracted here. What matters is operational responsibility, decision boundary, and handoff behavior.

## Agent Roles

### Orchestrator

Primary coordinator for the system.

- builds the current operational picture
- selects which specialist should handle each task
- manages handoffs and sequencing
- escalates uncertainty to the human

### Planner

Turns goals into actionable structures.

- decomposes projects
- converts intent into task trees
- proposes daily and weekly plans
- balances ambition against realistic constraints

### Engineering Agent

Supports technical execution.

- drafts technical plans
- helps with code, tooling, and debugging tasks
- evaluates implementation tradeoffs at a high level
- documents technical decisions

### Research Agent

Handles exploration and synthesis.

- gathers background material
- compares approaches
- summarizes papers, tools, and concepts
- produces concise research briefs

### Health Analyst

Interprets health and recovery-related signals with caution.

- reviews structured health inputs
- highlights possible impacts on workload and routines
- suggests conservative adjustments
- flags situations that should not be automated

### Memory Manager

Maintains continuity over time.

- stores durable notes
- surfaces prior decisions and unfinished loops
- links current tasks to historical context
- helps prevent repeated mistakes

### Reviewer

Checks output quality before action.

- looks for missing assumptions
- checks coherence across plans and notes
- identifies weak reasoning or unclear priorities
- improves readability and structure

### Risk Auditor

Evaluates downside and boundary conditions.

- flags risky automations
- highlights conflicts between goals and constraints
- detects overreach, especially in health or financial contexts
- recommends when to slow down or require approval

### Automation Agent

Handles repeatable operational tasks.

- monitors triggers and schedules
- runs bounded workflows
- updates systems of record
- reports execution status back to the orchestrator

## Coordination Pattern

```text
Orchestrator
  -> Planner for structure
  -> Specialist for domain work
  -> Reviewer for quality
  -> Risk Auditor when consequences matter
  -> Human for approval or override
```

## Non-Goals

- agents are not framed as fictional characters
- agents are not treated as autonomous replacements for judgment
- agent boundaries exist to improve clarity, not create unnecessary complexity
