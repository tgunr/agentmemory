---
type: file_edit
title: Reverted bootstrap probe to inline python -c
description: Edited bootstrap.py startup dependency check to run the probe directly with python -c
resource: agentmemory://observation/obs_muuv0kl1_4d377b8d198c
tags: ["Python bootstrap dependency gate", "subprocess inline -c", "temporary script file workaround", "startup environment interpreter selection", "file_edit"]
timestamp: 2026-10-05T06:19:20.242476+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 7
confidence: 1
---
# Summary

A patch changed the bootstrap startup dependency gate to execute its probe with python -c instead of a temporary script file. This removes the tempfile-based probe creation and the explanatory comments about launch-environment rewriting of inline payloads. The change restores the prior inline -c behavior and may affect reliability of the startup check.

## Facts
- Patched /Users/davec/hermes-webui/bootstrap.py to replace a temporary probe-file implementation with a direct inline -c subprocess call.
- The new code runs [python_exe, '-c', script] through subprocess.run with capture_output=True, text=True, and env=env, then returns check.returncode == 0.
- The old implementation wrote script to probe.py inside tempfile.TemporaryDirectory(prefix='hermes-webui-gate-') and ran [python_exe, str(probe)].
- Removed comments claimed launch environments may rewrite inline -c payloads, substitute interpreters, prepend runpy/exec shims, cause false negatives, and abort startup.
- Patch result was success with lint status ok.

## Concepts
- Python bootstrap dependency gate
- subprocess inline -c
- temporary script file workaround
- startup environment interpreter selection

## Files
- `/Users/davec/hermes-webui/bootstrap.py`

_Importance: 7 · Confidence: 1_
