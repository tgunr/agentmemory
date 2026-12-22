---
type: CommandRun
title: SSH apache2 reload and vhost alias check on 10.1.2.1
description: Post-tool-call observation of remote terminal command execution
resource: agentmemory://observation/obs_mx8yt4my_2bfaa8ae8f03
tags: ["SSH remote command execution", "systemctl reload apache2", "HTTP 421 Misdirected Request", "Apache virtual host alias / SNI check", "comprobación de alias de host virtual Apache", "commandrun"]
timestamp: 2026-12-04T12:33:42.586644+00:00
source: agentmemory
session_id: local-a97e7d0d31c153d2b35d2f9ff6346ee2b68c13464f22860e8392da1d48f810b6
importance: 5
confidence: 1
---
# Summary

An SSH command was executed on remote host 10.1.2.1 to reload apache2 and verify a virtual host alias. The reload succeeded, but the curl alias check returned HTTP 421 (Misdirected Request) for carltoncrafted.com, indicating the domain is not properly mapped to the requested resource on localhost. This matters because the intended alias or TLS/SNI configuration may be broken after the reload.

## Facts
- SSH command run as root@10.1.2.1 executing systemctl reload apache2
- Apache reload succeeded with output RELOAD-OK
- Alias check via curl to https://localhost/panels/thumbs/Geometric/1.dxf.png with Host header carltoncrafted.com
- curl returned HTTP 421 text/html; charset=iso-8859-1 447B
- Command exit code 0, no error, duration 2832ms
- HTTP 421 indicates Misdirected Request, suggesting the vhost/SNI alias for carltoncrafted.com is not correctly served on localhost

## Concepts
- SSH remote command execution
- systemctl reload apache2
- HTTP 421 Misdirected Request
- Apache virtual host alias / SNI check
- comprobación de alias de host virtual Apache

## Files
- `ssh root@10.1.2.1`

_Importance: 5 · Confidence: 1_
