---
title: Process Management
date: 2026-12-07
---
# Process Management

A process is a running instance of a program. The operating system creates processes, assigns resources, schedules processor time, and manages how processes communicate and terminate. Process management is central to multitasking.

## Processes and threads

A process normally has its own virtual address space and operating-system resources. A thread is an execution path within a process. Threads in the same process share much of the process's memory, which makes communication efficient but also means a faulty thread can affect the whole application.

Applications may create multiple processes or threads to handle separate tasks. The operating-system scheduler decides which runnable thread receives CPU time. On a multicore processor, separate threads may execute simultaneously.

## States and scheduling

A process may be running, ready to run, waiting for an event, or terminated. A process waiting for disk input does not need to occupy a CPU core continuously. The scheduler selects work according to policies designed to balance responsiveness, fairness, and throughput.

## Monitoring processes

Windows Task Manager and Resource Monitor show running processes and resource use. PowerShell provides Get-Process. On Linux, tools such as ps, top, and htop provide process information. Identify a process before ending it because terminating a critical system process can cause data loss or instability.

## Performance diagnosis

High CPU use may indicate a demanding task, software loop, or unwanted activity. High memory use may cause paging. Disk saturation can make a responsive system feel slow. Compare resource usage over time rather than relying on a single snapshot.

## Related topics

- [[cpu-and-processor-architecture]] explains the hardware that executes threads.
- [[memory-ram]] covers memory capacity.
- [[windows-and-linux]] compares common operating systems.
- [[systematic-troubleshooting]] provides a diagnostic process.

## Further reading

[Microsoft process and thread documentation](https://learn.microsoft.com/en-us/windows/win32/procthread/about-processes-and-threads) and [Linux man-pages](https://man7.org/linux/man-pages/).
