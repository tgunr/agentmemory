---
type: discovery
title: Listening ports check for hermes/electron/node
description: lsof scan found two node listeners, no electron/hermes
resource: agentmemory://observation/obs_mtyepkwm_16e832b87736
tags: ["port scanning", "lsof", "process discovery", "discovery"]
timestamp: 2026-09-12T13:14:15.947767+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 3
confidence: 1
---
# Summary

A scan of listening TCP ports filtered for hermes/electron/node/4333/9333 returned two node processes: PID 13725 on localhost:3113 and PID 59444 on all interfaces:8443. No hermes or electron processes appeared, and the expected ports 4333/9333 were absent, indicating those services are not currently running.

## Facts
- node PID 13725 listening on 127.0.0.1:3113 (IPv4)
- node PID 59444 listening on *:8443 (IPv6, all interfaces)
- No processes matching "hermes" or "electron" were found listening
- Ports 4333 and 9333 not present in output

## Concepts
- port scanning
- lsof
- process discovery

_Importance: 3 · Confidence: 1_
