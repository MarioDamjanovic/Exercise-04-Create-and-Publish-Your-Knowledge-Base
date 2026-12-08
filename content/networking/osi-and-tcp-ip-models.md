---
title: OSI and TCP/IP Models
date: 2026-12-07
---
# OSI and TCP/IP Models

Network models organize communication into layers. Each layer has responsibilities and interacts with the layers above and below it. This separation makes complex systems easier to design, troubleshoot, and understand.

## The seven-layer OSI model

1. **Physical:** Signals, cables, radio, and connectors.
2. **Data Link:** Local-link frames and hardware addressing.
3. **Network:** Logical addressing and routing, including IP.
4. **Transport:** End-to-end transport, such as TCP and UDP.
5. **Session:** Dialog management between applications.
6. **Presentation:** Data representation, encoding, and transformation.
7. **Application:** Network services used by applications.

The OSI model is a learning and troubleshooting framework. Real protocols do not always map perfectly to one layer.

## The TCP/IP model

The TCP/IP model is commonly represented with four layers: link, internet, transport, and application. Ethernet and Wi-Fi operate at the link layer; IP operates at the internet layer; TCP and UDP operate at the transport layer; and HTTP, DNS, and SMTP operate at the application layer.

## Encapsulation

As data moves down a protocol stack, each layer adds information needed for delivery. An application message may become a transport segment, an IP packet, and then a link-layer frame. At the receiving device, the process is reversed.

## Troubleshooting with layers

If a device has no link light or Wi-Fi association, investigate the physical or link layer first. If local connectivity works but remote networks are unreachable, inspect IP addressing and routing. If IP connectivity works but a website name fails to resolve, investigate DNS.

## Related topics

- [[networking-fundamentals]] introduces network devices and protocols.
- [[ip-addressing-and-subnetting]] covers the internet layer.
- [[dns-and-name-resolution]] explores an application-layer service.
- [[network-troubleshooting]] applies a layered diagnostic process.

## Further reading

[IETF standards](https://www.ietf.org/standards/) and [RFC 1122](https://www.rfc-editor.org/rfc/rfc1122).
