---
type: CommandRun
title: Inspect Apache vhost configs and CC document root on 10.1.2.1
description: SSH listing of Apache site directories and /www/html/cc
resource: agentmemory://observation/obs_mx843vlg_3b6ef65e6df6
tags: ["Apache virtual hosts", "remote server inspection", "SSH", "commandrun"]
timestamp: 2026-12-03T22:14:15.988522+00:00
source: agentmemory
session_id: local-a97e7d0d31c153d2b35d2f9ff6346ee2b68c13464f22860e8392da1d48f810b6
importance: 3
confidence: 1
---
# Summary

The command inspected Apache configuration directories on the remote host 10.1.2.1. It confirmed a large set of available virtual host configs, but truncation prevented capturing the full enabled-site list and the /www/html/cc directory contents.

## Facts
- Ran ssh root@10.1.2.1 to list /etc/apache2/sites-enabled/, /etc/apache2/sites-available/, and /www/html/cc/.
- /etc/apache2/sites-available/ contains many vhost configurations, including cloud.conf, cloud-le-ssl.conf, ctc.conf, ctc-le-ssl.conf, carltoncrafted, carltoncreation, docmost.polymicro.net, hermes.polymicro.net, polymicro.net, and others.
- The sites-enabled output was truncated after the 000-default-le-ssl.conf symlink, so the complete enabled-site set is not visible.
- The output was truncated before the /www/html/cc/ listing, so the CC document root contents were not captured.
- Command completed successfully with status ok in 42629 ms.

## Concepts
- Apache virtual hosts
- remote server inspection
- SSH

## Files
- `/etc/apache2/sites-enabled/`
- `/etc/apache2/sites-available/`
- `/www/html/cc/`

_Importance: 3 · Confidence: 1_
