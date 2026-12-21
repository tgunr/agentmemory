---
type: CommandRun
title: Compare reveal-in-finder availability on local mini vs SSH host
description: Confirmed tool installed locally but missing on remote 192.168.88.128
resource: agentmemory://observation/obs_mxqadrod_605add5672b6
tags: ["PATH lookup", "command -v", "SSH remote execution", "SSH BatchMode", "known_hosts", "reveal-in-finder CLI availability", "commandrun"]
timestamp: 2026-12-16T15:29:46.333735+00:00
source: agentmemory
session_id: local-3c17ffb55581f7e0c380804dd4053259f862e32ff02829dbded20c49c05cdc24
importance: 4
confidence: 1
---
# Summary

The agent verified where the reveal-in-finder utility is installed on the local mini machine and then checked the same PATH setup over SSH on 192.168.88.128. The tool resolves locally to /Users/davec/.local/bin/reveal-in-finder, but on the remote host it is not on PATH even though ~/.local/bin is present. This indicates the executable itself is missing remotely, which likely blocks any workflow that assumes reveal-in-finder is available on that host.

## Facts
- Local (mini): "command -v reveal-in-finder" resolves to /Users/davec/.local/bin/reveal-in-finder
- Local PATH includes /Users/davec/.local/bin and /usr/local/bin
- SSH to davec@192.168.88.128 succeeded with BatchMode=yes and ConnectTimeout=6; ED25519 host key was permanently added to known_hosts
- Remote: reveal-in-finder is not-on-PATH (command not found), though remote PATH does contain /Users/davec/.local/bin
- Command exit_code 0, duration 1065 ms, no error
- Conclusion: the binary exists on the local machine but is not installed on the remote host, so it is absent despite the PATH entry

## Concepts
- PATH lookup
- command -v
- SSH remote execution
- SSH BatchMode
- known_hosts
- reveal-in-finder CLI availability

## Files
- `/Users/davec/.local/bin/reveal-in-finder`

_Importance: 4 · Confidence: 1_
