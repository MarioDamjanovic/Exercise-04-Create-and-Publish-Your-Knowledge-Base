---
title: Networking Fundamentals
date: 2026-12-07
---
# Networking Fundamentals

A computer network connects devices so they can exchange information and share resources. Networks can be small, such as a home Wi-Fi network, or large, such as the global internet.

## Network types and topologies

A local area network (LAN) connects devices within a limited area, such as a home, school, or office. A wide area network (WAN) connects networks over larger distances. The internet is a global network of interconnected networks.

A topology describes how devices and links are arranged. Modern Ethernet LANs commonly use a star-like layout, with devices connecting to a central switch or wireless access point.

## Addressing and communication

Devices use addresses to identify communication endpoints. IPv4 addresses are 32 bits, while IPv6 addresses are 128 bits. A subnet prefix identifies which portion of an address represents the network. A default gateway forwards traffic to destinations outside the local subnet.

Routers connect IP networks, while switches forward local Ethernet frames based on MAC addresses. Ethernet and Wi-Fi provide common ways for devices to connect to a LAN.

## Protocols

Protocols define how devices communicate. IP handles addressing and routing. TCP provides reliable, ordered delivery between applications; UDP provides a simpler datagram service. DNS translates domain names into records used to locate services.

## Security and troubleshooting

Use strong Wi-Fi encryption, change default device credentials, keep router firmware current, and separate guest devices when possible. When connectivity fails, check physical links, wireless association, IP configuration, gateway reachability, and DNS resolution.

## Related topics

- [[osi-and-tcp-ip-models]] explains layered communication.
- [[ip-addressing-and-subnetting]] covers addresses and subnet boundaries.
- [[dns-and-name-resolution]] explains domain lookups.
- [[routing-and-switching]] describes how traffic moves.
- [[network-troubleshooting]] applies these concepts to faults.

## Further reading

[Cisco networking overview](https://www.cisco.com/site/us/en/learn/topics/networking/what-is-computer-networking.html) and the [IETF RFC index](https://www.rfc-editor.org/).
