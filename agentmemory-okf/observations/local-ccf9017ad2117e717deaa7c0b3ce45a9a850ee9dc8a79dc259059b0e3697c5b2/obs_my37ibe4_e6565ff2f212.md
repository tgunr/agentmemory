---
type: CommandRun
title: List Gmail envelopes via himalaya CLI
description: Terminal command listing 20 recent emails from Gmail account
resource: agentmemory://observation/obs_my37ibe4_e6565ff2f212
tags: ["himalaya CLI", "email envelope listing", "terminal command", "Gmail account", "commandrun"]
timestamp: 2026-12-25T16:30:19.948139+00:00
source: agentmemory
session_id: local-ccf9017ad2117e717deaa7c0b3ce45a9a850ee9dc8a79dc259059b0e3697c5b2
importance: 3
confidence: 1
---
# Summary

The agent ran a himalaya CLI command to list 20 email envelopes from a Gmail account. The command completed successfully in 887ms, returning a formatted table of recent emails including holiday messages, Hermes Agent threads, and various digests. This demonstrates email access via the himalaya terminal mail client.

## Facts
- Executed: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 20 2>&1 | head -40
- Tool: terminal; status: ok; is_error: false; duration: 887 ms
- Task ID: cron:4146a8cc1cca:7e932a064625441188e8f0e2ef3250e4; Tool call ID: call_ae2d85b6a5bd36b376a9fb25
- Returned 20 email envelopes with ID, flags, subject, from, date, and size columns
- Subjects include VoIP.ms Low Balance, Merry Christmas from Procolored, multiple Re: Hermes Agent threads, Quora Digest, and Internxt

## Concepts
- himalaya CLI
- email envelope listing
- terminal command
- Gmail account

_Importance: 3 · Confidence: 1_
