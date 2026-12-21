---
type: CommandRun
title: Deployed epoxy_calc.html to pve.local web root
description: SCP upload followed by SSH verification of the file
resource: agentmemory://observation/obs_mtoa6yo1_2a4fb40608bf
tags: ["scp deployment", "SSH remote verification", "static web hosting", "epoxy calculator page", "commandrun"]
timestamp: 2026-09-05T11:10:07.101095+00:00
source: agentmemory
session_id: 20260905_055705_12b948
importance: 5
confidence: 1
---
# Summary

The local HTML file /tmp/epoxy_calc.html was transferred to the remote server pve.local's web root and verified via SSH listing. The deployment succeeded, with the 7421-byte file now live at /www/html/epoxy_calc.html under the davec user.

## Facts
- Copied /tmp/epoxy_calc.html to davec@pve.local:/www/html/epoxy_calc.html
- Remote file verified: -rw-r--r-- 1 davec davec 7421 bytes, timestamp Sep 5 06:10
- Command exit code 0 with no error
- Deployment target host is davec@pve.local, serving path /www/html/

## Concepts
- scp deployment
- SSH remote verification
- static web hosting
- epoxy calculator page

## Files
- `/tmp/epoxy_calc.html`
- `/www/html/epoxy_calc.html`

_Importance: 5 · Confidence: 1_
