---
type: Error
title: execute_code blocked: arbitrary local Python not allowed in unattended mode
description: Post-tool-call hook attempted to run imgtagplus tests via execute_code
resource: agentmemory://observation/obs_muq14s1c_fe1204406b6a
tags: ["sandbox execution policy", "single-query mode approval", "imgtagplus taxonomy", "tag merge precedence", "側車ファイルラウンドトリップ", "error"]
timestamp: 2026-10-01T21:11:43.337590+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 4
confidence: 1
---
# Summary

An automated post_tool_call hook tried to execute a Python snippet exercising imgtagplus tag taxonomy, merge precedence, feedback artifacts, and sidecar persistence. The sandbox refused to run it because execute_code permits arbitrary local code including subprocesses, which is disallowed in unattended single-query sessions without explicit approval. No code executed, so no filesystem or state changes occurred.

## Facts
- Tool execute_code was invoked with Python code testing the imgtagplus fork at /Users/davec/Desktop/DXF/imgtagplus-fork
- Execution was BLOCKED and did not run; status returned "error" with 0 tool calls and 0 duration
- Block reason: execute_code runs arbitrary local Python including subprocess calls that bypass shell-string approval checks; single-query mode runs without a user present to approve it
- The blocked code tested tags.normalize_key, tags.label_for, tags.validate_axis_key, tags.validate_value_key, tags.make_user_tag, tags.make_override, tags.merge_tags precedence (confirmed > override > unvetted > derived, deletion sticky), tags.build_feedback_artifact, tags.apply_feedback_at_scan, and metadata sidecar write/read round-trips
- Suggested remediation: use normal tools instead, or set approvals.single_query_mode to approve only if this single-query run is intentionally trusted

## Concepts
- sandbox execution policy
- single-query mode approval
- imgtagplus taxonomy
- tag merge precedence
- 側車ファイルラウンドトリップ

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`

_Importance: 4 · Confidence: 1_
