---
type: CommandRun
title: Hermes verification confirmation run: all six variants failed
description: launchctl bootstrap completed and produced /tmp/hermes-confirm-result.json after about 6 seconds
resource: agentmemory://observation/obs_muuungba_2035a0029d68
tags: ["launchctl bootstrap", "Python venv dependency", "PyYAML ModuleNotFoundError", "verification run", "commandrun"]
timestamp: 2026-10-05T06:09:08.177157+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 4
confidence: 1
---
# Summary

The confirmation launchctl job ran all six test variants and every one returned rc=1. The control A failure appears caused by a malformed inline Python invocation, while variants B through F fail because PyYAML is not installed in the relevant venvs. The treatment variants also printed NEUTRALIZED metadata changes before failing on the missing yaml module.

## Facts
- A-control-cform-venv failed with rc=1 and NameError: name 'c' is not defined.
- B-control-file-venv failed with rc=1 and ModuleNotFoundError: No module named 'yaml'.
- C-TREATMENT-venv failed with rc=1; stdout reported NEUTRALIZED removed: [] and meta_path now ['builtins.type', 'builtins.type', 'builtins.type']; stderr ended with ModuleNotFoundError: No module named 'yaml'.
- D-TREATMENT-agentvenv failed with rc=1 and the same NEUTRALIZED output and yaml ModuleNotFoundError.
- E-control-file-agentvenv failed with rc=1 and ModuleNotFoundError: No module named 'yaml'.
- F-venv-no-pythonpath failed with rc=1 and ModuleNotFoundError: No module named 'yaml'.
- Result file /tmp/hermes-confirm-result.json was written; stdout and stderr logs were also produced.

## Concepts
- launchctl bootstrap
- Python venv dependency
- PyYAML ModuleNotFoundError
- verification run

## Files
- `/tmp/local.hermes.verify.confirm.plist`
- `/tmp/hermes-confirm-result.json`
- `/tmp/hermes-confirm.out.log`
- `/tmp/hermes-confirm.err.log`

_Importance: 4 · Confidence: 1_
