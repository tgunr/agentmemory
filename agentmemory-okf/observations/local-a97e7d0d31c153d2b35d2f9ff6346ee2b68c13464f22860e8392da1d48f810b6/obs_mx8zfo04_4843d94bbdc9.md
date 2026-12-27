---
type: Error
title: Apache config syntax error on remote host 10.1.2.1
description: SCP deploy and apachectl configtest failed
resource: agentmemory://observation/obs_mx8zfo04_4843d94bbdc9
tags: ["Apache configuration", "Apache Options directive", "apachectl configtest", "remote deployment via SCP/SSH", "error"]
timestamp: 2026-12-04T12:51:14.116364+00:00
source: agentmemory
session_id: local-a97e7d0d31c153d2b35d2f9ff6346ee2b68c13464f22860e8392da1d48f810b6
importance: 5
confidence: 1
---
# Summary

A deployment command copied an Apache SSL virtual host configuration to remote host 10.1.2.1 and ran apachectl configtest, which failed because line 20 mixes Options directives with and without +/- prefixes. The config must be corrected before the site can be enabled.

## Facts
- Command: scp /tmp/carltoncrafted.com-le-ssl-enabled.conf to root@10.1.2.1:/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf, then ssh apachectl configtest
- Exit code: 1; duration: 705ms; status: error
- Apache error: AH00526 Syntax error on line 20 of /etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf
- Error message: Either all Options must start with + or -, or no Option may.
- Task ID: local-a97e7d0d31c153d2b35d2f9ff6346ee2b68c13464f22860e8392da1d48f810b6

## Concepts
- Apache configuration
- Apache Options directive
- apachectl configtest
- remote deployment via SCP/SSH

## Files
- `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`
- `/tmp/carltoncrafted.com-le-ssl-enabled.conf`

_Importance: 5 · Confidence: 1_
