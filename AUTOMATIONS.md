# Automations

## Purpose

Automations exist to reduce operational friction, not remove judgment. They handle repeatable system maintenance, routine summaries, and trigger-based reminders.

## Scheduled Jobs

Typical cron-driven jobs include:

- morning state sync
- midday status check
- end-of-day closeout prompt
- weekly review preparation

These jobs prepare context, generate summaries, or queue work for review. They do not silently make consequential life decisions.

## Trigger-Based Actions

Typical triggers include:

- new health data arriving
- a task becoming overdue
- a calendar change that affects the plan
- a note tagged for follow-up

When a trigger fires, the system can:

- generate an updated summary
- suggest a replan
- open a review item
- notify the relevant functional agent

## Guardrails

- high-risk actions require explicit human approval
- health-related recommendations remain advisory
- automation logs should be reviewable
- failure states should degrade safely rather than cascade

## Example Automation Pattern

```text
Trigger -> Validate Context -> Propose Action -> Human Review if Needed -> Execute -> Log Outcome
```

## Operational Philosophy

The right automation is usually small, legible, and reversible. This repository documents those patterns at a high level rather than exposing the full implementation layer.
