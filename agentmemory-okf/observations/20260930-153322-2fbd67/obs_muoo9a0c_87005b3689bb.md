---
type: CommandRun
title: Checked imgtagplus server PID/config and CLI help
description: Inspected server runtime state and command-line options for the local image tagging tool.
resource: agentmemory://observation/obs_muoo9a0c_87005b3689bb
tags: ["imgtagplus", "local AI image tagging CLI", "Web UI server management", "sandbox file access", "headless batch tagging", "commandrun"]
timestamp: 2026-09-30T22:23:32.073138+00:00
source: agentmemory
session_id: 20260930_153322_2fbd67
importance: 3
confidence: 1
---
# Summary

The command checked the running imgtagplus server PID and its configuration JSON, then printed the CLI help. This confirms the server is active with full file-system access disabled and no custom sandbox directory, while documenting the available headless and server-management options.

## Facts
- PID file contained 88405.
- Server JSON state was {"ffsa": false, "sandbox_dir": null}.
- CLI supports server actions: --start-server, --stop-server, --restart-server.
- Sandbox options are --sandbox (default), --sandbox-dir, and --full-file-system-access/--ffsa.
- Headless tagging uses -i/--input, -r/--recursive, -o/--output-dir, --model-id (default clip), -t/--threshold (default 0.25), -n/--max-tags (default 20), --model-dir (default ~/.cache/imgtagplus), --overwrite, -s/--silent, -c/--continue-on-error, -l/--log-file, and --no-tui.

## Concepts
- imgtagplus
- local AI image tagging CLI
- Web UI server management
- sandbox file access
- headless batch tagging

## Files
- `/var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/imgtagplus_server_501.pid`
- `/var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/imgtagplus_server_501.json`

_Importance: 3 · Confidence: 1_
