---
type: CommandRun
title: curl HEAD request to polymicro.net/epoxy_calc.html returns 301 redirect
description: Terminal command checked HTTP headers for epoxy calculation page
resource: agentmemory://observation/obs_mtoa729z_75949d0fca6c
tags: ["HTTP 301 redirect", "curl HEAD request", "Apache server", "commandrun"]
timestamp: 2026-09-05T11:10:11.781095+00:00
source: agentmemory
session_id: 20260905_055705_12b948
importance: 2
confidence: 1
---
# Summary

A terminal command issued an HTTP HEAD request to polymicro.net/epoxy_calc.html, which responded with a 301 Moved Permanently redirect to https://pve.polymicro.net/epoxy_calc.html. The resource has permanently moved to the pve subdomain, served by Apache 2.4.66 on Debian. The command completed successfully with exit code 0.

## Facts
- Command: curl -sI https://polymicro.net/epoxy_calc.html | head -5
- Response: HTTP/1.1 301 Moved Permanently
- Redirect Location: https://pve.polymicro.net/epoxy_calc.html
- Server: Apache/2.4.66 (Debian)
- Date: Sat, 05 Sep 2026 11:10:11 GMT
- Content-Type: text/html; charset=iso-8859-1
- Exit code: 0

## Concepts
- HTTP 301 redirect
- curl HEAD request
- Apache server

_Importance: 2 · Confidence: 1_
