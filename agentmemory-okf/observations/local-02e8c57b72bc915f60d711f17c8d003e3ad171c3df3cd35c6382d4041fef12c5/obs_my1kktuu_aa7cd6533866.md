---
type: CommandRun
title: Read cron email with Himalaya and saw apt LLVM signing error
description: Himalaya message 370138 on default account exposed /etc/cron.daily/netdata-updater apt output
resource: agentmemory://observation/obs_my1kktuu_aa7cd6533866
tags: ["Himalaya email client", "cron daily jobs", "apt repository signature verification", "SHA1 signature policy", "Debian trixie and llvm-toolchain", "quoted-printable MIME", "commandrun"]
timestamp: 2026-12-24T13:00:39.846499+00:00
source: agentmemory
session_id: local-02e8c57b72bc915f60d711f17c8d003e3ad171c3df3cd35c6382d4041fef12c5
importance: 5
confidence: 1
---
# Summary

A routine Himalaya read of cron email ID 370138 exposed the daily netdata-updater apt run and an LLVM repository key/signature policy failure. The apt command likely failed for that repository due to a SHA1-based positive certification no longer accepted by the system's policy, even though the email-reading command itself exited successfully.

## Facts
- Command ran: /opt/homebrew/bin/himalaya message read --account default 370138 | head -30; exit code 0 after 1820 ms.
- Email 370138 is from Cron Daemon <davec@carltontc.com> to root@pve.polymicro.net, dated Thu, 24 Dec 2026 06:55:20 -0600, subject Cron <root@pve> test -x /usr/sbin/anacron || { cd / && run-parts --report /etc/cron.daily; }.
- Message is 1.85 MiB text/plain with UTF-8 and quoted-printable encoding; body begins with output from /etc/cron.daily/netdata-updater.
- The netdata-updater log shows apt repository updates for Debian trixie, trixie-backports, security, neo4j, Microsoft Code, Tailscale, NodeSource 20, Sury PHP, LLVM, Proxmox, and FileBot.
- Key failure: https://apt.llvm.org/trixie llvm-toolchain-trixie-20 InRelease returned error: Signing key 6084F3CF814B57C1CF12EFD515CF4D18AF4F7421 is not bound; no binding signature at 2026-02-19T22:37:24Z because policy rejected non-revocation signature PositiveCertification requiring second pre-image resistance, as SHA1 is not considered secure since 2026-02-01T00:00:00Z.

## Concepts
- Himalaya email client
- cron daily jobs
- apt repository signature verification
- SHA1 signature policy
- Debian trixie and llvm-toolchain
- quoted-printable MIME

## Files
- `/etc/cron.daily/netdata-updater`

_Importance: 5 · Confidence: 1_
