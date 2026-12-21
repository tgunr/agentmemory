---
type: CommandRun
title: Ruff lint check failed in hermes-agent repo
description: Running python scripts/check --only ruff in /Users/davec/.hermes/hermes-agent
resource: agentmemory://observation/obs_mwgynmna_0693f3b818e1
tags: ["ruff linting", "RUF100 unused noqa", "ruff preview mode", "check script", "lint failure triage", "commandrun"]
timestamp: 2026-11-14T22:11:53.059544+00:00
source: agentmemory
session_id: local-c79a1792a581ab52288ff7977f9a6791a4872a595f133ed8252418add438aa0e
importance: 4
confidence: 1
---
# Summary

The agent ran the project's lint check targeting ruff and the check failed, so the repo needs attention before proceeding. Ruff flagged unused-noqa-related rules RUF063 and RUF068 as ineffective under the current preview configuration, suggesting a config or rule-selection issue. The piped output obscured the true exit status, so the check should be rerun without pipes to confirm the failure and full details.

## Facts
- Command executed: cd /Users/davec/.hermes/hermes-agent && python scripts/check --only ruff, output redirected to /tmp/ruff.log
- Ruff check reported 1 check and FAILED: ruff, with exit=1 recorded
- Warnings shown: selection RUF063 has no effect because preview is not enabled, and selection RUF068 has no effect because preview is not enabled
- The observed exit=0 was from the trailing pipeline (head/tail), not the ruff command; the real exit code must be re-verified without piping

## Concepts
- ruff linting
- RUF100 unused noqa
- ruff preview mode
- check script
- lint failure triage

## Files
- `/Users/davec/.hermes/hermes-agent/scripts/check`
- `/tmp/ruff.log`

_Importance: 4 · Confidence: 1_
