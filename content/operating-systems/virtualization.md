---
title: Virtualization
date: 2026-12-07
---
# Virtualization

Virtualization uses software to create virtual versions of computing resources. A virtual machine (VM) behaves like a separate computer, with virtual CPU, memory, storage, and network devices. Multiple VMs can share one physical host while remaining logically isolated.

## Hypervisors

A hypervisor creates and manages virtual machines. Type 1 hypervisors run directly on host hardware and are common in data centers. Type 2 hypervisors run as applications on a conventional host operating system and are common for desktop labs and development.

Each VM runs a guest operating system. The hypervisor allocates resources and mediates access to physical devices.

## Benefits and trade-offs

Virtualization supports server consolidation, testing, development, training, and recovery planning. A student can create a Linux lab on a Windows computer without replacing the host operating system.

Virtualization also adds overhead and complexity. VMs compete for host CPU, memory, and storage. Poor resource allocation can reduce performance. A VM is not automatically safe from every attack: vulnerabilities, misconfiguration, shared folders, and network connections can create paths between environments.

## Snapshots and backups

A snapshot records a VM's state at a point in time and can help reverse a test change. It should not be treated as a complete backup. Important virtual machines still need independent backups of their disks and configuration.

## Related topics

- [[windows-and-linux]] introduces common guest and host operating systems.
- [[process-management]] explains resource scheduling.
- [[networking-fundamentals]] covers virtual network adapters.
- [[network-security]] discusses segmentation and access controls.

## Further reading

[Microsoft Hyper-V documentation](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/) and [NIST cloud computing definition](https://csrc.nist.gov/pubs/sp/800/145/final).
