---
type: CommandRun
title: Himalaya email search after 2026-12-21 (default + gmail accounts)
description: Ran himalaya envelope search -s 40 on both accounts; output truncated
resource: agentmemory://observation/obs_my0z4u66_2d48ef5b58da
tags: ["himalaya email search", "syncoid cron monitoring", "sanoid syncoid alerts", "commandrun"]
timestamp: 2026-12-24T03:00:21.822557+00:00
source: agentmemory
session_id: local-b3131be7675fdd47ae9f9303df6e82ccc79685c9971012085e697baf5a95facf
importance: 2
confidence: 1
---
# Summary

Ran a Himalaya envelope search across both the default and Gmail accounts for messages after 2026-12-21, limited to 40 results each. The default account shows recent syncoid cron job reports, sanoid monitoring alerts (critical/warnings), and a mix of newsletters, security alerts, and auction notices. Output was truncated so the Gmail section was not captured.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search -s 40 --account default "after 2026-12-21" and same for --account gmail
- Default account returned syncoid-runner cron cleanup emails (rpool/ROOT/pve-1, dpool, alpha/work, alpha/data, alpha/sources) from davec@carltontc.com
- Sanoid/Syncoid Monitoring: Critical Issues and Warnings emails from root dated 2026-12-22
- Other default-account senders: Harbor Freight (deals), Houston Chronicle (713 Evening), Readwise Books, Chase (new device sign-in), Public Surplus auctions, Readwise daily digest
- Output was truncated after ~41 rows; gmail account section ("=== GMAIL ===") not visible in captured output

## Concepts
- himalaya email search
- syncoid cron monitoring
- sanoid syncoid alerts

_Importance: 2 · Confidence: 1_
