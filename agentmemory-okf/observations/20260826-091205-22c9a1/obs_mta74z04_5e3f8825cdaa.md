---
type: CommandRun
title: YAML config injection script fails with TypeError
description: Attempting to add model block to turboquant config via ruamel.yaml
resource: agentmemory://observation/obs_mta74z04_5e3f8825cdaa
tags: ["ruamel.yaml", "YAML configuration manipulation", "CommentedMap", "commandrun"]
timestamp: 2026-08-26T14:35:48.914810+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to programmatically inject a model configuration block into a Hermes YAML config using ruamel.yaml. The script failed because the loaded YAML root object was a string rather than a mapping, preventing item assignment on d["model"]. The subsequent verification also failed because the model key was missing or None in the unmodified file.

## Facts
- Copied ~/.hermes/profiles/default/config.yaml to /tmp/test-tq-config.yaml for testing
- Python script used ruamel.yaml to create a CommentedMap model block and assign it to d["model"]
- Failed with TypeError: 'str' object does not support item assignment at line 12 (d["model"] = m)
- Shell variables $MODEL_ID, $CTX, $PORT were expanded before Python execution
- Verification step failed with TypeError: 'NoneType' object is not iterable on dict(d.get('model'))
- Exit code was 0 despite Python tracebacks

## Concepts
- ruamel.yaml
- YAML configuration manipulation
- CommentedMap

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`
- `/tmp/test-tq-config.yaml`

_Importance: 4 · Confidence: 1_
