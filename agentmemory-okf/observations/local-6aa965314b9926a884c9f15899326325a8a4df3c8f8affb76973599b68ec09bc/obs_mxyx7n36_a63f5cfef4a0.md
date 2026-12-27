---
type: CommandRun
title: Cron apt update fails due to SHA1-deprecated LLVM repo signing key
description: Terminal command read cron email via himalaya reporting OpenPGP verification failure
resource: agentmemory://observation/obs_mxyx7n36_a63f5cfef4a0
tags: ["apt repository signature verification", "SHA1 deprecation", "OpenPGP binding signature", "cron daemon", "himalaya email client", "commandrun"]
timestamp: 2026-12-22T16:31:01.026269+00:00
source: agentmemory
session_id: local-6aa965314b9926a884c9f15899326325a8a4df3c8f8affb76973599b68ec09bc
importance: 5
confidence: 1
---
# Summary

A terminal command executed via the himalaya email client read a cron daemon message reporting that daily apt updates failed for the LLVM toolchain repository. The failure occurred because OpenPGP signature verification rejected the repository signing key due to SHA1 being deprecated since 2026-02-01, leaving the repository unupdated with stale indexes. The tool call itself completed successfully.

## Facts
- Tool: terminal, command read email message 369950 using /opt/homebrew/bin/himalaya, status ok, duration 3712ms
- Cron Daemon email from root@pve.polymicro.net reported running /etc/cron.daily on Tue, 22 Dec 2026
- apt.llvm.org/trixie llvm-toolchain-trixie-20 InRelease OpenPGP signature verification failed
- Signing key 6084F3CF814B57C1CF12EFD515CF4D18AF4F7421 has no binding signature; policy rejected non-revocation signature requiring second pre-image resistance
- SHA1 not considered secure since 2026-02-01T00:00:00Z; repository not updated, old index files used

## Concepts
- apt repository signature verification
- SHA1 deprecation
- OpenPGP binding signature
- cron daemon
- himalaya email client

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
