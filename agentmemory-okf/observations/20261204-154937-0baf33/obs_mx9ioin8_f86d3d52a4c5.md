---
type: discovery
title: Review TDD Methodology Guidelines
description: Accessed software-methodology reference
resource: agentmemory://observation/obs_mx9ioin8_f86d3d52a4c5
tags: ["Test-Driven Development", "TDD", "Red-Green-Refactor", "Software Methodology", "discovery"]
timestamp: 2026-12-04T21:49:59.780682+00:00
source: agentmemory
session_id: 20261204_154937_0baf33
importance: 7
confidence: 1
---
# Summary

The agent retrieved the TDD methodology guidelines from the project references. This establishes the strict development workflow required for this project, emphasizing the Red-Green-Refactor cycle and the necessity of verifying failures before writing implementation code.

## Facts
- Core principle: Write the test first, watch it fail, then write minimal code to pass.
- The Red-Green-Refactor cycle is mandatory: RED (failing test), GREEN (minimal code), REFACTOR (clean up).
- "The Iron Law": No production code without a failing test first; delete existing code if written before the test.
- Testing requirements: One behavior per test, clear descriptive names, use real code over mocks where possible.
- Verification steps: Must manually verify the RED state (watching the failure) and the GREEN state (watching the pass).

## Concepts
- Test-Driven Development
- TDD
- Red-Green-Refactor
- Software Methodology

## Files
- `references/test-driven-development.md`

_Importance: 7 · Confidence: 1_
