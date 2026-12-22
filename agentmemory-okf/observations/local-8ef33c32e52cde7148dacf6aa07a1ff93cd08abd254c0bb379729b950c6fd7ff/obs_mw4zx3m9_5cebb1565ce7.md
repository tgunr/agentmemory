---
type: CommandRun
title: SSH authentication diagnostic to Proxmox host 10.1.2.1
description: Inspected ~/.ssh/config, listed public keys, and ran verbose SSH to root@10.1.2.1
resource: agentmemory://observation/obs_mw4zx3m9_5cebb1565ce7
tags: ["SSH configuration", "public key authentication", "SSH verbose debug output", "commandrun"]
timestamp: 2026-11-06T13:14:00.460346+00:00
source: agentmemory
session_id: local-8ef33c32e52cde7148dacf6aa07a1ff93cd08abd254c0bb379729b950c6fd7ff
importance: 4
confidence: 1
---
# Summary

An SSH diagnostic was run against 10.1.2.1 to determine why key-based auth to root fails. The config has dedicated entries (pve.root/pve.local) and a dedicated public key id_rsa.pve.root.pub exists, but the verbose session offered the generic id_rsa instead and was rejected with publickey,password. This suggests the root access key is not being offered or is not authorized on the target.

## Facts
- ~/.ssh/config defines Host pve.root and Host pve.local both pointing to HostName 10.1.2.1; pve.local uses User davec, IdentityFile ~/.ssh/id_rsa, IdentitiesOnly yes, PreferredAuthentications publickey
- Public keys present include id_rsa.pub, id_rsa.pve.root.pub, id_rsa_mikrotik.pub, mikrotik_dsa.pub, pmn.pub, rsyncbackup.pub, github_rsa.pub, and Bitbucket/GitHub keys
- Remote host 10.1.2.1 runs OpenSSH_10.0p2 Debian-7+deb13u4; host key is ssh-ed25519 SHA256:3tmvc4ZAINa78S/kZQD/skLwfHQJiBVEtug2Bn4LJDI and is already known
- Verbose SSH to root@10.1.2.1 offered only /Users/davec/.ssh/id_rsa (RSA SHA256:3w8txWEOzpN7/5/l6u7zlhhK+hcijKudIGawZHohH1o) and authentication failed: Permission denied (publickey,password)

## Concepts
- SSH configuration
- public key authentication
- SSH verbose debug output

## Files
- `~/.ssh/config`
- `/Users/davec/.ssh/id_rsa`
- `/Users/davec/.ssh/id_rsa.pve.root.pub`

_Importance: 4 · Confidence: 1_
