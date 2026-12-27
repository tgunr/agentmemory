---
type: CommandRun
title: Read two emails: VoIP.ms low balance + TurnKey security alert
description: Cron task fetched messages 114954 and 114935 from gmail via himalaya
resource: agentmemory://observation/obs_my0hzrns_100796c40dd2
tags: ["VoIP.ms low balance notification", "TurnKey Linux security alert", "NGINX CVE-2026-123007 HTTP/2 RCE", "Linux kernel CVE-2026-98432 remote takeover", "security update / patch management", "commandrun"]
timestamp: 2026-12-23T19:00:31.816488+00:00
source: agentmemory
session_id: local-85a91fafda6ad320e00ea7cdc3b44c474541ff2dbc4ab9d1c6337c552963c940
importance: 6
confidence: 1
---
# Summary

A cron-triggered himalaya command read two emails: a VoIP.ms low-balance notice for account 581289 ($9.21 remaining) and a TurnKey GNU/Linux security alert detailing two CVEs (NGINX HTTP/2 RCE exploited in the wild, and a Linux kernel remote-takeover flaw). The alert advises applying available fixes for TurnKey 18/19, rebooting for the kernel patch, and upgrading unsupported TurnKey 17 or earlier releases.

## Facts
- VoIP.ms account 581289 balance dropped below $10, current balance $9.21, refill link https://voip.ms/payment
- TurnKey security alert: NGINX CVE-2026-123007 affects HTTP/2 servers, exploitation reported in the wild
- TurnKey security alert: Linux kernel CVE-2026-98432 allows remote takeover, affects all servers including those not running NGINX
- TurnKey 18 or 19 have fixes available; TurnKey 17 or earlier no longer supported and should be upgraded
- Patched kernel may require reboot to activate; check NGINX package via Debian security tracker

## Concepts
- VoIP.ms low balance notification
- TurnKey Linux security alert
- NGINX CVE-2026-123007 HTTP/2 RCE
- Linux kernel CVE-2026-98432 remote takeover
- security update / patch management

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 6 · Confidence: 1_
