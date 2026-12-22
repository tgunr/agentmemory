---
type: CommandRun
title: Listed Gmail envelopes via himalaya CLI
description: Terminal command listing 15 most recent emails from Gmail account
resource: agentmemory://observation/obs_mxwygase_7b9e997f8fb1
tags: ["himalaya CLI", "Gmail", "email envelope listing", "terminal command", "commandrun"]
timestamp: 2026-12-21T07:30:12.254225+00:00
source: agentmemory
session_id: local-06016f07a9bf5223af6962591aab380ecacd6b3456bbe6160ad6d68b1b56592b
importance: 4
confidence: 1
---
# Summary

A terminal command executed successfully to list the 15 most recent email envelopes from a Gmail account using the himalaya CLI. The output shows a mix of personal correspondence (Hermes Agent thread), newsletters, and service notifications, with the most recent being a Tailscale welcome email.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 15
- Exit code: 0, duration: 764ms, status: ok
- Most recent email ID 114822: "Welcome to Tailscale!" from Team Tailscale at 2026-12-21 07:28+00:00
- Multiple emails from davec@mac.com with subject "Re: Hermes Agent" spanning Dec 20-21
- Other senders include Quora, Nextdoor, MyMiniFactory, Kilo Code
- Email sizes range from ~8 KiB to ~123 KiB

## Concepts
- himalaya CLI
- Gmail
- email envelope listing
- terminal command

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
