---
type: CommandRun
title: SMB connectivity and performance diagnostic
description: Analyzing SMB share status, write throughput, and server configuration
resource: agentmemory://observation/obs_mxohtayw_3c5d708dc96a
tags: ["SMB protocol", "smbutil", "network throughput", "SMB signing", "SMB encryption", "commandrun"]
timestamp: 2026-12-15T09:22:16.136288+00:00
source: agentmemory
session_id: local-53ba8f631e7993a6608042dbaaf54b81784c0ef897ae9637ba3f66aabf20116f
importance: 5
confidence: 1
---
# Summary

The user executed a diagnostic suite to check the status of an SMB share named 'davec'. The command verified SMB protocol versions, signing capabilities, and performed a write performance test to baseline throughput.

## Facts
- SMB version detected: SMB_3.1.1
- SMB signing algorithm: AES_128_GMAC
- SMB encryption is currently OFF
- Performed a 64MiB write probe to /Volumes/davec/.move-probe.bin to test throughput
- Attempted to retrieve smb.conf from remote host pve.local via SSH

## Concepts
- SMB protocol
- smbutil
- network throughput
- SMB signing
- SMB encryption

## Files
- `/Volumes/davec/.move-probe.bin`
- `/etc/samba/smb.conf`

_Importance: 5 · Confidence: 1_
