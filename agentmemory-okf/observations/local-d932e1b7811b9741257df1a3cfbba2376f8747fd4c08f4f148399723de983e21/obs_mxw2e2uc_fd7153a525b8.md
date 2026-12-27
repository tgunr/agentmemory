---
type: CommandRun
title: Domain health check for carltons.website
description: Terminal command verified DNS, HTTP status, and WHOIS expiration
resource: agentmemory://observation/obs_mxw2e2uc_fd7153a525b8
tags: ["DNS resolution", "HTTP status check", "WHOIS lookup", "domain health check", "commandrun"]
timestamp: 2026-12-20T16:32:40.932930+00:00
source: agentmemory
session_id: local-d932e1b7811b9741257df1a3cfbba2376f8747fd4c08f4f148399723de983e21
importance: 3
confidence: 1
---
# Summary

A terminal command checked carltons.website DNS resolution, HTTPS availability, and WHOIS registration status. The domain resolves to two IP addresses and returns HTTP 200 over HTTPS; WHOIS output references the expiration date. All checks completed successfully with exit code 0 in 785ms as part of a cron task.

## Facts
- Domain: carltons.website
- DNS A records: 76.223.67.189 and 13.248.213.45
- HTTPS request returned HTTP 200 OK at https://carltons.website/
- WHOIS output included expiration date notice
- Command exit code: 0, duration: 785ms
- Task ID: cron:4146a8cc1cca:6dada757107143288c5107f2c14948ee

## Concepts
- DNS resolution
- HTTP status check
- WHOIS lookup
- domain health check

_Importance: 3 · Confidence: 1_
