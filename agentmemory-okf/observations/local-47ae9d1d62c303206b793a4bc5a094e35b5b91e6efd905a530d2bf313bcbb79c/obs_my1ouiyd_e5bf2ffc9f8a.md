---
type: CommandRun
title: Checked himalaya version and default inbox envelopes
description: Command completed successfully; output was truncated
resource: agentmemory://observation/obs_my1ouiyd_e5bf2ffc9f8a
tags: ["himalaya", "email CLI", "inbox inspection", "commandrun"]
timestamp: 2026-12-24T15:00:10.741964+00:00
source: agentmemory
session_id: local-47ae9d1d62c303206b793a4bc5a094e35b5b91e6efd905a530d2bf313bcbb79c
importance: 3
confidence: 1
---
# Summary

Ran himalaya to verify the installed version and inspect the default account inbox. The command succeeded and returned a table of recent envelopes, but the displayed output was truncated before the full page could be seen.

## Facts
- himalaya v2.1.0 is installed at /opt/homebrew/bin/himalaya with +smtp +imap +jmap +gmail +m2dir +rustls-ring +msgraph +maildir +pimdir features
- Envelope list for account default with page-size 20 completed without error
- Output was piped through head -40, so only the first 15 visible envelope rows are shown (IDs 370144-370159, excluding 370150)
- Visible messages include T-Mobile order documents and order confirmations, cron syncoid cleanup notices from davec@carltontc.com, Kickstarter/EasyBacker/CoBacker/KSGadgets promotions, Instagram unread messages, a ChatGPT health update, and a USPS daily digest entry
- Visible envelope dates are around 2026-12-24 and no flags are shown for the listed messages

## Concepts
- himalaya
- email CLI
- inbox inspection

_Importance: 3 · Confidence: 1_
