---
type: Error
title: Offsite ZFS sync script launched via nohup/setsid rejected by terminal tool
description: Command blocked: shell-level background wrappers are disallowed; must use background=true flag
resource: agentmemory://observation/obs_mvzmd3bn_4c723b54611c
tags: ["syncoid ZFS replication", "offsite backup sync", "nohup/setsid background process", "terminal background=true", "ssh heredoc script deployment", "远程备份脚本", "error"]
timestamp: 2026-11-02T18:55:41.071098+00:00
source: agentmemory
session_id: 20261030_014348_d4bddf
importance: 5
confidence: 1
---
# Summary

The agent tried to create and launch an offsite ZFS replication script on the host pve.root using nohup/setsid inside a foreground SSH command. The terminal tool rejected it, requiring the command be re-sent as a managed background job with background=true and notify_on_complete=true, with readiness checks in separate commands. Nothing was executed, so the script still needs to be written and started.

## Facts
- Attempted to SSH to host "pve.root" and write /root/offsite-anchor-sync.sh via heredoc, chmod 755, then launch it with nohup setsid and tail /root/offsite-anchor-sync.log
- Script syncs three ZFS datasets via syncoid with --no-privilege-elevation and --sshkey=/root/.ssh/id_rsa.pve.root to root@syncoid.polymicro.net:data1/<dest>
- Dataset mapping: alpha/sources → sources, alpha/repository → repository, alpha/data → data
- Script sets HOME=/root and logs "OFFSITE_ANCHOR_DONE $(date)" at completion
- Command failed with exit_code -1 and empty output; file was never created and no sync ran
- Error message: "Foreground command uses shell-level background wrappers (nohup/disown/setsid). Re-send WITHOUT the wrapper as terminal(command=..., background=true, notify_on_complete=true)"

## Concepts
- syncoid ZFS replication
- offsite backup sync
- nohup/setsid background process
- terminal background=true
- ssh heredoc script deployment
- 远程备份脚本

## Files
- `/root/offsite-anchor-sync.sh`
- `/root/offsite-anchor-sync.log`
- `/root/.ssh/id_rsa.pve.root`

_Importance: 5 · Confidence: 1_
