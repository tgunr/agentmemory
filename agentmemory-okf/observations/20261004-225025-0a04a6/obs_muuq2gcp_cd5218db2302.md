---
type: CommandRun
title: Hermes verify-realrun.py fails: HOME missing under env -i
description: Three-part runtime verification script produced no usable evidence
resource: agentmemory://observation/obs_muuq2gcp_cd5218db2302
tags: ["env -i clean environment", "HOME environment variable", "interpreter identity verification", "bootstrap verification", "exit code 127", "subprocess environment inheritance", "验证脚本", "commandrun"]
timestamp: 2026-10-05T04:00:49.990364+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 5
confidence: 1
---
# Summary

The verification script was meant to confirm interpreter identity, the agent_dir bootstrap would discover, and that the real bootstrap.py starts under a clean environment, but every section failed with "env: HOME: No such file or directory" because env -i removed HOME and the script did not re-supply it. Section 3's bootstrap exited 127 without producing output. The harness itself returned exit code 0, so the failures were only visible in the printed section results; the script needs HOME (and likely PATH) explicitly set in the spawned environment before re-running.

## Facts
- Ran `/Users/davec/.venv/bin/python3 /tmp/hermes-verify-realrun.py` with a 240s timeout; overall exit_code 0
- Section 1 "interpreter identity under env -i" failed: "env: HOME: No such file or directory"
- Section 2 "agent_dir that bootstrap would discover" failed with the same HOME error
- Section 3 real bootstrap.py (30s cap; server would run forever if it starts) exited 127 with empty stdout and stderr "env: HOME: No such file or directory"
- All three checks failed for the same root cause: a clean environment (env -i) stripped HOME, so the wrapper `env` invocation could not resolve the user's home directory
- The harness exited 0 even though every individual check failed, so success must be judged from the section output rather than the process exit code

## Concepts
- env -i clean environment
- HOME environment variable
- interpreter identity verification
- bootstrap verification
- exit code 127
- subprocess environment inheritance
- 验证脚本

## Files
- `/tmp/hermes-verify-realrun.py`

_Importance: 5 · Confidence: 1_
