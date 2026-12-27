---
type: CommandRun
title: Deployed index.php to remote server and verified live site
description: SCP copy, PHP lint, chown, HTTP checks on carltoncrafted.com
resource: agentmemory://observation/obs_mxm21vtl_7b31312c1de6
tags: ["SCP deployment", "PHP syntax validation", "HTTP status verification", "file ownership chown", "commandrun"]
timestamp: 2026-12-13T16:25:30.201055+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 5
confidence: 1
---
# Summary

A deployment command copied a new index.php to a remote server at 10.1.2.1, validated its PHP syntax, set file ownership, then verified the live site at carltoncrafted.com returned HTTP 200 with expected epoxy content and all referenced image assets loaded successfully.

## Facts
- Copied /tmp/atomm/index_new.php to root@10.1.2.1:/alpha/sites/cc/index.php via scp
- Remote php -l reported "No syntax errors detected"
- Remote chown set owner to davec:davec on the deployed file
- curl to https://carltoncrafted.com/?v=epoxy returned HTTP 200, 14394 bytes
- grep found 22 occurrences of 'epoxy' in the downloaded live HTML
- All four image URLs (epoxy-wall, epoxy-board, epoxy-logo, cat-signs .jpg) returned HTTP 200
- Command exit code was 0 with no error

## Concepts
- SCP deployment
- PHP syntax validation
- HTTP status verification
- file ownership chown

## Files
- `/tmp/atomm/index_new.php`
- `/alpha/sites/cc/index.php`
- `/tmp/atomm/live3.html`

_Importance: 5 · Confidence: 1_
