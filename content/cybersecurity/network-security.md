---
title: Network Security
date: 2026-12-07
---
# Network Security

Network security is the practice of protecting computer networks, connected devices, and data from unauthorized access, misuse, disruption, or modification. People and organizations depend on networks to communicate, store information, and access services, so a weakness can affect confidentiality, integrity, and availability.

## Common network threats

- **Man-in-the-middle attacks:** An attacker positions themselves between communicating parties and may observe or alter traffic.
- **Denial-of-service attacks:** An attacker overwhelms a service or network so legitimate users cannot access it.
- **Unauthorized access:** Someone gains access to network resources without approval.
- **Malware propagation:** Malicious software spreads between devices or uses network services to reach additional systems.

## Network protection methods

### Firewalls and encryption

A firewall monitors network traffic and applies rules that allow or block communications. Rules should be based on the services and users that genuinely need access. Encryption protects information by making it unreadable to parties who do not possess the required keys.

Additional protections include secure Wi-Fi settings, strong administrator credentials, timely firmware updates, network segmentation, and monitoring. No single control is sufficient by itself.

## Defense in depth

Network security works best when multiple safeguards reinforce one another. A firewall may restrict incoming connections, endpoint protection may detect malicious files, and multi-factor authentication may reduce the risk of stolen passwords.

## Related topics

Network security connects to [[malware]], [[ethical-hacking]], [[password-security]], and [[social-engineering]]. [[networking/networking-fundamentals|Networking Fundamentals]] explains the protocols and devices these controls protect, while [[threat-modeling]] helps identify which protections are needed.

## Further reading

[CISA Secure Our World](https://www.cisa.gov/secure-our-world) and [NIST firewall guidance](https://csrc.nist.gov/pubs/sp/800/41/r1/final).

## Network security diagram

![Diagram of a computer network protected by a firewall.](../assets/network-security-diagram.png)
