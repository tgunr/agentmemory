---
type: file_edit
title: Update hermes-cron documentation
description: Documenting agent-mode job failure due to relative CWD
resource: agentmemory://observation/obs_mxnsnwxd_ec586e7f1435
tags: ["agent-mode job failure", "absolute path requirement", "TERMINAL_CWD", "hermes-cron", "file_edit"]
timestamp: 2026-12-14T21:38:14.257463+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 5
confidence: 1
---
# Summary

The user patched the 'hermes-cron' skill/documentation to include a detailed troubleshooting guide for a specific failure mode where agent-mode jobs fail due to relative current working directories. This prevents future users from misconfiguring job policies by providing a clear cause and a localized fix.

## Facts
- Agent-mode jobs fail with `RuntimeStoreError: invalid_params field=cwd` when `workdir` is missing.
- The failure occurs because the system falls back to `TERMINAL_CWD` from the profile, which must be an absolute path.
- If `TERMINAL_CWD` is a relative sentinel (e.g., `.` in the Hermes env file), `build_policy` refuses the launch.
- Recommended fix is to set an absolute path using `hermes cron edit <job_id> --workdir /path/to/dir` rather than modifying the global env file.

## Concepts
- agent-mode job failure
- absolute path requirement
- TERMINAL_CWD
- hermes-cron

## Files
- `hermes-cron`

_Importance: 5 · Confidence: 1_
