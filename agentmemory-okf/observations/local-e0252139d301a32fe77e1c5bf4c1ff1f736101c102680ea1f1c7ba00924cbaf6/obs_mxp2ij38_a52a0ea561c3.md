---
type: CommandRun
title: Search Gmail envelopes via Himalaya
description: Executing CLI command to list recent emails
resource: agentmemory://observation/obs_mxp2ij38_a52a0ea561c3
tags: ["CLI email client", "himalaya", "envelope search", "JSON output", "commandrun"]
timestamp: 2026-12-15T19:01:45.380435+00:00
source: agentmemory
session_id: local-e0252139d301a32fe77e1c5bf4c1ff1f736101c102680ea1f1c7ba00924cbaf6
importance: 3
confidence: 1
---
# Summary

The user executed a terminal command using the Himalaya CLI to search for Gmail envelopes sent after 2026-12-14. The command returned a JSON list of recent emails, providing metadata like subject, sender, recipient, and timestamp.

## Facts
- Command used: /opt/homebrew/bin/himalaya envelope search --account gmail --json --page-size 50 "after 2026-12-14"
- Found several recent envelopes including subjects: "Get Your Garage Ready...", "Ready to unify Dev and Ops?", "Termination of Workbench Account Access", and "Re: Hermes Agent"
- Email IDs retrieved range from 114522 to 114529

## Concepts
- CLI email client
- himalaya
- envelope search
- JSON output

_Importance: 3 · Confidence: 1_
