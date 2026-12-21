---
type: CommandRun
title: Inspect FreePBX callrecording module functions.inc.php via SSH
description: Grep function list and SQL queries in callrecording module on 192.168.88.230
resource: agentmemory://observation/obs_mw0qdnud_118239ad8ba8
tags: ["FreePBX", "callrecording module", "callrecording_module table", "SQL query construction", "SSH remote command", "PHP functions", "commandrun"]
timestamp: 2026-11-03T13:35:52.304760+00:00
source: agentmemory
session_id: local-6e9812324396b2091d17e9810b88c985c73260ca4c7357481846e1475ddcc7c9
importance: 5
confidence: 1
---
# Summary

A remote SSH grep enumerated the functions and SQL statements in FreePBX's callrecording module functions.inc.php. The listing identifies the display_get/display_update routines and the callrecording_module table schema references, which is the entry point for understanding how per-display call recording is stored and manipulated. Some SQL interpolates the $display variable directly rather than using bound parameters.

## Facts
- Target host: root@192.168.88.230; known host ED25519 key added
- File path: /var/www/html/admin/modules/callrecording/functions.inc.php
- Key functions: callrecording_destinations (line 16), callrecording_destination_popovers (31), callrecording_getdest (41), callrecording_getdestinfo (45), callrecording_get_config (65), callrecording_hookGet_config (400), callrecording_list (464), callrecording_get (468), callrecording_add (472), callrecording_delete (476), callrecording_edit (480), callrecording_hook_core (484), callrecording_adjustroute (566), callrecording_display_get (594), callrecording_display_update (635)
- callrecording_display_get queries the callrecording_module table with display, extension, cidnum columns; one query joins incoming on cidnum and extension using pricid
- SQL strings in callrecording_display_get interpolate $display directly (potential SQL injection pattern)
- callrecording_display_update begins with DELETE FROM callrecording_module WHERE display = ? AND extension ...
- Exit code 0, no errors

## Concepts
- FreePBX
- callrecording module
- callrecording_module table
- SQL query construction
- SSH remote command
- PHP functions

## Files
- `/var/www/html/admin/modules/callrecording/functions.inc.php`

_Importance: 5 · Confidence: 1_
