---
type: Error
title: skill_manage write_file failed: missing file_content parameter
description: Attempted to write references/internal-error documentation
resource: agentmemory://observation/obs_mtfb2hhl_569278a3c51d
tags: ["skill_manage API parameter naming", "command.dispatch handler", "internal error diagnosis", "error"]
timestamp: 2026-08-30T04:24:42.245794+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 4
confidence: 1
---
# Summary

The skill_manage write_file call failed because the required parameter is named file_content, not content. The intended file was a reference document about diagnosing "internal error" from the desktop slash box, including two confirmed command.dispatch handler bugs and a gateway restart note.

## Facts
- Tool: skill_manage, action: write_file
- Error: "file_content is required for 'write_file'."
- success: false
- file_path: "references/internal-error" (truncated in input)
- Content was a diagnosis/fix guide for bare "internal error" from desktop slash box, covering command.dispatch handler bugs (NameError _substitute_quick_command_args, subprocess.TimeoutExpired) and gateway restart requirement

## Concepts
- skill_manage API parameter naming
- command.dispatch handler
- internal error diagnosis

## Files
- `references/internal-error`

_Importance: 4 · Confidence: 1_
