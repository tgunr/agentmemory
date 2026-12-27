---
type: CommandRun
title: Inspected /alpha directory and Samba share configuration
description: Terminal command listing paths and grepping /etc/samba/smb.conf for [alpha] section
resource: agentmemory://observation/obs_mxyk6xau_58610a805fdd
tags: ["Samba file share configuration", "symbolic link", "Elasticsearch index mapping", "commandrun"]
timestamp: 2026-12-22T10:26:32.598069+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 5
confidence: 1
---
# Summary

Ran a terminal command to verify the existence and ownership of several alpha-related paths and to inspect the Samba configuration for an [alpha] share. The results confirm /alpha is the real directory, /Volumes/alpha is a symlink to it, home-based alpha paths are absent, and Samba exposes /alpha as a writable, browsable share tied to the elasticsearch index alpha*.

## Facts
- /alpha exists as a directory owned by davec:staff with drwxr-xr-x permissions
- /Volumes/alpha is a symlink pointing to /alpha
- /home/alpha and /home/projects/alpha do not exist
- /etc/samba/smb.conf lines 139-143 define [alpha] share with path=/alpha, writable=yes, browsable=yes, elasticsearch:index=alpha*

## Concepts
- Samba file share configuration
- symbolic link
- Elasticsearch index mapping

## Files
- `/etc/samba/smb.conf`
- `/alpha`
- `/Volumes/alpha`

_Importance: 5 · Confidence: 1_
