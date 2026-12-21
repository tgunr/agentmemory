---
type: CommandRun
title: SSH directory listing command fails due to shell quoting
description: post_tool_call hook, task local-666bd5c326e79c475c227883066cd9a683b6c3dd9fbb83dedcc3779efbc10a53
resource: agentmemory://observation/obs_mx8zlx6g_143d1eac356d
tags: ["SSH remote command execution", "shell quoting and escaping", "zsh parse error", "command exit code handling", "commandrun"]
timestamp: 2026-12-04T12:56:05.944325+00:00
source: agentmemory
session_id: local-666bd5c326e79c475c227883066cd9a683b6c3dd9fbb83dedcc3779efbc10a53
importance: 4
confidence: 1
---
# Summary

A terminal command was executed over SSH to list /var/www/html on host 10.1.2.1 and inspect /var/www/html/apple-all. The command failed with exit code 1 because the remote zsh shell interpreted the literal == after echo as a command, producing "zsh:1: == not found". The first part of the pipeline printed directory contents before the error occurred.

## Facts
- Tool: terminal, tool_call_id: call_874411bed319ea88dcd21e4b, duration: 278 ms
- SSH target: root@10.1.2.1
- Command: ls /var/www/html | head -60; echo ===; ls -la /var/www/html/apple-all 2&1 | head -30
- Exit code: 1, status: error, error_message: exit 1
- Remote zsh error: zsh:1: == not found, caused by unquoted === token in the remote command string
- Partial output listed /var/www/html contents including abuseipdb-verification.html, admin, cc, crs, ctc, epoxy_calc.html, favicon.ico, froxlor, gcodegen.html, index.html, phpmyadmin, phppgadmin, pihole, postgresql, robots.txt, RouterOS, speedtest, webalizer, and others

## Concepts
- SSH remote command execution
- shell quoting and escaping
- zsh parse error
- command exit code handling

## Files
- `/var/www/html`
- `/var/www/html/apple-all`

_Importance: 4 · Confidence: 1_
