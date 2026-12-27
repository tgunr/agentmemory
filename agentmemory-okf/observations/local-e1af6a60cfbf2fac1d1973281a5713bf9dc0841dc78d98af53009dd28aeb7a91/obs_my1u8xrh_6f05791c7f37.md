---
type: CommandRun
title: Himalaya envelope list returned six cron mail entries
description: Terminal query of the default Himalaya account for cron-related envelopes
resource: agentmemory://observation/obs_my1u8xrh_6f05791c7f37
tags: ["Himalaya mail CLI", "mail envelope listing", "cron", "terminal pipe filtering", "commandrun"]
timestamp: 2026-12-24T17:31:21.197247+00:00
source: agentmemory
session_id: local-e1af6a60cfbf2fac1d1973281a5713bf9dc0841dc78d98af53009dd28aeb7a91
importance: 3
confidence: 1
---
# Summary

A terminal command listed up to 400 envelopes in the default Himalaya account and filtered for lines containing a cron test. Six matching envelopes were returned, all with the same /etc/cron.daily run-parts invocation. This indicates repeated cron-related mail entries in the mailbox.

## Facts
- Command: cd /tmp; /opt/homebrew/bin/himalaya envelope list --account default --page-size 400 2>&1 | grep -E 'Cron <root@pve> test -x' | cut -c1-120
- Command exited with code 0 and no error message.
- Six matching mail envelope IDs were returned: 370138, 370042, 369950, 369847, 369781, and 369710.
- Each match contained: Cron <root@pve> test -x /usr/sbin/anacron || { cd / && run-parts --report /etc/cron.daily; }

## Concepts
- Himalaya mail CLI
- mail envelope listing
- cron
- terminal pipe filtering

_Importance: 3 · Confidence: 1_
