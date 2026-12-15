---
type: Fact
title: # Proxmox pve.local backup alternatives to rsync.net

source: hermes
session_id:
description: # Proxmox pve.local backup alternatives to rsync.net

source: hermes
session_id: local-e3c58968e24af2c1d649cceaa978f9c68714883ffbe0fb38e7e5ea832d1dd666
resource: hermes://session/local-e3c58968e24af2c
resource: agentmemory://memory/mem_mxehqn0y_ea8514440c27
tags: ["okf", "okf-hermes", "hermes", "/Volumes/projects/Software/Xtool Studio"]
timestamp: 2026-12-09T09:19:04.818Z
source: agentmemory
strength: 7
---
# Content

# Proxmox pve.local backup alternatives to rsync.net

source: hermes
session_id: local-e3c58968e24af2c1d649cceaa978f9c68714883ffbe0fb38e7e5ea832d1dd666
resource: hermes://session/local-e3c58968e24af2c1d649cceaa978f9c68714883ffbe0fb38e7e5ea832d1dd666

# Conversation

- **Session ID:** `local-e3c58968e24af2c1d649cceaa978f9c68714883ffbe0fb38e7e5ea832d1dd666`
- **Source:** local
- **Model:** kilo-auto/free
- **Started:** 2026-12-06T11:58:38Z
- **Messages:** 28
- **CWD:** `/Volumes/projects/Software/Xtool Studio`
- **Tokens:** 89532 in / 6983 out

---

### 👤 User — 2026-12-06T12:00:20Z

Looking to replace rsync.net for pve.local backup, what options are available? features, costs, url

### 🤖 Assistant — 2026-12-06T12:00:26Z

<details><summary>Reasoning</summary>

The user wants to replace rsync.net for pve.local backup. They want options with features, costs, and URLs. Let me search for backup providers suitable for Proxmox VE (pve.local) backups.

</details>

**Tool call: web_search**

```json
{
  "query": "rsync.net alternatives backup providers Proxmox VE"
}
```

**Tool call: web_search**

```json
{
  "query": "Proxmox backup offsite storage providers 2026 comparison"
}
```

### 🤖 Assistant — 2026-12-06T12:00:30Z

<details><summary>Reasoning</summary>

I have good search results. Let me compile a comprehensive answer based on the gathered info. I should present options with features, costs, and URLs. Let me also look at the first result more carefully - it had a detailed comparison table. Let me extract more from that page.

</details>

**Tool call: web_extract**

```json
{
  "urls": [
    "https://servercrate.net/best-proxmox-backup-storage/"
  ]
}
```

### 🤖 Assistant — 2026-12-06T12:00:41Z

<details><summary>Reasoning</summary>

The web_extract failed. I have enough info from the search results. Let me compile the answer. The user is on pve.local (Proxmox VE). They want to replace rsync.net for backup. Let me present a comprehensive comparison.

Let me organize the options:

1. **Hosted PBS providers** (best for PBS-native incremental/dedup):
   - proxmoxbackup.com - $6.95/TB, 1 TB min
   - remote-backups.com - €1.70/mo for 200GB prepaid, €8.50/TB
   - Tuxis - free tier for testing
   - Cloud-PBS - from €3.90/mo, multi-AZ, 7-day trial
   - NimbusBackup - air-gapped/tape
   - ServerCrate Proxmox offsite - LA, Bitcoin

2. **S3-compatible object storage** (via PBS or restic):
   - Backblaze B2 - $6.95/TB/mo, 3x free egress
   - Wasabi - $7.99/TB/mo (1 TB min), free egress up to stored volume

3. **SSH targets** (for vzdump/restic/borg):
   - Hetzner Storage Box - BX11 1TB, SFTP/rsync/Samba/WebDAV/Borg/restic
   - BorgBase - 10GB free, $30/yr for 250GB, $110/yr for 1TB, append-only
   - rsync.net (current) - $0.01/GB/mo, 200GB min

4. **Commercial backup software**:
   - Veeam, NAKIVO, Acronis, MSP360, Vinchin, Storware

Let me present this clearly.

</details>

## rsync.net Replacement Options for pve.local (Proxmox VE)

### Tier 1 — Hosted Proxmox Backup Server (PBS) — recommended for most

PBS-native incremental + dedup + client-side AES-256-GCM encryption. Zero infra overhead.

| Provider | Cost | Min | Location | URL |
|---|---|---|---|---|
| proxmoxbackup.com | $6.95/TB/mo | 1 TB | — | https://proxmoxbackup.com |
| remote-backups.com | €8.50/TB/mo; 200 GB prepaid €1.70/mo | 200 GB | DE | https://remote-backups.com |
| Tuxis | Free tier for testing/home | — | — | https://tuxis.nl |
| Cloud-PBS | from €3.90/mo, scalable datastore | — | multi-AZ | https://cloud-pbs.com |
| NimbusBackup | offline/tape | — | — | https://nimbus.rdem-systems.com |
| ServerCrate | pay in BTC | — | LA | https://servercrate.net |

### Tier 2 — S3-compatible object storage (via PBS 4.0 tech preview, restic, or Borg)

| Provider | Cost | Min | Egress | URL |
|---|---|---|---|---|
| Backblaze B2 | $6.95/TB/mo | — | 3x stored free | https://backblaze.com/b2 |
| Wasabi | $7.99/TB/mo | 1 TB | free up to stored volume (90-day min retention) | https://wasabi.com |

### Tier 3 — SSH targets (vzdump / restic / Borg)

| Provider | Cost | Min | Protocols | URL |
|---|---|---|---|---|
| Hetzner Storage Box | BX11 ~1 TB (check live price) | 1 TB | SFTP, rsync, Samba/CIFS, WebDAV, Borg, restic, rclone | https:/
