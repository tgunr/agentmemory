---
type: CommandRun
title: Updated Asterisk recording policies and dialplan remotely
description: Ran SSH commands against root@192.168.88.230 to edit FreePBX recording settings and reload Asterisk
resource: agentmemory://observation/obs_mw0qfhts_e6d38a8370f8
tags: ["Asterisk", "FreePBX", "call recording policies", "extensions_custom.conf", "dialplan", "MySQL callrecording_module", "fwconsole reload", "AMPUSER", "commandrun"]
timestamp: 2026-11-03T13:37:17.817146+00:00
source: agentmemory
session_id: local-6e9812324396b2091d17e9810b88c985c73260ca4c7357481846e1475ddcc7c9
importance: 8
confidence: 1
---
# Summary

The command modified Asterisk/FreePBX call recording policy data and the custom dialplan on a remote host, then reloaded and verified configuration. The checks confirmed the intended ringgroup policy for extension 600, AMPUSER recording state, and the ivr-1 dialplan context.

## Facts
- Executed an SSH command as root@192.168.88.230 and exited with code 0.
- Copied /etc/asterisk/extensions_custom.conf.bak to /etc/asterisk/extensions_custom.conf, then overwrote the target with a CTC header comment and set ownership to asterisk:asterisk.
- Deleted the callrecording_module row where display='inboundroutes' and inserted extension 600 with empty cidnum, callrecording=yes, display=ringgroups.
- Ran fwconsole reload and verification showed callrecording_module entries: extensions 100 and 101 with yes, and ringgroups 600 with yes.
- AMPUSER/100/recording returned 4 matching yes entries, and dialplan show ivr-1 confirmed context ivr-1 created by pbx_config at extensions_additional.conf:1274 with entry 0 setting __ivrreturn=0.
- The command was flagged for overwriting system config and auto-approved by smart approval.

## Concepts
- Asterisk
- FreePBX
- call recording policies
- extensions_custom.conf
- dialplan
- MySQL callrecording_module
- fwconsole reload
- AMPUSER

## Files
- `/etc/asterisk/extensions_custom.conf`
- `/etc/asterisk/extensions_custom.conf.bak`
- `/etc/asterisk/extensions_additional.conf`

_Importance: 8 · Confidence: 1_
