---
type: CommandRun
title: Public IP and geolocation lookup via terminal
description: Executed curl against ifconfig.me and ipinfo.io
resource: agentmemory://observation/obs_my3jb1j3_2cf4b4e3f195
tags: ["public IP lookup", "geolocation API", "terminal curl command", "commandrun"]
timestamp: 2026-12-25T22:00:35.967642+00:00
source: agentmemory
session_id: local-231caf26d57259cc567a5389afddb309356298a42ef6148c8b11962e6682ba46
importance: 2
confidence: 1
---
# Summary

A terminal command queried ifconfig.me and ipinfo.io to retrieve the machine's public IP and geolocation metadata. The request succeeded with exit code 0 in 314ms, identifying the address as 98.96.55.218 in Willis, Texas, USA, served by AS35847 Ezee Fiber.

## Facts
- Command: curl -s --max-time 10 https://ifconfig.me; echo; curl -s --max-time 10 https://ipinfo.io/json 2>/dev/null | head -20
- Public IP: 98.96.55.218
- Hostname: 98-96-55-218.dyn.tachusfiber.net
- Location: Willis, Texas, US (30.4249,-95.4799), timezone America/Chicago
- ISP: AS35847 Ezee Fiber, postal 77378
- Exit code 0, status ok, duration 314ms

## Concepts
- public IP lookup
- geolocation API
- terminal curl command

_Importance: 2 · Confidence: 1_
