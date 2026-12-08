---
title: IP Addressing and Subnetting
date: 2026-12-07
---
# IP Addressing and Subnetting

An IP address identifies an interface on an IP network so packets can be delivered to the correct destination. IPv4 uses 32-bit addresses, commonly written as four decimal octets. IPv6 uses 128-bit addresses and provides a much larger address space.

## IPv4 addresses and prefixes

An IPv4 address is often written with a prefix length, such as `192.168.1.25/24`. The `/24` indicates that the first 24 bits identify the network prefix. In a typical `/24` subnet, addresses from `192.168.1.0` through `192.168.1.255` belong to that subnet; the network and broadcast addresses are not normally assigned to hosts.

A subnet mask is another way to express the prefix. For example, `/24` corresponds to `255.255.255.0`.

## Private and public addressing

Common private IPv4 ranges are:

- `10.0.0.0/8`
- `172.16.0.0/12`
- `192.168.0.0/16`

Private addresses are used within local networks and are not globally routed across the public internet. Network address translation (NAT) is commonly used by routers to allow private-address devices to share a public IPv4 address.

## DHCP and static configuration

Dynamic Host Configuration Protocol (DHCP) automatically supplies configuration such as an IP address, subnet mask, gateway, and DNS server. Static configuration can be useful for infrastructure that needs a predictable address, but administrators must avoid duplicate assignments and document changes.

## IPv6

IPv6 addresses are written as groups of hexadecimal numbers separated by colons. IPv6 supports a vastly larger address space, and IPv4 and IPv6 can coexist during transition.

## Related topics

- [[networking-fundamentals]] explains gateways and network devices.
- [[osi-and-tcp-ip-models]] places IP in the protocol stack.
- [[routing-and-switching]] explains forwarding between networks.
- [[network-troubleshooting]] covers checking local IP configuration.

## Further reading

[RFC 1918: Private IPv4 Addressing](https://www.rfc-editor.org/rfc/rfc1918) and [RFC 8200: IPv6](https://www.rfc-editor.org/rfc/rfc8200).
