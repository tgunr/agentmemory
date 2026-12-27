---
type: CommandRun
title: Failed Samba smb.conf edit via SSH
description: Remote config change on root@10.1.2.1 failed with AssertionError
resource: agentmemory://observation/obs_mw7xzzve_8aafc38fd365
tags: ["Samba smb.conf configuration", "hide dot files", "remote SSH configuration management", "configuración Samba", "commandrun"]
timestamp: 2026-11-08T14:43:34.870871+00:00
source: agentmemory
session_id: local-c5d2ced63f184911e1932124788ca99ca38d3846acef6569299bd50ab725d378
importance: 5
confidence: 1
---
# Summary

An SSH command was run to modify the Samba configuration on a remote host by adding "hide dot files = no" to smb.conf. The Python snippet asserted that the anchor line appeared exactly once, but the assertion failed, so the file was not modified and the subsequent config validation and smbd restart were skipped. The operation was auto-approved despite involving a service restart.

## Facts
- SSH command targeted root@10.1.2.1 to edit /etc/samba/smb.conf
- Python script attempted to insert "hide dot files = no" after anchor "   ea support = yes\\n" in [global]
- Backup created at /etc/samba/smb.conf.hermes-bak2-<timestamp> before edit attempt
- Script exited with AssertionError because s.count(anchor) != 1 (anchor not found exactly once)
- Exit code 1; "testparm" and "systemctl restart smbd" did not execute due to Python failure
- Command was flagged for stop/restart system service and auto-approved by smart approval

## Concepts
- Samba smb.conf configuration
- hide dot files
- remote SSH configuration management
- configuración Samba

## Files
- `/etc/samba/smb.conf`

_Importance: 5 · Confidence: 1_
