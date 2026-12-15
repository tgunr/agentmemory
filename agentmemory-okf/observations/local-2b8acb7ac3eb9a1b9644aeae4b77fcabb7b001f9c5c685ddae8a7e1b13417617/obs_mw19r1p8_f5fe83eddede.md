---
type: CommandRun
title: Inspect Plex custom certificate configuration and logs
description: Remote inspection of Plex Media Server certificate settings via SSH
resource: agentmemory://observation/obs_mw19r1p8_f5fe83eddede
tags: ["SSL/TLS handshake", "custom certificates", "Plex Media Server configuration", "journalctl", "commandrun"]
timestamp: 2026-11-03T22:38:09.496239+00:00
source: agentmemory
session_id: local-2b8acb7ac3eb9a1b9644aeae4b77fcabb7b001f9c5c685ddae8a7e1b13417617
importance: 6
confidence: 1
---
# Summary

The command inspected the Plex Media Server configuration and system logs to diagnose SSL/TLS issues. While the custom certificate paths are correctly defined in Preferences.xml, the journal logs indicate a failure to actually install the provided certificate, despite seeing it being detected.

## Facts
- customCertificateDomain is set to "plex.polymicro.net"
- customCertificateKey is located at "/etc/plex-certs/plex.polymicro.net.key"
- customCertificatePath is located at "/etc/plex-certs/plex.polymicro.net.crt"
- Logs show repeated "[CERT] Found a user-provided certificate, but couldn't install it." errors
- Certificate fingerprint identified as b0:31:d9:44:d4:e1:15:8c:04:6c:03:bc:5b:17:77:e3:25:cb:35:01
- Logs show "incomplete TLS handshake" errors from 10.1.2.7

## Concepts
- SSL/TLS handshake
- custom certificates
- Plex Media Server configuration
- journalctl

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`
- `/etc/plex-certs/plex.polymicro.net.key`
- `/etc/plex-certs/plex.polymicro.net.crt`

_Importance: 6 · Confidence: 1_
