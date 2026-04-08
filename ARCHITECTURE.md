# Architecture

## Overview

The system is organized as a layered personal operations stack. Each layer has a distinct role:

- `Hermes`: interprets state, coordinates agents, and proposes next actions
- `OpenHealth`: supplies structured personal state, especially health-related signals
- `Tools`: execute concrete actions such as creating tasks, updating plans, logging notes, or scheduling work
- `Human`: validates context, overrides bad assumptions, and owns final decisions

## Layer Model

```text
                 +----------------------+
                 |        Human         |
                 | goals, values, veto  |
                 +----------+-----------+
                            ^
                            |
                            v
                 +----------------------+
                 |        Hermes        |
                 | memory, planning,    |
                 | orchestration, triage|
                 +----+-----------+-----+
                      ^           |
                      |           v
          +-----------+--+   +----+------------------+
          | OpenHealth  |   | Tools / Integrations   |
          | state input |   | tasks, notes, calendar |
          +-------------+   +------------------------+
```

## Operating Principle

The architecture is built around a simple loop:

1. observe current state
2. interpret what matters
3. route work to the right capability
4. execute only with appropriate human oversight
5. review outcomes and update future behavior

## Functional Layers

### 1. State Ingestion

This layer collects information about the current condition of the system:

- health signals from `OpenHealth`
- open tasks and deadlines
- notes, journal entries, and recent context
- calendar commitments and availability

The purpose of this layer is not just storage. It creates an operational snapshot of the day.

### 2. Interpretation And Planning

`Hermes` acts as the system brain. It turns raw inputs into structured decisions:

- what needs attention now
- what should be deferred
- what requires specialist analysis
- what carries elevated risk or ambiguity

This layer also maintains continuity across days by preserving priorities, ongoing projects, and unresolved issues.

### 3. Agent Coordination

Specialized agents are invoked for bounded tasks such as research, engineering support, review, or health analysis. They do not operate as independent authorities. They are subordinate functional units within the orchestration layer.

### 4. Execution

Execution happens through tools rather than free-form conversation alone. Typical actions include:

- creating or updating tasks
- drafting plans
- logging decisions
- preparing summaries
- triggering automations

This separation helps keep planning distinct from action.

### 5. Human Governance

The human remains the decision-maker. This is critical for:

- ambiguous tradeoffs
- value-laden choices
- health-related interpretation
- risk acceptance
- confirming whether a proposed action is appropriate

## Information Flow

```text
Inputs -> Snapshot -> Triage -> Specialist Work -> Recommendation -> Human Approval -> Action -> Logging
```

## Design Constraints

- keep reasoning legible
- keep execution auditable
- avoid full autonomy in domains that require judgment
- prefer structured loops over ad hoc prompting
- treat health and personal behavior data as high-sensitivity input

## What Is Abstracted

This document does not expose:

- private prompts
- internal scoring logic
- hidden routing policies
- implementation-specific integrations
- detailed automation credentials or infrastructure

Those details are intentionally omitted. The repo is meant to communicate architecture, not operational secrets.
