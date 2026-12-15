---
type: CommandRun
title: List Himalaya Envelopes
description: Querying email envelopes via himalaya CLI
resource: agentmemory://observation/obs_mtxla5r3_3cbc2acb477c
tags: ["IMAP protocol", "CLI email client", "himalaya", "commandrun"]
timestamp: 2026-09-11T23:30:27.607101+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_183008
importance: 2
confidence: 1
---
# Summary

The user executed a command to list email envelopes for the current date using the himalaya CLI. The output shows several IMAP protocol warnings but successfully displays a list of recent messages.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-11
- Detected IMAP warnings regarding missing text and unsolicited HIGHESTMODSEQ responses
- Retrieved 4 recent envelopes including notifications from hermes-agent, Netdata Cloud, and Suno

## Concepts
- IMAP protocol
- CLI email client
- himalaya

_Importance: 2 · Confidence: 1_
