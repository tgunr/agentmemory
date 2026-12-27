---
type: CommandRun
title: himalaya email client lists envelopes
description: Ran /opt/homebrew/bin/himalaya --version and envelope list for account default
resource: agentmemory://observation/obs_mxz5r6va_163d2f0feb80
tags: ["himalaya email client", "envelope listing", "terminal command execution", "commandrun"]
timestamp: 2026-12-22T20:30:10.054118+00:00
source: agentmemory
session_id: local-9114ed19ef025a23fbca72fdb2f7a0e17a5780640e12698591d77f23c9a55913
importance: 5
confidence: 1
---
# Summary

A terminal command executed himalaya v2.1.0 to check its version and list 25 email envelopes from the default account. The output confirms himalaya supports multiple protocols (IMAP, JMAP, SMTP, Gmail, etc.) and displays email metadata including ID, flags, subject, sender, date, and size. This demonstrates successful email envelope retrieval from the local himalaya installation.

## Facts
- himalaya v2.1.0 built for macos aarch64
- Enabled features: +smtp +imap +jmap +gmail +m2dir +rustls-ring +msgraph +maildir +pimdir
- Command: himalaya envelope list --account default --page-size 25, piped through head -60
- Listed 25 email envelopes with IDs ranging from 369999 down to at least 369984
- Sample senders include MoreBeer!, KSGadgets, Subquadratic, Houston Chronicle, Humanoids Daily, ROCKLER, Kickstarter Pledges, PlantSnap, TurboTax, The Movie Database, Trending Kickstarters, Brian Roemmele Report, Military Star, 23andMe
- Command completed successfully in 2229ms with no error

## Concepts
- himalaya email client
- envelope listing
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
