---
type: CommandRun
title: CDP endpoint query failed with JSON decode error
description: Queried localhost:9333 CDP endpoints; /json returned non-JSON content
resource: agentmemory://observation/obs_mtd8knkd_b69cc1c5dfe9
tags: ["Chrome DevTools Protocol", "CDP HTTP endpoint", "pipe to interpreter security risk", "pipeline exit code masking", "commandrun"]
timestamp: 2026-08-28T17:39:18.729759+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 4
confidence: 1
---
# Summary

Attempted to inspect Chrome DevTools Protocol endpoints on localhost:9333 to list page/webview/electron targets, but the /json endpoint returned non-JSON content causing a JSONDecodeError, and /json/version returned empty. The command was security-flagged for piping curl output directly to python3 but auto-approved. Since exit_code 0 reflects only the last pipeline command, the run is treated as failed until re-run without the pipe.

## Facts
- Command queried http://localhost:9333/json/version and http://localhost:9333/json
- curl -s http://localhost:9333/json/version produced empty output
- curl -s http://localhost:9333/json returned content that failed json.loads with JSONDecodeError: Expecting value line 1 column 1
- Python interpreter: /Applications/Xcode.app/.../Python3.framework/Versions/3.9/bin/python3.9
- Security scan flagged command as HIGH: pipe to interpreter (curl | python3), auto-approved by smart approval
- exit_code 0 is unreliable (status of last pipeline command, head); run should be treated as FAILED

## Concepts
- Chrome DevTools Protocol
- CDP HTTP endpoint
- pipe to interpreter security risk
- pipeline exit code masking

_Importance: 4 · Confidence: 1_
