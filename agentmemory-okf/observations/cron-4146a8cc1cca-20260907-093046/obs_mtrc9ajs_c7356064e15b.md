---
type: CommandRun
title: Himalaya envelope list CLI options and query syntax
description: Inspecting help output for envelope listing flags, sorting, filtering, and pagination
resource: agentmemory://observation/obs_mtrc9ajs_c7356064e15b
tags: ["Himalaya mail CLI", "envelope listing", "CLI query syntax", "sorting and filtering", "TOML configuration", "pagination options", "commandrun"]
timestamp: 2026-09-07T14:31:13.570091+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_093046
importance: 2
confidence: 1
---
# Summary

The help output for himalaya envelope list documents envelope sorting/filtering plus pagination, account selection, and configuration flags. It clarifies how to build listing commands with subject/body queries, multi-key ordering, folder/page/page-size settings, account overrides, and table width limits. This is useful for constructing correct mail CLI syntax without guessing.

## Facts
- The inspected help text documents sorting by sender with from [order], by recipient with to [order], and by subject with subject [order].
- Sorting can also use <kind> asc or <kind> desc to order envelopes by a given kind in ascending or descending order.
- Query examples include subject foo and body bar to filter envelopes containing foo in the subject and bar in text bodies, and order by date desc subject to sort by descending date (most recent first) then ascending subject; the examples also show combined filters and ordering.
- Options include -f/--folder <NAME> with default INBOX, -p/--page <NUMBER> starting at 1 with default 1 (out-of-bounds page requests produce an error), and -s/--page-size <NUMBER> to set envelopes per page.
- -a/--account <NAME> overrides the default account, where an account name corresponds to a root-level entry in the TOML configuration table.
- -w/--max-width <PIXELS> caps the table width in pixels and may shrink columns with ellipsis; -c/--config <PATH> overrides the default configuration file path.
- The command completed with exit code 0.

## Concepts
- Himalaya mail CLI
- envelope listing
- CLI query syntax
- sorting and filtering
- TOML configuration
- pagination options

_Importance: 2 · Confidence: 1_
