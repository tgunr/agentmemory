---
type: CommandRun
title: List Gmail emails via himalaya CLI
description: Filtered envelope list from gmail account showing recent non-newsletter messages
resource: agentmemory://observation/obs_mxvvvrtl_626069f6b2b6
tags: ["himalaya email CLI", "Gmail envelope list", "terminal command pipeline (awk, grep, head)", "commandrun"]
timestamp: 2026-12-20T13:30:29.142600+00:00
source: agentmemory
session_id: local-4fc0a22c307bd4ef14c6b4d0d8fe263b183b310fb4b05956a1b341bd7cac57e5
importance: 3
confidence: 1
---
# Summary

Ran a himalaya CLI command to list recent Gmail envelopes, filtered out newsletters and promotional emails, and displayed the top 40 messages by date, sender, and subject. The inbox is dominated by an ongoing "Re: Hermes Agent" email thread from davec@mac.com across Dec 19-20, 2026, interspersed with service notifications from Ollama, Apple, Ground News, Shop, and others.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 60
- Output piped through awk to extract DATE, FROM, SUBJECT fields separated by ┆ delimiter
- grep filter excluded newsletters/promotional senders (kickstarter, medium, github, vercel, cloudflare, substack, linkedin, etc.)
- head -40 limited output to 40 lines
- Most results are "Re: Hermes Agent" thread from davec@mac.com between 2026-12-19 and 2026-12-20
- Other senders include Ollama, Apple, Ground News, Shop, Nextdoor, Gridfinity Generator, Atomm, Greenlite Holdings, VoIP.ms
- Exit code: 0, no errors

## Concepts
- himalaya email CLI
- Gmail envelope list
- terminal command pipeline (awk, grep, head)

_Importance: 3 · Confidence: 1_
