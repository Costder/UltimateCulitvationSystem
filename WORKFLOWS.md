# Workflows

## Morning Check-In

Objective: establish the operational state of the day before execution begins.

Flow:

1. pull current health, sleep, schedule, and task signals
2. build a short state summary for the day
3. identify hard constraints such as meetings, fatigue, or recovery needs
4. select top priorities and reject low-value work
5. generate a focused plan that the human can accept or modify

Typical outputs:

- day summary
- top three priorities
- known risks
- recommended intensity level

## Task Routing

Objective: send work to the right capability instead of treating all requests the same.

Examples:

- a technical implementation issue routes to the `Engineering Agent`
- a literature question routes to the `Research Agent`
- a planning problem routes to the `Planner`
- a risky or ambiguous action routes through the `Risk Auditor`

The routing rule is simple: match work to function, then require review where consequences are material.

## Health-Aware Decisions

Objective: adapt plans to physical and mental state instead of assuming a static level of capacity.

Example flow:

1. `OpenHealth` indicates poor sleep and elevated recovery load
2. `Health Analyst` interprets the signal conservatively
3. `Planner` reduces expected cognitive load
4. `Orchestrator` shifts deep work later or replaces it with lighter tasks
5. human confirms whether the recommendation matches reality

This workflow prevents a common failure mode: planning as though the body is irrelevant.

## Journaling And Reflection

Objective: convert experience into usable memory.

Flow:

1. capture a daily note, observation, or friction point
2. normalize it into themes, decisions, or follow-ups
3. link it to projects, routines, or recurring issues
4. store it as future context for planning and review

The key idea is that journaling is not just expression. It is operational feedback for the system.
