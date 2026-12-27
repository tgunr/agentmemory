---
type: CommandRun
title: Inspect agentmemory service and compose state on 10.1.2.1
description: SSH diagnostic to remote host 10.1.2.1 checking systemd user instance, agentmemory services, and compose state directories
resource: agentmemory://observation/obs_mxvxyjkp_3e7fdd15d48e
tags: ["SSH remote diagnostics", "systemd --user services", "Docker compose project state", "agentmemory service", "commandrun"]
timestamp: 2026-12-20T14:28:37.656612+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 4
confidence: 1
---
# Summary

A diagnostic SSH query to 10.1.2.1 was run to locate the agentmemory stack behind a mystery PID. It revealed a systemd --user instance, inactive agentmemory service units, and multiple compose-state directories with large engine logs, indicating the memory service runs under systemd user scope and Docker compose on the remote host.

## Facts
- SSH command to 10.1.2.1 with BatchMode=yes succeeded; PID 10387 is /usr/lib/systemd/systemd --user (PPID 1), started Sun Dec 13 17:08:35 2026
- grep of systemctl list-units --all --type=service for iii|compose|agentmem returned no matches
- Found compose state dirs /home/davec/data/agentmemory/compose-state/compose-cd28d163/agentmemory-3111/ containing engine.lock (0 bytes, Dec 19 02:29), engine.log (7,563,016 bytes, Dec 19 02:29), logs/ (Dec 19 01:40)
- Second compose project compose-ebffed10/agentmemory-3111/ also exists (directory total 1365, contents truncated by head)
- systemctl list-unit-files shows agentmemory.service and agentmemory-proxy.service, both listed as disabled/enabled (not currently active)

## Concepts
- SSH remote diagnostics
- systemd --user services
- Docker compose project state
- agentmemory service

## Files
- `/home/davec/data/agentmemory/compose-state/compose-cd28d163/agentmemory-3111/engine.log`
- `/home/davec/data/agentmemory/compose-state/compose-cd28d163/agentmemory-3111/engine.lock`
- `/home/davec/data/agentmemory/compose-state/compose-ebffed10/agentmemory-3111/`

_Importance: 4 · Confidence: 1_
