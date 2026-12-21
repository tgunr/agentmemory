---
type: CommandRun
title: Run USAA finance analysis script on pro.local over SSH
description: Income vs spending, monthly cash flow, and uncategorized transaction export
resource: agentmemory://observation/obs_mtbgoon8_233c425dbd73
tags: ["personal finance analysis", "cash flow report", "transaction categorization", "SSH remote execution", "matplotlib missing dependency", "commandrun"]
timestamp: 2026-08-27T11:50:51.294435+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 3
confidence: 1
---
# Summary

The analyze.py script was executed remotely on pro.local via SSH and produced an income/spending summary, per-month cash flow for 2026, and an uncategorized transaction review CSV. Four of the eight months showed negative net cash flow, and 78 transactions remain uncategorized. Chart output failed silently because matplotlib is not installed on the remote host.

## Facts
- Command: ssh pro.local 'python3 ~/Documents/Finance/USAA/analysis/analyze.py' (exit_code 0)
- Totals: Income $84,035.81; Spending $-80,233.25
- Monthly cash flow 2026-01 through 2026-08: 01 net=$6,246.16, 02 net=$296.89, 03 net=$-745.87, 04 net=$1,006.51, 05 net=$-2,392.47, 06 net=$-958.77, 07 net=$-71.96, 08 net=$422.07
- Negative net months: 2026-03, 2026-05, 2026-06, 2026-07; worst is 2026-05 at -$2,392.47
- 78 uncategorized transactions flagged for review
- Uncategorized review written to /Users/davec/Documents/Finance/USAA/exports/uncategorized_review.csv
- Chart generation skipped: "No module named 'matplotlib'"

## Concepts
- personal finance analysis
- cash flow report
- transaction categorization
- SSH remote execution
- matplotlib missing dependency

## Files
- `~/Documents/Finance/USAA/analysis/analyze.py`
- `/Users/davec/Documents/Finance/USAA/exports/uncategorized_review.csv`

_Importance: 3 · Confidence: 1_
