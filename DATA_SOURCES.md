# Data Sources

## Overview

The system relies on a small set of operational data categories. The goal is not to ingest everything. The goal is to ingest the signals that materially improve planning, execution, and review.

## OpenHealth

Primary structured health input.

Used for:

- sleep and recovery context
- symptom or wellness tracking
- identifying when plans should be scaled up or down
- providing conservative guidance to the `Health Analyst`

## Tasks

The active work queue.

Used for:

- current commitments
- project decomposition
- prioritization and sequencing
- surfacing blocked or overdue work

## Notes

The qualitative memory layer.

Used for:

- observations
- lessons learned
- decisions and rationale
- recurring problems or ideas

## Schedules

Time-based constraints and commitments.

Used for:

- availability windows
- fixed obligations
- identifying realistic focus blocks
- protecting recovery or preparation time

## Data Handling Principles

- prefer structured summaries over raw dumps
- separate observation from interpretation
- keep sensitive inputs limited to what is operationally useful
- retain enough context for review without over-collecting personal data
