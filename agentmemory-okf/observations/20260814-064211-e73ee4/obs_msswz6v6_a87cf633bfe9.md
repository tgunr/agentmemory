---
type: Observation
title: Samba mount access skill: SSH backend writes blocked by macOS TCC
description: Skill samba-mount-access v1.0.0 documents the three macOS mounts and the SSH-to-server workaround for writes
resource: agentmemory://observation/obs_msswz6v6_a87cf633bfe9
tags: ["samba mount", "macOS TCC sandbox", "SSH backend filesystem writes", "rsync over ssh", "SMB protocol quirks (resource fork, ._ files, EISDIR on symlink)", "SwiftPM build path workaround", "EACCES vs EPERM error diagnosis", "observation"]
timestamp: 2026-08-14T12:19:18.013579+00:00
source: agentmemory
session_id: 20260814_064211_e73ee4
importance: 7
confidence: 1
---
# Summary

A skill lookup documented why the agent's SSH backend gets "Operation not permitted" when writing to macOS Samba mounts (/Volumes/projects, /Volumes/davec), attributing it to TCC rather than share permissions. It recommends bypassing Samba entirely by ssh-ing to the share's backing host (e.g. pve.local) and mutating the native filesystem, or rsyncing authored files over ssh, with a mapping command to read smb.conf share paths. This matters because it supplies a reliable, faster workaround for project writes that otherwise fail or hang on the mount.

## Facts
- Three distinct mounts: /Volumes/work is a LOCAL 4TB SSD (not Samba, fast, fully writable, use for local builds); /Volumes/davec is a SEPARATE Samba mount (user's home share); /Volumes/projects is a SEPARATE Samba mount (not the same share as /Volumes/davec) and is where projects live at /Volumes/projects/<PROJECT_NAME>.
- The agent's SSH terminal backend cannot write to Samba mounts, nor to /Volumes/Work (a LOCAL APFS volume), so the block is NOT volume-type-specific. Observed failures: "mkdir: /Volumes/projects/GridFinity: Operation not permitted" and "mv: /bin/cp /Users/.../GridFinity /Volumes/projects/GridFinity: terminated with 1".
- Cause is macOS TCC sandbox denying the backend process, not a share permission problem. Backend reads of /Volumes/* work fine; only writes are blocked. A genuine share-perm denial shows "Permission denied" (EACCES), which differs from "Operation not permitted" (EPERM / TCC).
- Preferred fix when the Samba share is also reachable via SSH: do not push writes through Samba; ssh to the server and operate on the native filesystem (e.g. ssh pve.local 'rm -rf /home/davec/.openclaw'), mapped from the smb.conf share definition via ssh pve.local 'grep -A1 ""["" /etc/samba/smb.conf' (e.g. [davec] path = /home/davec). This was user-verified on 2026-08-13 and is much faster/more reliable than a GUI osascript workaround (a 399 MB delete hung 180 s with "Directory not empty"/"Not a directory" over the mount, completed in seconds via ssh pve.local).
- For pushing an edited file (e.g. an OpenSCAD .scad edited in /tmp), use rsync -e ssh instead of cp/mv onto the mount: SSHOPTS="-o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null"; rsync -e "ssh $SSHOPTS" -av /tmp/foo.scad pve.local:/home/projects/<path>/foo.scad. The change is then visible at /Volumes/projects/<path>/foo.scad and the Mac-side toolchain (e.g. /opt/homebrew/bin/openscad) can read/compile it from the mount.
- SwiftPM builds on /Volumes/davec need --build-path /tmp to dodge a rename-File-exists Samba bug.
- Skill tags: samba, mount, macos, filesystem, tcc, ssh-backend, volumes; related skills: macos-computer-use, project-workspace-setup.

## Concepts
- samba mount
- macOS TCC sandbox
- SSH backend filesystem writes
- rsync over ssh
- SMB protocol quirks (resource fork, ._ files, EISDIR on symlink)
- SwiftPM build path workaround
- EACCES vs EPERM error diagnosis

## Files
- `/Volumes/work`
- `/Volumes/davec`
- `/Volumes/projects`
- `/etc/samba/smb.conf`

_Importance: 7 · Confidence: 1_
