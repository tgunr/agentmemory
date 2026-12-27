---
type: CommandRun
title: Himalaya mail search failed due to query syntax
description: Cron task attempted to search email for Sanoid/Syncoid Monitoring
resource: agentmemory://observation/obs_mxztctjj_5c1372658ccd
tags: ["Himalaya CLI", "mail search query syntax", "CLI option placement", "cron task", "commandrun"]
timestamp: 2026-12-23T07:30:50.383139+00:00
source: agentmemory
session_id: local-30e5dccc40c5149e88149f8b1bbf5370b30edda6468ea21d53982a120a9e2c20
importance: 2
confidence: 1
---
# Summary

A cron task tried to search mail for Sanoid/Syncoid Monitoring using the Himalaya CLI. The search did not run because the CLI rejected the query/option combination with a parse error. The command likely needs corrected filter syntax or option placement before the mail search can succeed.

## Facts
- Ran /opt/homebrew/bin/himalaya envelope search --account default with the quoted subject filter "Sanoid/Syncoid Monitoring" and --page-size 10, piping stderr to stdout through head -20 (2>&1).
- Himalaya returned: Error: cannot parse search emails query `subject Sanoid/Syncoid Monitoring --page-size 10`.
- The parser reported found 'M' expected space between filters, `and`, `or`, or end of input, indicating --page-size 10 was treated as part of the search query.
- Tool status was ok with error_message null and exit_code 0, likely due to the head pipeline, even though the Himalaya command produced a parse error.

## Concepts
- Himalaya CLI
- mail search query syntax
- CLI option placement
- cron task

_Importance: 2 · Confidence: 1_
