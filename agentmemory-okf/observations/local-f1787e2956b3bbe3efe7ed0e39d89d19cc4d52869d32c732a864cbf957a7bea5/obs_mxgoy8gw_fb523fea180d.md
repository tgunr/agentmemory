---
type: CommandRun
title: SSH sparsebundle comparison timed out
description: Remote Time Machine sparsebundle band and diff check for pro and iMacM1
resource: agentmemory://observation/obs_mxgoy8gw_fb523fea180d
tags: ["SSH remote command", "Time Machine sparsebundle", "sparsebundle band comparison", "diff -rq recursive directory comparison", "terminal timeout", "commandrun"]
timestamp: 2026-12-09T22:19:54.080285+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 2
confidence: 1
---
# Summary

A remote SSH command was run to compare Time Machine sparsebundle band counts and recursively diff /tmpool/timemachine against /tank/backup for pro and iMacM1. The terminal tool timed out after 605 seconds, so the comparison results were not obtained. This suggests a slow remote command or large sparsebundle scan.

## Facts
- Terminal tool timed out after 605000 ms, with a configured timeout of 600 seconds and status timeout.
- Command used ssh -o BatchMode=yes root@10.1.2.1 with a remote loop over hosts pro and iMacM1.
- It intended to count bands in /tmpool/timemachine/$b.sparsebundle/bands and /tank/backup/$b.sparsebundle/bands for each host.
- It intended to run diff -rq between each host sparsebundle copies, write output to /tmp/diff-$b.txt, and print line count plus first 3 lines.
- No tool output was captured because the command did not finish.

## Concepts
- SSH remote command
- Time Machine sparsebundle
- sparsebundle band comparison
- diff -rq recursive directory comparison
- terminal timeout

## Files
- `/tmpool/timemachine/pro.sparsebundle`
- `/tank/backup/pro.sparsebundle`
- `/tmpool/timemachine/iMacM1.sparsebundle`
- `/tank/backup/iMacM1.sparsebundle`
- `/tmp/diff-pro.txt`
- `/tmp/diff-iMacM1.txt`

_Importance: 2 · Confidence: 1_
