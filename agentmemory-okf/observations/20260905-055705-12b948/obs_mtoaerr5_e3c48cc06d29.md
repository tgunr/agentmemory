---
type: CommandRun
title: SCP file transfer and HTTP status check
description: Copied epoxy_calc.html to remote server and verified endpoint returns 301
resource: agentmemory://observation/obs_mtoaerr5_e3c48cc06d29
tags: ["SCP file transfer", "HTTP redirect", "deployment verification", "commandrun"]
timestamp: 2026-09-05T11:16:11.383295+00:00
source: agentmemory
session_id: 20260905_055705_12b948
importance: 5
confidence: 1
---
# Summary

A terminal command copied an HTML file from a local temp location to a remote web server via SCP, then verified the remote URL responds with a 301 redirect. The operation completed successfully, indicating the file deployment and endpoint check both worked as expected.

## Facts
- SCP transferred /tmp/epoxy_calc.html to davec@pve.local:/www/html/epoxy_calc.html
- curl to https://polymicro.net/epoxy_calc.html returned HTTP status 301
- Command exit code was 0 with no errors

## Concepts
- SCP file transfer
- HTTP redirect
- deployment verification

## Files
- `/tmp/epoxy_calc.html`
- `/www/html/epoxy_calc.html`
- `https://polymicro.net/epoxy_calc.html`

_Importance: 5 · Confidence: 1_
