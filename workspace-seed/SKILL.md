---
name: workspace-seed
description: Boot a coding workspace in a deterministic way by creating agent-friendly structure, safety notes, and lightweight local conventions before first code change.
---

# Workspace Seed

Use this skill when a workspace starts new tasks, rotates responsibility, or hands over context to another agent.

## When to Use This Skill

- At the start of a multi-session project.
- When onboarding to an unfamiliar repository.
- Before parallel agents or subagents begin work.

## What This Skill Does

1. Establishes immediate repository landmarks.
2. Creates a minimal runbook for local assumptions and risks.
3. Standardizes task tracking and communication points.
4. Reduces duplicate investigation in handoffs.

## Setup Steps

### 1) Snapshot Context

- Identify:
  - repository root
  - active branch and remote
  - coding language and tooling (`package.json`, `pyproject`, etc.)
- Add/update a short context note in a scratch file:
  - task objective
  - entry command
  - critical constraints

### 2) Check Critical Files

- Confirm and record:
  - setup instructions
  - test command
  - lint command
  - one smoke run
- Validate these commands can be executed at least as dry checks.

### 3) Define Work Boundaries

- Create or refresh:
  - file ownership map for major directories
  - no-touch list (`migrations`, `secrets`, `production` configs)
  - temporary files to avoid

### 4) Seed Operational Notes

- Add a short "workspace seed" section in a chosen handoff file (or report channel):
  - what is currently done
  - next best 3 actions
  - open risks and assumptions

## Recommended Layout

If a repo lacks clear structure, create a lightweight one:

- `notes/` - scratch notes and decisions
- `scratch/` - temporary files only
- `reports/` - investigation notes and check results
- `checkpoints/` - task boundaries and handoff summaries

## Minimal Validation Checklist

- `git status` is clean or explain intentional noise.
- Primary command path starts correctly.
- At least one test/lint command has been validated.
- Risks are written before any non-trivial edit.

## Safety

- Do not add files to tracked locations without checking existing conventions.
- Keep handoff notes concise and machine-searchable.
- Remove scratch-only files at session end if they contain sensitive data.

