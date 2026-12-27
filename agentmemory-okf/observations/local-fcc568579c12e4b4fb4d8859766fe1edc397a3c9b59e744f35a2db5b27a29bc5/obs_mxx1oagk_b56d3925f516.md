---
type: CommandRun
title: himalaya envelope list page 2 executed via terminal
description: Listed emails from default account using himalaya CLI
resource: agentmemory://observation/obs_mxx1oagk_b56d3925f516
tags: ["himalaya CLI email client", "email envelope listing", "terminal command execution", "commandrun"]
timestamp: 2026-12-21T09:00:23.924322+00:00
source: agentmemory
session_id: local-fcc568579c12e4b4fb4d8859766fe1edc397a3c9b59e744f35a2db5b27a29bc5
importance: 2
confidence: 1
---
# Summary

A terminal command ran himalaya to list page 2 of email envelopes for the default account. The command completed successfully in 1351ms, returning a formatted table of roughly 17 email messages dated December 20, 2026, mostly newsletters and promotional emails.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 20 --page 2
- Status: ok, duration 1351ms, no error message
- Displayed email envelopes with IDs 369809 through approximately 369793
- Emails dated 2026-12-20 from senders including MoreBeer!, KSGadgets, Product Hunt Weekly, Klarna, GoDaddy Renewals

## Concepts
- himalaya CLI email client
- email envelope listing
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
