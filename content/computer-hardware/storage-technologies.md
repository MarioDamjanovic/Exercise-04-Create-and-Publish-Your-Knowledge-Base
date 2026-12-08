---
title: Storage Technologies
date: 2026-12-07
---
# Storage Technologies

Computer storage keeps programs and files when a system is powered off. Unlike RAM, persistent storage is non-volatile. Common personal-computer technologies include hard disk drives (HDDs) and solid-state drives (SSDs).

## HDDs and SSDs

A hard disk drive stores data magnetically on rotating platters and uses a moving read/write head. HDDs can provide large capacities at relatively low cost, but mechanical movement makes them slower at random access and more vulnerable to physical shock.

An SSD stores data in flash memory and has no moving mechanical parts. SSDs usually provide faster access, lower latency, and better resistance to ordinary movement. Modern drives use wear management and error correction to support normal workloads.

## Interfaces and form factors

- **SATA:** A common interface for 2.5-inch SSDs and HDDs.
- **M.2:** A compact card form factor. An M.2 drive may use SATA or NVMe.
- **NVMe:** A storage protocol commonly carried over PCI Express.

M.2 describes a physical form factor; it does not guarantee that a drive uses NVMe. Check motherboard and drive specifications before purchasing.

## Filesystems and reliability

A filesystem organizes data into files and directories. Windows commonly uses NTFS, while Linux distributions often use ext4. The choice affects permissions, compatibility, and available features.

A drive can fail without warning. Keep multiple copies of important data and ensure at least one backup is disconnected or otherwise protected from ransomware. RAID may improve availability in some configurations, but it is not a substitute for backups.

## Related topics

- [[memory-ram]] explains temporary memory.
- [[file-systems-and-storage-management]] explores how operating systems organize data.
- [[malware]] discusses ransomware risks.
- [[systematic-troubleshooting]] covers storage diagnostics.

## Further reading

[NVM Express specifications](https://nvmexpress.org/specifications/) and [Microsoft storage documentation](https://learn.microsoft.com/en-us/windows-server/storage/).
