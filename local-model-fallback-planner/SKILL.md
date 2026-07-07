---
name: local-model-fallback-planner
description: Decide when coding tasks can stay on local models and when to escalate to heavier models or external tools with a clear fallback and quality gate.
---

# Local Model Fallback Planner

Use this skill when resources, latency, or privacy require a lightweight-first execution path.

## When to Use This Skill

- Agent starts a coding task with unstable network or strict latency requirements.
- You need to triage a large backlog and route tasks by complexity.
- You want predictable model/tool escalation without manual decision fatigue.

## What This Skill Does

1. Classifies task complexity and required capability.
2. Routes low-risk tasks to local processing.
3. Detects uncertainty and schedules escalation.
4. Tracks fallback usage and residual quality risk.

## Routing Matrix

### Use Local Processing For

- Lint/formatting fixes
- Renames, imports, and small refactors with clear intent
- Documentation wording updates with no behavioral implications
- Static analysis suggestions with deterministic checks

### Escalate Immediately For

- API contract design
- Architecture decisions
- Security-sensitive implementation
- Ambiguous behavior with unknown side effects
- Missing data or unavailable local tooling

## Fallback Workflow

### 1) Attempt Local

- Define the minimal objective.
- Execute local edits and quick checks.
- Record outputs and confidence score.

### 2) Confidence Gate

- If confidence `< 0.7` (or repeated ambiguity), escalate.
- If validation fails after two local attempts, escalate.
- If the task spans multiple modules without tests, escalate.

### 3) Escalation Packet

- Include:
  - exact objective
  - local attempts and failure reason
  - files touched
  - validation attempted
- Keep packet short so the heavier model can pick up directly.

### 4) Re-entry

- Once escalation completes, merge only when local checks are green.
- If escalation changed design assumptions, rerun this planner once before merge.

## Output

- route: `local`, `hybrid`, or `escalate`
- confidence: 0-100
- blockers: reasons requiring escalation
- fallback_action: exact next command or model handoff request

