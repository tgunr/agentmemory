---
type: CommandRun
title: SSH directory listing failed on remote host
description: /beta/design/Separators not found on root@10.1.2.1
resource: agentmemory://observation/obs_mw8dvud8_5e7380dcb983
tags: ["SSH remote execution", "directory listing", "FileNotFoundError", "commandrun"]
timestamp: 2026-11-08T22:08:14.969955+00:00
source: agentmemory
session_id: local-b3f25736880fe12eed8793c5108df67ddb0f407727a3ac2577f36c27e8a2f707
importance: 2
confidence: 1
---
# Summary

An SSH command attempted to list files matching special characters in /beta/design/Separators on root@10.1.2.1, but the directory is absent. Both the shell ls pipeline and the Python os.listdir call failed with the same missing-directory error, confirming the path does not exist on the remote system.

## Facts
- SSH command executed against root@10.1.2.1 with ConnectTimeout=8
- Directory /beta/design/Separators does not exist on the remote host
- ls command returned "No such file or directory"
- Python os.listdir raised FileNotFoundError: [Errno 2]
- Exit code was 1, error field was null
- Command attempted to grep filenames containing € ‡ "

## Concepts
- SSH remote execution
- directory listing
- FileNotFoundError

_Importance: 2 · Confidence: 1_
