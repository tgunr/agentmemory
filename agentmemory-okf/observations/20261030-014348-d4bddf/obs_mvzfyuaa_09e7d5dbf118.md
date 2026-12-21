---
type: FileRead
title: Proxmox host administration skill loaded
description: Skill documentation for administering and upgrading Proxmox VE hosts
resource: agentmemory://observation/obs_mvzfyuaa_09e7d5dbf118
tags: ["Proxmox VE", "apt repository configuration", "apt-get indextargets", "ZFS", "IPMI/BMC out-of-band access", "qm VM start failures", "host service to container migration", "legacy OS QEMU guests", "fileread"]
timestamp: 2026-11-02T15:56:38.478137+00:00
source: agentmemory
session_id: 20261030_014348_d4bddf
importance: 4
confidence: 1
---
# Summary

The agent loaded the proxmox-host-administration skill to guide administering and upgrading Proxmox VE hosts. The skill stresses verifying what apt actually fetches with apt-get indextargets instead of trusting source files, and diagnosing VM start failures from the first qmstart task. This matters because stale repo entries can make a frozen host appear patchable.

## Facts
- Skill proxmox-host-administration v1.0.0 (author systems, MIT) covers Proxmox VE host administration and upgrades; tags include proxmox, pve, apt, upgrade, zfs, ipmi, reboot.
- Related skills: sanoid-syncoid-operations, smb-troubleshooting, systemd-service-triage.
- Hosts: pve.root via ssh pve.root as root, pve.local as davec; read the host's workspace/<machine>/AGENTS.md dossier first, escalating to pve.root only for hypervisor, ZFS and system-service work.
- Do not trust repo configs: *.save and *.1.save files in /etc/apt/sources.list.d/ are inert backups; grep '^deb' includes cruft and misleads; ground truth is apt-get indextargets --format '$(SITE) | $(RELEASE) | $(COMPONENT)' | sort -u.
- Archive stale repo files rather than deleting; move *.save entries to a dated directory such as /root/apt-sources-archive-$(date +%F) because apt ignores non-.list/.sources files.
- Decisive PVE check: apt-cache policy pve-manager; if Candidate equals Installed and the version table shows only /var/lib/dpkg/status, no PVE repo is contributing and the host is frozen.
- Healthy no-subscription repo is https://download.proxmox.com/debian/pve <codename> pve-no-subscription over https; enterprise.proxmox.com entries need separate handling.
- VM start failures (qemu lock timeout, no zvol device link, explicit media parameter, missing ISO) require reading the first qmstart task for the real cause and dry-running fixes with qm showcmd <id>.
- Non-x86/legacy OS guests (Mac OS 9, PowerPC) are not qm guests; references/legacy-os-qemu-guests.md covers the QEMU recipe, host choice and installer-ISO sourcing.
- Section 8 covers redundant apt packages when Homebrew or Nix is also installed; references/host-service-to-container.md covers replacing a broken host-installed venv or distro service with a container.
- Out-of-band physical host access via IPMI/BMC is covered in references/bmc-out-of-band-access.md.

## Concepts
- Proxmox VE
- apt repository configuration
- apt-get indextargets
- ZFS
- IPMI/BMC out-of-band access
- qm VM start failures
- host service to container migration
- legacy OS QEMU guests

## Files
- `references/bmc-out-of-band-access.md`
- `references/host-service-to-container.md`
- `references/vm-start-failures.md`
- `references/legacy-os-qemu-guests.md`

_Importance: 4 · Confidence: 1_
