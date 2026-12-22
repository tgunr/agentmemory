---
type: CommandRun
title: Listed recent email envelopes with himalaya
description: Terminal command showing last 15 email headers from default account
resource: agentmemory://observation/obs_mxybs03u_38b521b6d058
tags: ["himalaya email client", "email envelope listing", "Proxmox VE cron backup", "syncoid", "commandrun"]
timestamp: 2026-12-22T06:30:59.466304+00:00
source: agentmemory
session_id: local-38a7df66857316e40a6cccc5d99d583facdbec603135b00b5d56a9a468a61b88
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya email client to list envelopes from the default account, displaying the 15 most recent message headers. The command completed successfully with no errors. The inbox contains automated Proxmox VE backup notifications alongside commercial emails from retailers and services.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope list --account default -s 25 2&>1 | tail -15
- Exit code: 0, status: ok, duration: 1481 ms
- Task ID: cron:4146a8cc1cca:1ea317e05cab4a87ace5f0562377fc68
- Output includes Proxmox VE cron backup emails from syncoid-runner for datasets beta/zips, alpha/www, and beta/3cl
- Other senders include Amazon.com, Prime Video, FedEx Delivery Manager, Etsy Sellers, Firecore, and AAA Visa Signature

## Concepts
- himalaya email client
- email envelope listing
- Proxmox VE cron backup
- syncoid

_Importance: 3 · Confidence: 1_
