---
type: CommandRun
title: SSH rwcache marker verification across index.php files and local HTTP
description: Verified rwcache=736943088 on remote host 10.1.2.1 and local :80 with Host header carltoncrafted.com
resource: agentmemory://observation/obs_mx8yw3kg_b48fb62b2201
tags: ["SSH remote execution", "rwcache marker", "cache validation", "HTTP Host header routing", "commandrun"]
timestamp: 2026-12-04T12:36:01.168821+00:00
source: agentmemory
session_id: local-a97e7d0d31c153d2b35d2f9ff6346ee2b68c13464f22860e8392da1d48f810b6
importance: 5
confidence: 1
---
# Summary

A terminal command ran over SSH to check rwcache markers in two index.php files and simulate a router forward via local HTTP on port 80. All three sources consistently returned rwcache=736943088, confirming cache marker alignment between local files and the Host-header-routed endpoint. The operation succeeded with no errors.

## Facts
- SSH command executed as root@10.1.2.1
- rwcache=736943088 found in /var/www/html/cc/index.php
- rwcache=736943088 found in /alpha/sites/cc/index.php
- Local curl to http://127.0.0.1/ with Host: carltoncrafted.com returned rwcache=736943088
- Command completed with exit_code 0 and no error

## Concepts
- SSH remote execution
- rwcache marker
- cache validation
- HTTP Host header routing

## Files
- `/var/www/html/cc/index.php`
- `/alpha/sites/cc/index.php`

_Importance: 5 · Confidence: 1_
