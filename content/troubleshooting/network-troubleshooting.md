---
title: Network Troubleshooting
date: 2026-12-07
---
# Network Troubleshooting

Network troubleshooting identifies why a device or service cannot communicate as expected. A layered process helps separate local connection problems from addressing, routing, DNS, firewall, or remote-service issues.

## Step 1: Check the local connection

For wired connections, verify that the cable is seated and link indicators are active. For Wi-Fi, confirm the correct network is selected and that the device is associated with the access point. Check whether other devices have the same problem; this helps determine whether the fault is local or shared.

## Step 2: Inspect IP configuration

Confirm that the device has a valid IP address, subnet prefix or mask, default gateway, and DNS server. On Windows, use `ipconfig /all`. On Linux, use `ip address` and `ip route`. An unexpected self-assigned address may indicate a DHCP problem.

## Step 3: Test in layers

- Test the local TCP/IP stack with a loopback address.
- Test the local gateway to check local network reachability.
- Test a known remote IP address to investigate routing.
- Resolve a domain name to check DNS.
- Test the application or service itself.

A failed ping is not conclusive because firewalls may block ICMP. Use multiple tests and interpret each result in context.

## Step 4: Review configuration and security

Check VPN clients, proxy settings, firewall rules, DNS filters, and network adapters. A VPN or virtual adapter can change routing and DNS behavior. Do not disable security controls permanently; isolate a suspected cause with a controlled, reversible test.

## Related topics

- [[networking-fundamentals]] introduces the devices and services involved.
- [[ip-addressing-and-subnetting]] explains IP configuration.
- [[dns-and-name-resolution]] covers name lookup.
- [[routing-and-switching]] explains traffic forwarding.
- [[systematic-troubleshooting]] provides the general diagnostic workflow.

## Further reading

[Microsoft networking troubleshooting](https://learn.microsoft.com/en-us/troubleshoot/windows-client/networking/) and [Cisco Support](https://www.cisco.com/c/en/us/support/index.html).
