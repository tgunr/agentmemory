---
type: CommandRun
title: probe3.sh fails with conda activation TypeError and token write error
description: Ran /bin/zsh /tmp/hermes-verify-aj/probe3.sh 2&>1 | head -80
resource: agentmemory://observation/obs_muuv4mwy_6f31e65c451b
tags: ["conda environment activation", "TypeError NoneType", "shell script debugging", "commandrun"]
timestamp: 2026-10-05T06:22:29.887978+00:00
source: agentmemory
session_id: 20261005_010820_5efcee
importance: 5
confidence: 1
---
# Summary

A verification script /tmp/hermes-verify-aj/probe3.sh was executed and produced multiple environment errors. Conda activation failed with a TypeError because a None value was passed where a path string was expected, and a token file write failed because write() received None instead of a string. The active conda environment is None despite CONDA_DEFAULT_ENV being set to base, suggesting a broken shell/conda integration.

## Facts
- Command executed: /bin/zsh /tmp/hermes-verify-aj/probe3.sh 2&>1 | head -80
- Error: write() argument must be str, not None when writing token file
- Traceback shows TypeError: expected str, bytes or os.PathLike object, not NoneType during conda env activation (_build_activate_stack)
- Conda active environment is None; CONDA_DEFAULT_ENV=base; CONDA_PROMPT_MODIFIER is empty
- Python version 3.13.9, solver libmamba
- Warning: Tunnel is already running
- autojump.zsh line 85: parse error near `()'

## Concepts
- conda environment activation
- TypeError NoneType
- shell script debugging

## Files
- `/tmp/hermes-verify-aj/probe3.sh`

_Importance: 5 · Confidence: 1_
