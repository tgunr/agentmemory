---
type: CommandRun
title: Read D-Wave SEC filing email via himalaya CLI
description: Terminal command read message 369923 from default mail account
resource: agentmemory://observation/obs_mxyapp0p_309bc799db7e
tags: ["himalaya CLI email client", "SEC Form 4 filing", "terminal command execution", "commandrun"]
timestamp: 2026-12-22T06:01:12.169630+00:00
source: agentmemory
session_id: local-c22cdd1c2665971196f9559983cece6da6e3f21fa13d64f1618de7b4ed3a800b
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya email CLI to read message 369923 from the default account. The command completed successfully in 1599 ms and returned an email from D-Wave notifying the recipient of a new SEC Form 4 filing (Statement of Changes in Beneficial Ownership) posted to D-Wave's website on December 21, 2026.

## Facts
- Command: /opt/homebrew/bin/himalaya message read --account default 369923 2>&1 | head -40
- Tool: terminal, status ok, no error, duration 1599 ms
- Email from D-Wave <no-reply@q4inc.com> to davec@mac.com, dated Tue, 22 Dec 2026 00:51:00 +0000
- Subject: D-Wave - 4 (Statement of Changes in Beneficial Ownership) SEC Filing
- Email body reports D-Wave added a new SEC filing to its website on 12-21-2026

## Concepts
- himalaya CLI email client
- SEC Form 4 filing
- terminal command execution

_Importance: 3 · Confidence: 1_
