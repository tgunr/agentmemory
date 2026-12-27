---
type: CommandRun
title: Himalaya email search failed due to misplaced --page-size
description: Cron task attempted to search the default account for mail from root or davec
resource: agentmemory://observation/obs_my18s5q2_5eff02e4f4e1
tags: ["Himalaya CLI", "email search query syntax", "command-line option placement", "cron automation", "commandrun"]
timestamp: 2026-12-24T07:30:26.426387+00:00
source: agentmemory
session_id: local-b7997366fb94f591a775cb5987d9c90d7d2fb35b0597982996c387786794ffd7
importance: 2
confidence: 1
---
# Summary

A cron task tried to search the default Himalaya account for emails from root or davec, limiting results to 15. The himalaya CLI rejected the query because --page-size was included in the parsed search expression, so no email results were returned. The failure was masked by a zero exit code from the pipeline.

## Facts
- The terminal tool ran a himalaya envelope search for account default targeting messages from root or davec with a requested page size of 15.
- Himalaya returned an error: cannot parse search emails query `from root or from davec --page-size 15`.
- The parser reported that '-' was found where it expected a space between filters, `and`, `or`, or end of input.
- The --page-size option was included in the parsed search query rather than accepted as a separate CLI option.
- The tool output reported exit_code 0 despite the embedded error, likely because the command was piped through tail.

## Concepts
- Himalaya CLI
- email search query syntax
- command-line option placement
- cron automation

_Importance: 2 · Confidence: 1_
