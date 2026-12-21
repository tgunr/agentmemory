---
type: CommandRun
title: apply_classify.py HERMES_HOME and --config behavior tested
description: Ran dry-run tests in /Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts
resource: agentmemory://observation/obs_mtg03mdg_1b7270aac96a
tags: ["HERMES_HOME environment variable", "--config CLI override", "dry-run mode", "pipe exit code masking", "commandrun"]
timestamp: 2026-08-30T16:05:25.631510+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

Executed three dry-run scenarios of apply_classify.py to verify config targeting logic. Unset HERMES_HOME correctly targets the root config.yaml. A profile-specific HERMES_HOME correctly targets that profile's config.yaml and produces a dry-run diff. The --config override path crashed with a SystemExit traceback, and because the command was piped through head, exit_code 0 is unreliable and masks the failure.

## Facts
- Script path: /Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py
- Test 1: HERMES_HOME unset targets root /Users/davec/.hermes/config.yaml; reported "No changes needed — already matches the suggestion"
- Test 2: HERMES_HOME=/Users/davec/.hermes/profiles/ollama targets /Users/davec/.hermes/profiles/ollama/config.yaml; dry-run planned changes: desktop-commander enabled=True→False, git enabled=True→False
- Test 3: --config /tmp/fake-config.yaml crashed with traceback at apply_classify.py line 231, raise SystemExit(main())
- Reported exit_code 0 is from the head pipeline, not the Python script; the run is FAILED until re-run without piping

## Concepts
- HERMES_HOME environment variable
- --config CLI override
- dry-run mode
- pipe exit code masking

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/profiles/ollama/config.yaml`

_Importance: 5 · Confidence: 1_
