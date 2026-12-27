---
type: Search
title: Searched .hermes for triage-related files
description: Cron task found 23 matches (truncated at 20) for pattern *triage*
resource: agentmemory://observation/obs_mxysxozr_c8ed578d173c
tags: ["file glob search", "triage files", "Hermes agent profiles and skills", "search"]
timestamp: 2026-12-22T14:31:18.471310+00:00
source: agentmemory
session_id: local-a4b5499cbcd9bcac265afae8bf9243181981dfb08c28b8c8362285fe0c3e24f5
importance: 3
confidence: 1
---
# Summary

A scheduled cron task searched the Hermes agent directory for all files matching "*triage*". It returned 23 total matches (results truncated at 20), revealing email triage state/logs, multiple email-inbox-triage skill copies across profiles, triage reference docs for PVE host and RPC errors, and reverse-proxy-triage skill copies across profiles. This maps the triage-related footprint within the Hermes configuration.

## Facts
- Tool: search_files, path: /Users/davec/.hermes, pattern: *triage*, limit: 20
- Status: ok, duration: 20539ms, no error
- total_count: 23, truncated: true, total_count_is_lower_bound: true
- Found email-triage-lastrun.txt and mail-triage-state.json (.bak-20261219)
- Found email-inbox-triage skill dirs across profiles: develop, mini, desktop, documents, ctc, hermes-agent, free
- Found pve-host-triage.md and rpc-method-unavailable-triage.md reference files
- Found reverse-proxy-triage dirs across profiles: develop, mini, free, desktop, documents, ctc
- Task ID: cron:4146a8cc1cca:dd1dcbdd0f4044f1aa0f88c3fc8c2cfc

## Concepts
- file glob search
- triage files
- Hermes agent profiles and skills

## Files
- `/Users/davec/.hermes`
- `/Users/davec/.hermes/email-triage-lastrun.txt`
- `/Users/davec/.hermes/mail-triage-state.json`
- `/Users/davec/.hermes/skills/email/email-inbox-triage`
- `/Users/davec/.hermes/skills/devops/reverse-proxy-triage`

_Importance: 3 · Confidence: 1_
