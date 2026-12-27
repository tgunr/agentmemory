---
type: file_write
title: Python import shadowing diagnosis guide written
description: skill_manage wrote service-debugging reference markdown
resource: agentmemory://observation/obs_muurzv9m_9b242bf96b47
tags: ["Python import shadowing", "PYTHONPATH / sys.path manipulation", "__editable__ install finder", "venv site-packages metadata", "file_write"]
timestamp: 2026-10-05T04:54:48.582064+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 5
confidence: 1
---
# Summary

A reference guide for diagnosing Python import shadowing was written to references/python-import-shadowing-diagnosis.md. It covers the scenario where dependencies import fine alone but fail together due to PYTHONPATH/sys.path prepending that shadows packages or triggers stale __editable__ install finders in virtual environments. The document includes diagnostic commands, a mandatory confirming test, and advice to capture stderr during interpreter gating.

## Facts
- File created: references/python-import-shadowing-diagnosis.md
- Symptom: individual imports (yaml, run_agent) succeed but combined import in one process raises ModuleNotFoundError; app exits before binding port
- Cause: prepended agent source directory on PYTHONPATH/sys.path shadows packages or activates a stale __editable__ install finder ahead of site-packages
- Diagnostic: compare __editable__.*.pth / __editable___*_finder.py versions in venv site-packages against source tree version
- Confirming test: neutralize the suspected mechanism (remove path prepend or disable stale finder), re-run the same gate, hypothesis confirmed only if returncode == 0
- Recommendation: retain subprocess stderr in gate replicas instead of checking only returncode

## Concepts
- Python import shadowing
- PYTHONPATH / sys.path manipulation
- __editable__ install finder
- venv site-packages metadata

## Files
- `references/python-import-shadowing-diagnosis.md`

_Importance: 5 · Confidence: 1_
