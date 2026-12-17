---
type: CommandRun
title: Search email envelopes for urgency
description: Executing himalaya envelope search via terminal
resource: agentmemory://observation/obs_mxq53mf6_48d6d73d75cb
tags: ["CLI email search", "himalaya", "envelope search", "commandrun"]
timestamp: 2026-12-16T13:01:54.882238+00:00
source: agentmemory
session_id: local-593a24a6e7ea08f13166e54789ddcc238390ced4408b5c9b01f5d5b0ba4f8784
importance: 3
confidence: 1
---
# Summary

The user searched for urgent emails received after 2026-12-15 using the himalaya CLI. The search returned two envelopes, one of which contains an "ASAP" subject related to an order.

## Facts
- Command used: /opt/homebrew/bin/himalaya envelope search --account default --json
- Search criteria: after 2026-12-15 and keywords (deadline, urgent, asap) in body or subject
- Found envelope ID 369213: "Order ASAP, get it by Christmas." from noreply@worksharptools.com
- Found envelope ID 369372: "The most fascinating and controversial Houstonians for 2026" from news@houstonchronicle.com

## Concepts
- CLI email search
- himalaya
- envelope search

_Importance: 3 · Confidence: 1_
