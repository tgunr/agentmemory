---
type: CommandRun
title: Inspect Apache configuration via SSH
description: Remote server diagnostic for carltoncrafted.com
resource: agentmemory://observation/obs_mxoqjrs6_a4da860bbc03
tags: ["Apache HTTP Server", "vhost configuration", "AllowOverride directive", "DocumentRoot", "SSH remote command execution", "commandrun"]
timestamp: 2026-12-15T13:26:47.910671+00:00
source: agentmemory
session_id: local-2c30420c24f33bcb68517923fcb51350724330479f994f6dd439fc615465b556
importance: 5
confidence: 1
---
# Summary

The command remotely inspected the Apache configuration on 10.1.2.1. It identified loaded modules, verified directory override permissions, and confirmed the DocumentRoot and ServerName for the target domain.

## Facts
- Apache modules loaded: alias, dir, headers, negotiation, rewrite, vhost_alias
- carltoncrafted.com-le-ssl.conf has AllowOverride All enabled
- DocumentRoot for carltoncrafted.com is /alpha/sites/cc
- ServerName is carltoncrafted.com
- Multiple SSL vhost configurations exist in /etc/apache2/sites-enabled/

## Concepts
- Apache HTTP Server
- vhost configuration
- AllowOverride directive
- DocumentRoot
- SSH remote command execution

## Files
- `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`
- `/etc/apache2/apache2.conf`

_Importance: 5 · Confidence: 1_
