---
type: CommandRun
title: Investigated /Users symlink and home directory structure
description: Terminal command checked /Users symlink, mount type, .cloudflared existence, and symlink creation logs
resource: agentmemory://observation/obs_mxykybhd_c97a1ef5c2c8
tags: ["symlink", "ZFS mount", "filesystem investigation", "/Users -> /home", "commandrun"]
timestamp: 2026-12-22T10:47:50.689723+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 4
confidence: 1
---
# Summary

Ran a diagnostic command to determine how /Users relates to /home, confirmed /Users is a root-owned symlink to /home on a ZFS mount, verified .cloudflared is absent, and searched Hermes logs for the symlink's origin with no results.

## Facts
- /Users is a symlink to /home, owned by root, created Dec 22 04:06
- /home is mounted as ZFS with options rw,noatime,xattr,posixacl,casesensitive
- /home/davec/.cloudflared does not exist
- /Users/davec contains .agentmemory, agentmemory, .agents, .abacusai, .abacusai-server directories
- No log entries found in /home/davec/.hermes/logs/*.log about /Users symlink creation

## Concepts
- symlink
- ZFS mount
- filesystem investigation
- /Users -> /home

## Files
- `/Users`
- `/home`
- `/Users/davec`
- `/home/davec/.cloudflared`
- `/home/davec/.hermes/logs/*.log`

_Importance: 4 · Confidence: 1_
