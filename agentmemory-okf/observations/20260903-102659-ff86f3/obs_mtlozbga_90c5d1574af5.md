---
type: Observation
title: Loaded plan skill for planning-only workflow
description: Retrieved skill definition describing Hermes plan mode and markdown plan output.
resource: agentmemory://observation/obs_mtlozbga_90c5d1574af5
tags: ["planning-only workflow", "markdown implementation plans", "Hermes Agent skills", "file-based plan storage", "test-driven development", "subagent-driven development", "observation"]
timestamp: 2026-09-03T15:40:46.134985+00:00
source: agentmemory
session_id: 20260903_102659_ff86f3
importance: 2
confidence: 1
---
# Summary

The plan skill was loaded to define a planning-only workflow: inspect context if needed, author a concrete markdown implementation plan, and save it under .hermes/plans/ without executing changes. This matters because it constrains tool use and sets the expected plan structure and save convention for future planning tasks.

## Facts
- The plan skill writes a markdown plan to .hermes/plans/ and does not execute the plan.
- During planning, do not implement code, do not edit project files except the plan markdown, and do not run mutating terminal commands, commits, pushes, or external actions.
- Read-only repo or context inspection is allowed when needed to produce the plan.
- The deliverable must include goal, current context or assumptions, proposed approach, step-by-step plan, likely files to change, tests and validation, and risks, tradeoffs, or open questions when relevant.
- For code-related tasks, include exact file paths, likely test targets, and verification steps.
- Plans are saved with write_file under .hermes/plans/YYYY-MM-DD_HHMMSS-slug.md relative to the active working directory or backend workspace; use a runtime-specific exact path when provided.
- If the request is clear, write the plan directly; for /plan, infer the task from context; if genuinely underspecified, ask a brief clarifying question instead of guessing.
- After saving, reply briefly with what was planned and the saved path.

## Concepts
- planning-only workflow
- markdown implementation plans
- Hermes Agent skills
- file-based plan storage
- test-driven development
- subagent-driven development

## Files
- `.hermes/plans/`

_Importance: 2 · Confidence: 1_
