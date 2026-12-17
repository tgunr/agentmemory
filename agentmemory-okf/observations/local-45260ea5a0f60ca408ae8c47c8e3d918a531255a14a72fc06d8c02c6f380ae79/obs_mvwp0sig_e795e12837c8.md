---
type: file_edit
title: Add test cases for projectsSlashCommand
description: Expanding test coverage for workspace fallback and error handling
resource: agentmemory://observation/obs_mvwp0sig_e795e12837c8
tags: ["Vitest mocking", "workspace fallback", "error message prioritization", "session.mutate", "Hermes backend", "file_edit"]
timestamp: 2026-10-31T17:46:47.500194+00:00
source: agentmemory
session_id: local-45260ea5a0f60ca408ae8c47c8e3d918a531255a14a72fc06d8c02c6f380ae79
importance: 5
confidence: 1
---
# Summary

The user expanded the test suite for the `projectsSlashCommand` to cover complex edge cases involving Hermes backend responses. This includes testing workspace fallback logic via `session.mutate` and ensuring correct error message prioritization when multiple failure modes exist.

## Facts
- Added test for fallback to canonical `session.mutate` with operation `workspace`
- Added test to ensure missing workspace verbs are named specifically instead of using generic error messages
- Added test to verify that explicit refusals (e.g., "session busy") take precedence over missing-verb errors
- Uses Vitest (`vi`) for mocking and async testing

## Concepts
- Vitest mocking
- workspace fallback
- error message prioritization
- session.mutate
- Hermes backend

## Files
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/__tests__/projectsSlashCommand.test.ts`

_Importance: 5 · Confidence: 1_
