---
name: parallel-branch-coordinator
description: Coordinate multiple coding branches safely by defining ownership, merge order, conflict boundaries, and checkpoint rules for parallel agents.
---

# Parallel Branch Coordinator

Use this skill when multiple agents or contributors work on different slices of one feature branch in parallel.

## When to Use This Skill

- Parallel refactors with independent file groups.
- Multiple agents handling tasks from one issue.
- High-volume triage that needs controlled sequencing.

## What This Skill Does

1. Splits tasks by strict ownership boundaries.
2. Defines branch naming and merge order.
3. Sets conflict-prevention rules for shared files.
4. Tracks completion and verification checkpoints.

## Coordination Setup

### 1) Boundary Mapping

- List target files by agent and by expected conflict likelihood.
- Require disjoint working sets where possible.
- Mark shared files as read-only except on explicit handoff.

### 2) Branch Convention

- Define naming pattern:
  - `feature/{ticket}/{agent}-{area}`
  - `chore/{ticket}/{agent}-{area}`
- Require clear PR titles and short summary in each branch notes.

### 3) Dependency Graph

- Order merges by dependency:
  - foundations first (shared types, interfaces)
  - implementation branches second
  - docs/tests final
- For each merge edge, record expected rebase point and conflict owner.

### 4) Communication Cadence

- Require 3-state updates:
  - green: branch complete and validated
  - amber: partial conflicts
  - red: blocked by upstream change
- Keep one canonical notes file with checkpoints.

### 5) Integration Order

- Merge smallest risk branches first.
- Resolve conflicts with owner-defined precedence.
- Re-run targeted checks after each merge.

## Output Checklist

Before declaring coordination complete:

- all branches attached to ticket
- ownership matrix exists
- conflict owners assigned
- merge order documented
- final branch verification results attached

## Conflict Recovery

- If conflict appears in shared file:
  - pause both branches touching the file
  - create a temporary arbitration branch
  - apply minimal merge patch once and fan out results back

