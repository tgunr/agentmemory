---
type: CommandRun
title: Failed FreePBX update settings change via SSH
description: Attempted remote PHP UpdateManager config update and fwconsole reload on 192.168.88.230
resource: agentmemory://observation/obs_mvztqkmg_a27c59833eab
tags: ["SSH remote command execution", "bash quoting and escaping", "FreePBX UpdateManager", "fwconsole reload", "commandrun"]
timestamp: 2026-11-02T22:22:07.332694+00:00
source: agentmemory
session_id: local-0a9137e7c546315901cb94023c668db3d91910c2152362023aca71d72dbbadbf
importance: 4
confidence: 1
---
# Summary

A terminal command tried to remotely configure FreePBX update settings through PHP's UpdateManager and then reload Asterisk via fwconsole. It failed with a bash syntax error caused by complex nested quoting in the SSH command string, so no changes were applied to the remote system.

## Facts
- Target host: root@192.168.88.230
- Command attempted to load /etc/freepbx.conf and call FreePBX\Builtin\UpdateManager->updateUpdateSettings()
- Settings targeted: notification_emails=davec@polymicro.net, system_ident=voip.carltontc.com, auto_system_updates=disabled, auto_module_updates=enabled, auto_module_security_updates=enabled, unsigned_module_emails=enabled, update_every=saturday, update_period=8to12
- Follow-up action: fwconsole reload via SSH
- Result: bash quoting error "/opt/homebrew/bin/bash: eval: line 5: unexpected EOF while looking for matching `''", exit_code=2
- Command failed locally before reaching the remote host due to nested single/double quote escaping in the SSH invocation

## Concepts
- SSH remote command execution
- bash quoting and escaping
- FreePBX UpdateManager
- fwconsole reload

## Files
- `/etc/freepbx.conf`

_Importance: 4 · Confidence: 1_
