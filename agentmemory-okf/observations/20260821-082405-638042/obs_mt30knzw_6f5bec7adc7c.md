---
type: CommandRun
title: curl resolves t.co shortened URL returning HTTP 200
description: Security scan flagged t.co shortener as MEDIUM; auto-approved
resource: agentmemory://observation/obs_mt30knzw_6f5bec7adc7c
tags: ["URL shortener", "curl redirect resolution", "security scan", "t.co", "commandrun"]
timestamp: 2026-08-21T13:57:40.600282+00:00
source: agentmemory
session_id: 20260821_082405_638042
importance: 4
confidence: 1
---
# Summary

A terminal curl command followed a t.co shortened URL using a custom User-Agent and received HTTP 200, but no final redirect URL was recorded. A security scan flagged the shortened URL as MEDIUM severity because t.co obscures the actual destination, yet the command was auto-approved and completed successfully.

## Facts
- Command used curl with Mozilla/5.0 User-Agent to follow https://t.co/8rSELKBaac
- HTTP response code was 200 OK
- Final redirect URL was empty in the output
- Security scan flagged MEDIUM risk for URL shortener t.co hiding destination
- Command was auto-approved by smart approval; exit code 0

## Concepts
- URL shortener
- curl redirect resolution
- security scan
- t.co

## Files
- `/dev/null`

_Importance: 4 · Confidence: 1_
