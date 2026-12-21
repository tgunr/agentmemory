---
type: CommandRun
title: Grok-to-OKF dry-run export test
description: Validated conversion script on a Grok export zip with limit 2
resource: agentmemory://observation/obs_mthhlb9v_687f041cb634
tags: ["grok export conversion", "OKF format", "markdown frontmatter", "dry-run validation", "commandrun"]
timestamp: 2026-08-31T17:02:50.704704+00:00
source: agentmemory
session_id: 20260831_113639_4c9b39
importance: 3
confidence: 1
---
# Summary

The agent dry-ran the Grok-to-OKF conversion script on a downloaded export zip to verify output formatting before a full run. The script parsed the JSON export and produced sample OKF conversation records with frontmatter, then reported clean success with no errors.

## Facts
- Command ran ~/.hermes/scripts/grok_to_okf.py on /Users/davec/Downloads/0b23b38b-0db2-4f8b-b17d-2b9a640d6cc2.zip with --dry-run --limit 2
- Export contained 121 conversations, 17 projects, and 89 media_posts
- Sample output was an OKF Conversation titled Maple Wooden Plaques Glue-Up with resource grok://conversation/c5238713-0005-4755-aa6e-60c40c0ecb21 and 6 messages, timestamp 2026-08-31T15:10:25Z
- Result: 2 written dry-run, 0 empty skipped, 0 errors, exit code 0

## Concepts
- grok export conversion
- OKF format
- markdown frontmatter
- dry-run validation

## Files
- `/Users/davec/Downloads/0b23b38b-0db2-4f8b-b17d-2b9a640d6cc2.zip`
- `~/.hermes/scripts/grok_to_okf.py`

_Importance: 3 · Confidence: 1_
