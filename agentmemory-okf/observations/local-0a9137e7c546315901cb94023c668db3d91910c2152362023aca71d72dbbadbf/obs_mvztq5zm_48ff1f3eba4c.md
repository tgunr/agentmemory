---
type: CommandRun
title: Inspected FreePBX UpdateManager settings and databases remotely
description: SSH to 192.168.88.230 and read PHP functions plus MySQL database list
resource: agentmemory://observation/obs_mvztq5zm_48ff1f3eba4c
tags: ["FreePBX UpdateManager", "PHP update settings", "MySQL database enumeration", "SSH remote command execution", "commandrun"]
timestamp: 2026-11-02T22:21:48.361067+00:00
source: agentmemory
session_id: local-0a9137e7c546315901cb94023c668db3d91910c2152362023aca71d72dbbadbf
importance: 4
confidence: 1
---
# Summary

A remote diagnostic inspected FreePBX update configuration logic and the local MySQL database list. The findings define default update settings and the settings-update path, including a guard that disables system updates when unsupported. This is relevant for understanding update behavior and database layout.

## Facts
- Read /var/www/html/admin/libraries/Builtin/UpdateManager.php on 192.168.88.230.
- getCurrentUpdateSettings at line 63 returns defaults: notification_emails empty, system_ident empty, auto_system_updates emailonly with note ignored if not on supported OS, auto_module_updates enabled, auto_module_security_updates enabled, unsigned_module_emails enabled, update_every saturday, update_period 8to12.
- The method loads values via freepbx->getConfig($k, 'updates'), and for system_ident also reads legacy FreePBX::Config()->get('FREEPBX_SYSTEM_IDENT').
- updateUpdateSettings starts at line 141, deletes the freepbx UPDATE_CHANGES notification, calls getCurrentUpdateSettings(false), creates a SystemUpdates object, sets submitted auto_system_updates to disabled when canDoSystemUpdates() is false, and compares allowed changes with submitted values.
- MySQL on the host returned databases: asterisk, asteriskcdrdb, information_schema, mysql, performance_schema, and sys.
- Command exited with code 0; SSH host key warning only for 192.168.88.230.

## Concepts
- FreePBX UpdateManager
- PHP update settings
- MySQL database enumeration
- SSH remote command execution

## Files
- `/var/www/html/admin/libraries/Builtin/UpdateManager.php`

_Importance: 4 · Confidence: 1_
