---
type: CommandRun
title: Deploy design-selection.js to remote server
description: Using scp and ssh to transfer and verify a JavaScript file
resource: agentmemory://observation/obs_mxooa4v6_c8d2b16493bb
tags: ["remote deployment", "scp/ssh", "checksum verification", "file permissions", "commandrun"]
timestamp: 2026-12-15T12:23:19.074384+00:00
source: agentmemory
session_id: local-f21014902582909c1db11a9ccf911e44f682b330d6786b66039e9d3ba6c61261
importance: 6
confidence: 1
---
# Summary

The user executed a complex shell pipeline to securely copy, validate, install, and permission a JavaScript file on a remote production/staging server. The deployment was successful as verified by matching SHA256 hashes between local and remote files.

## Facts
- File transferred from work/design-selection.js to root@10.1.2.1:/tmp/ccstage/design-selection.js
- Remote file moved to /alpha/sites/cc/admin/design-selection.js
- Permissions set to 644 and owner set to www-data:www-data on the remote host
- SHA256 checksum verified: d9d3712d4994eea70250334edf262b1779a448c7bf3f944a243d4f845f19873b
- The command included a node --check syntax validation on the remote side

## Concepts
- remote deployment
- scp/ssh
- checksum verification
- file permissions

## Files
- `work/design-selection.js`
- `/alpha/sites/cc/admin/design-selection.js`

_Importance: 6 · Confidence: 1_
