---
type: CommandRun
title: Grep kilo-auto model tiers and Balanced references in docs
description: Ran grep/sed on /tmp/kilo_llms.txt to find Auto Model tier documentation
resource: agentmemory://observation/obs_mudy8um7_70e6eced8efb
tags: ["kilo-auto model tiers", "Kilo Gateway server-side routing", "Auto Model tier IDs", "commandrun"]
timestamp: 2026-09-23T10:17:40.346686+00:00
source: agentmemory
session_id: 20260923_051414_7e108b
importance: 5
confidence: 1
---
# Summary

Searched /tmp/kilo_llms.txt for documentation about Balanced review styles and kilo-auto/* model tier IDs. The file contains extensive references to Auto Model tiers (frontier, efficient, free, small), confirming they are server-resolved via Kilo Gateway with stable client-facing IDs. This matters for understanding model routing, rate limits, and tier selection in the Kilo Code ecosystem.

## Facts
- Command: grep -in "balanced\|kilo-auto/" /tmp/kilo_llms.txt | head -40; echo ---; sed -n '28670,28700p' /tmp/kilo_llms.txt
- Matches found across lines 5595-30085 for "Balanced" review style and "kilo-auto/*" tier references
- Lines 28743-28778 document kilo-auto/frontier, kilo-auto/efficient, kilo-auto/free, kilo-auto/small tiers
- Line 28740: kilo-auto/* tier IDs resolve server-side via Kilo Gateway before provider routing; mappings can change without client releases
- Line 28713: anthropic/claude-sonnet-4.6 described as "Balanced performance and cost"
- Line 29895: free models rate-limited to 200 requests per hour with HTTP 429 on exceed

## Concepts
- kilo-auto model tiers
- Kilo Gateway server-side routing
- Auto Model tier IDs

## Files
- `/tmp/kilo_llms.txt`

_Importance: 5 · Confidence: 1_
