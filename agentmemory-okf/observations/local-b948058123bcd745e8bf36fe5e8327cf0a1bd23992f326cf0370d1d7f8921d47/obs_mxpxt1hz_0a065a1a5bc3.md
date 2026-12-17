---
type: CommandRun
title: Search Gmail for urgent emails
description: Using himalaya envelope CLI
resource: agentmemory://observation/obs_mxpxt1hz_0a065a1a5bc3
tags: ["CLI email search", "himalaya envelope", "Gmail search queries", "commandrun"]
timestamp: 2026-12-16T09:37:43.895400+00:00
source: agentmemory
session_id: local-b948058123bcd745e8bf36fe5e8327cf0a1bd23992f326cf0370d1d7f8921d47
importance: 3
confidence: 1
---
# Summary

The user searched for high-priority emails in their Gmail account using the himalaya CLI tool. The search returned a list of recent threads regarding "Hermes Agent", though none of the visible subject lines explicitly contain the urgent keywords used in the query.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope search --account gmail
- Search criteria: subject or body contains "deadline", "urgent", "ASAP", or "today"
- Found multiple recent emails with subject "Re: Hermes Agent" from davec@mac.com
- Email IDs range from 114538 to 114558

## Concepts
- CLI email search
- himalaya envelope
- Gmail search queries

_Importance: 3 · Confidence: 1_
