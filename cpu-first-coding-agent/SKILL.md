---
name: cpu-first-coding-agent
description: Guide for coding agents to apply CPU-first habits such as lightweight local checks, small scoped edits, and minimal-context decision loops before using heavier tools.
---

# CPU-First Coding Agent

Use this skill before opening a wide refactor or running expensive services.

## When to Use This Skill

- When starting any coding task in a repository with unknown state.
- When a change can be solved with quick local edits and deterministic checks.
- When avoiding unnecessary long-running tools or network calls is important.

## What This Skill Does

1. Establishes a narrow, evidence-first plan before code changes.
2. Enforces small atomic edits with frequent checkpoints.
3. Prioritizes low-cost local validation (diff checks, linters, focused tests).
4. Escalates to heavier workflows only when low-cost checks are not enough.

## Workflow

### 1) Establish CPU-First Plan

- Read task intent and extract explicit acceptance criteria.
- Identify impacted files and avoid touching unrelated areas.
- Define a minimal diff goal: the fewest lines needed to satisfy the requirement.
- State fallback paths for if low-cost checks cannot produce confidence.

### 2) Make One Focused Edit

- Edit only files in scope.
- Prefer existing patterns in the same directory.
- Keep behavior unchanged unless task explicitly asks for behavior change.
- If uncertain, add a `TODO` note instead of inventing design.

### 3) Validate Locally First

- Re-run targeted checks before broad verification:
  - Syntax parse
  - Formatting command used by the repository
  - Unit tests for touched logic
  - A focused smoke check that proves the expected path
- If a test is expensive, run a narrow subset for touched modules first.

### 4) Re-evaluate and Escalate

- If local checks pass, summarize result and stop.
- If checks fail, diagnose with smallest possible change and re-run.
- Escalate to wider tests or manual investigation only when:
  - local validation is blocked by missing services,
  - the change crosses multiple modules,
  - or user asks for full-suite confidence.

## Decision Rules

- If the task is documentation-only, shift to the docs-specific reviewer workflow.
- If the task changes dependencies, use dependency change review before merge.
- If scope grows beyond one module, split into a second micro-task and re-run this skill.

## Output Format

When done, return:

- Scope summary (files and function names touched)
- Why the change is minimal
- Validation run list and results
- Risk notes and any assumptions
- Exact next command to continue if escalation is required

## Example

**User**: "Patch a utility function to handle empty input without errors."

**Output**:
- Scope: `src/utils/normalize.ts`
- Change: added a null/undefined guard and a default return path
- Validation: `npm run lint src/utils/normalize.ts`, `npm run test -- normalize`
- Result: passed both checks
- Risk: medium, no behavior changes outside `normalize` path
- Next: run full test suite if requested

## Safety Notes

- Do not bulk rename or move files without explicit request.
- Do not reformat entire files during one small task.
- Never assume external API behavior; verify from repo-level constants or mocks first.
