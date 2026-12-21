---
type: file_edit
title: Add $1/$@ argument substitution for gateway exec commands
description: Gateway quick-command exec handling in the Hermes agent
resource: agentmemory://observation/obs_mt32dznv_4c8dc0076bd2
tags: ["shell placeholder substitution", "exec command handling", "argument quoting", "Python gateway", "file_edit"]
timestamp: 2026-08-21T14:48:28.360202+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 5
confidence: 1
---
# Summary

Updated the gateway quick-command exec path in run.py so non-empty user command args are substituted into $1 and $@ placeholders before the command is tried. The values are passed through shlex.quote, preserving prompt text with spaces or shell metacharacters rather than letting placeholders expand to empty. The patch succeeded and lint reported ok, but the tool warned that run.py had only been partially read previously.

## Facts
- Patched /Users/davec/.hermes/hermes-agent/gateway/run.py in the exec command branch.
- After exec_cmd is loaded and before try, the code calls event.get_command_args().strip() and, when non-empty, imports shlex and replaces both "$1" and "$@" with shlex.quote(user_args).
- The change is intended to pass user prompts or script arguments into the target command instead of allowing placeholders to expand to empty.
- Tool result reported success, lint status ok, and files_modified containing the run.py path.
- Tool warned that run.py was last read with offset/limit pagination, so it should be re-read fully before any overwrite.

## Concepts
- shell placeholder substitution
- exec command handling
- argument quoting
- Python gateway

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/run.py`

_Importance: 5 · Confidence: 1_
