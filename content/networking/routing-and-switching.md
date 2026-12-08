---
title: Routing and Switching
date: 2026-12-07
---
# Routing and Switching

Switches and routers move data through networks, but they make forwarding decisions using different information. A network switch commonly forwards Ethernet frames within a local network, while a router forwards IP packets between networks.

## Ethernet switching

A Layer 2 switch learns source MAC addresses and associates them with physical ports in a MAC address table. When a frame arrives, the switch checks the destination MAC address and forwards the frame through the appropriate port. If the destination is unknown, it may flood the frame within the relevant VLAN.

Virtual LANs (VLANs) logically separate devices into different Layer 2 broadcast domains. VLANs can improve organization and reduce unnecessary broadcast traffic, but they must be configured carefully to prevent unintended access between segments.

## IP routing

A router examines the destination IP address and consults its routing table. It selects a next hop or outgoing interface based on the most specific matching route, known as longest-prefix matching. A default route provides a path for destinations not covered by more specific entries.

Routes may be configured manually or learned through routing protocols. Dynamic routing protocols help routers exchange reachability information as network conditions change.

## Home and enterprise networks

A home gateway often combines router, firewall, switch, and wireless access point functions in one device. Enterprise networks usually separate these roles across dedicated equipment and use VLANs, access-control lists, monitoring, and redundancy.

## Troubleshooting

Check link status and VLAN membership when local devices cannot communicate. If local communication works but remote networks are unreachable, inspect the host's default gateway and the router's route table.

## Related topics

- [[networking-fundamentals]] introduces switches, routers, and gateways.
- [[ip-addressing-and-subnetting]] explains prefixes used by routing tables.
- [[osi-and-tcp-ip-models]] describes Layer 2 and Layer 3.
- [[network-security]] covers segmentation and filtering.

## Further reading

[Cisco networking learning resources](https://www.cisco.com/site/us/en/learn/topics/networking.html) and [IETF standards](https://www.ietf.org/standards/).
