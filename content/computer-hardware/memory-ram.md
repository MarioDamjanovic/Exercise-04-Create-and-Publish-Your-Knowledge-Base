---
title: Memory (RAM)
date: 2026-12-07
---
# Memory (RAM)

Random access memory (RAM) is temporary working memory used by the operating system and running applications. It stores data that the CPU needs to access quickly. RAM is volatile, meaning its contents are normally lost when power is removed.

## Capacity, speed, and channels

RAM capacity is measured in gigabytes. More capacity allows a system to keep more applications and larger datasets active without relying as heavily on slower storage. When available memory becomes limited, the operating system may move less-active memory pages to a storage-backed paging area.

Memory speed is commonly expressed as a transfer rate in MT/s. Timings also influence latency. Actual performance depends on the processor's memory controller, motherboard support, module configuration, and workload.

Many desktop platforms support multiple memory channels. Installing compatible modules in the recommended slots can increase memory bandwidth. The motherboard manual identifies the preferred slots.

## DDR generations and compatibility

DDR4 and DDR5 are different standards and are not physically or electrically interchangeable. A motherboard supports a particular generation. Check the board's documentation when troubleshooting compatibility issues.

A computer may boot at a conservative default speed even when modules advertise a faster profile. Enabling XMP or EXPO can apply a tested memory profile, but stability should be verified after changing firmware settings.

## Diagnosing memory problems

Unstable or insufficient memory can cause crashes, freezes, failed boots, and unexpected restarts. Check that modules are fully seated, use the correct slots, and test at default settings before assuming a module is defective.

## Related topics

- [[cpu-and-processor-architecture]] explains CPU cache.
- [[motherboards-and-chipsets]] describes memory slots.
- [[storage-technologies]] compares RAM with persistent storage.
- [[systematic-troubleshooting]] outlines diagnostic steps.

## Further reading

[JEDEC](https://www.jedec.org/) publishes memory standards.
