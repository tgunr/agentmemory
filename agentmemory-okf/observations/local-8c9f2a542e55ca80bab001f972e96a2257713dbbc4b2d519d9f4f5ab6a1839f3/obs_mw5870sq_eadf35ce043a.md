---
type: CommandRun
title: Remote ZFS snapshot inventory via chained SSH
description: SSH through root@10.1.2.1 to syncoid.polymicro.net using key /root/.ssh/id_rsa.pve.root
resource: agentmemory://observation/obs_mw5870sq_eadf35ce043a
tags: ["ZFS snapshots", "SSH bastion host / jump host", "autosnap", "syncoid", "ZFS dataset administration", "commandrun"]
timestamp: 2026-11-06T17:05:40.292826+00:00
source: agentmemory
session_id: local-8c9f2a542e55ca80bab001f972e96a2257713dbbc4b2d519d9f4f5ab6a1839f3
importance: 4
confidence: 1
---
# Summary

A chained SSH command audited ZFS snapshots on syncoid.polymicro.net via bastion host 10.1.2.1. The data1/home dataset dominates with 2039 snapshots, almost all autosnap_ from 2022, while other datasets show recent autosnap_ and syncoid activity in November 2026. data1/home appears stagnant since August 2022 and data1/home/davec has no snapshots at all.

## Facts
- Command listed ZFS snapshots across datasets: data1/data (6), data1/home (2039), data1/repository (4), data1/sources (6)
- Snapshot prefix families: 1927 autosnap_, 8 snap_, 6 tm_, 4 syncoid_pve_, 3 syncoid_offsite_pve_, plus zrep_, update-grub, and many pre_ package hooks
- Snapshot creation years: 1 (2019), 3 (2020), 118 (2021), 1919 (2022), 14 (2026)
- Newest snapshots for data1/data, data1/sources, and data1/repository are from Nov 5-6, 2026
- data1/home newest snapshots date from Aug 13-14, 2022; data1/home/davec returned no snapshots

## Concepts
- ZFS snapshots
- SSH bastion host / jump host
- autosnap
- syncoid
- ZFS dataset administration

## Files
- `/root/.ssh/id_rsa.pve.root`

_Importance: 4 · Confidence: 1_
