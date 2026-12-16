---
type: CommandRun
title: Inspect Apache virtual host configurations
description: Remote SSH command to audit site settings
resource: agentmemory://observation/obs_mxoqprhl_0f98167311c9
tags: ["Apache virtual hosts", "ServerName", "DocumentRoot", "AllowOverride", "SSH remote command execution", "commandrun"]
timestamp: 2026-12-15T13:31:27.465260+00:00
source: agentmemory
session_id: local-02687f09c1becde0555d3822a4a28f450e576dfb282fb9822bbc3aa8b1a7b6d0
importance: 4
confidence: 1
---
# Summary

The agent executed a remote SSH command to list and inspect specific Apache configuration files for 'ctc' and 'carlton' related sites. This was done to identify ServerNames, DocumentRoots, and override permissions on the remote host.

## Facts
- ctc-le-ssl.conf: ServerName carltontechconsulting.com, DocumentRoot /alpha/sites/ctc, AllowOverride All
- carltoncreation.conf: ServerName carltoncreation.com, DocumentRoot /alpha/sites/cc, AllowOverride All
- Available config files include ctc, carltoncreation, and voip.carltontc.com variants

## Concepts
- Apache virtual hosts
- ServerName
- DocumentRoot
- AllowOverride
- SSH remote command execution

## Files
- `/etc/apache2/sites-enabled/ctc-le-ssl.conf`
- `/etc/apache2/sites-enabled/carltoncreation.conf`

_Importance: 4 · Confidence: 1_
