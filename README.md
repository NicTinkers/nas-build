# nas-build
DIY NAS Build: Hardware, setup notes, configs and lessons learned
# NAS Build

DIY network-attached storage for backups, media and file sharing at home.

![photo](photos/finished.jpg)

## Goals
- Centralized storage for [backups / media / projects]
- Redundancy so one failed drive doesn't lose data
- Learn [RAID/ZFS, networking, Linux administration]

## Hardware
| Part | Model | Cost | Notes |
|------|-------|------|-------|
| Case | | | |
| Motherboard / SBC | | | |
| Drives | | | |
| RAM | | | |
| PSU | | | |

## Software
- OS: [TrueNAS / OpenMediaVault / Unraid / Ubuntu + Samba]
- Storage layout: [RAID1 / RAID5 / ZFS mirror]
- Services: [SMB shares, backups, Docker apps]

## Network
- Hostname: `nas`
- Static IP via DHCP reservation (keep real IPs out if you prefer)

## Setup Steps
Summary here. Full detail in `docs/setup-steps.md`.

## Backups
How data on the NAS is backed up (a NAS is not a backup by itself).

## Problems & Fixes
- Issue: ... Fix: ...

## What I Learned

## Next Steps
- [ ] Add UPS
- [ ] Set up off-site backup
