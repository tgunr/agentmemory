---
type: CommandRun
title: Literal tilde not expanded by non-shell subprocess invocation
description: Diagnostic test of classify.py path handling without shell expansion
resource: agentmemory://observation/obs_mtf2h81b_fc9f3b1d8679
tags: ["shell tilde expansion", "subprocess.run", "Python path expansion", "os.path.expanduser", "commandrun"]
timestamp: 2026-08-30T00:24:13.291465+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 3
confidence: 1
---
# Summary

A terminal diagnostic tested whether a non-shell launcher would expand ~ when invoking classify.py. The expanded path exists, but passing the literal tilde path failed with exit code 2 and a No such file or directory error. This confirms that tilde expansion requires a shell or explicit expansion in Python subprocess calls.

## Facts
- The expanded script path exists at /Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py.
- Invoking python3 with the literal path ~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py as argv returned exit code 2.
- Python reported: can't open file '/Users/davec/~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py': [Errno 2] No such file or directory.
- Tilde expansion did not occur because the invocation did not use a shell; os.path.expanduser or shell expansion is required.

## Concepts
- shell tilde expansion
- subprocess.run
- Python path expansion
- os.path.expanduser

## Files
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py`

_Importance: 3 · Confidence: 1_
