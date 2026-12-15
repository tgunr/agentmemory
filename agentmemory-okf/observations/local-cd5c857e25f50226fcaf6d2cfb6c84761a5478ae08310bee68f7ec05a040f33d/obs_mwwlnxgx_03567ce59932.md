---
type: CommandRun
title: Documentation drift test failure
description: Running docs drift ratchet test in worktree
resource: agentmemory://observation/obs_mwwlnxgx_03567ce59932
tags: ["docs drift ratchet", "documentation drift", "slash commands", "assertion error", "commandrun"]
timestamp: 2026-11-25T20:52:30.897780+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 5
confidence: 1
---
# Summary

The agent ran a documentation drift check which identified that the `/projects` slash command is not documented in the reference files. This failure prevents the CI/CD ratchet from passing. The documentation needs to be updated to include this command.

## Facts
- The test `tests/ci/test_docs_drift.py` failed with an AssertionError.
- Undocumented user-facing surface detected: slash command `/projects`.
- Missing documentation location: `website/docs/reference/slash-commands.md`.
- The command returned exit code 0 due to piping, but the test output indicates failure.

## Concepts
- docs drift ratchet
- documentation drift
- slash commands
- assertion error

## Files
- `website/docs/reference/slash-commands.md`
- `tests/ci/test_docs_drift.py`

_Importance: 5 · Confidence: 1_
