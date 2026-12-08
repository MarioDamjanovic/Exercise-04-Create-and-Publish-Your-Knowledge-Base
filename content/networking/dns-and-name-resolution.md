---
title: DNS and Name Resolution
date: 2026-12-07
---
# DNS and Name Resolution

The Domain Name System (DNS) translates human-readable domain names into information that computers use to locate services. Instead of memorizing an IP address, a person can enter a name such as `example.com`; a DNS resolver helps find the corresponding record.

## How a lookup works

A device usually sends a query to a configured recursive resolver. If the answer is not cached, the resolver can consult the DNS hierarchy: root servers, top-level domain servers, and authoritative name servers. The authoritative server provides the records for the domain.

Caching improves performance and reduces repeated queries. DNS records have a time to live (TTL), which controls how long a resolver may cache an answer.

## Common DNS record types

- **A:** Maps a name to an IPv4 address.
- **AAAA:** Maps a name to an IPv6 address.
- **CNAME:** Provides an alias to another domain name.
- **MX:** Identifies mail servers for a domain.
- **TXT:** Stores text data, often used for verification and email security policies.
- **NS:** Identifies authoritative name servers.

## Troubleshooting DNS

If a device can reach an IP address but cannot open a website by name, DNS may be involved. Check the configured resolver and compare name resolution with direct IP connectivity. On Windows, `nslookup` can query DNS; Linux systems commonly provide `dig` or `resolvectl`, depending on the distribution.

Not every website failure is DNS-related. Routing, firewalls, browser configuration, and the remote service may also be responsible.

## DNS security

DNS Security Extensions (DNSSEC) add data-origin authentication and integrity checks to DNS responses. Encrypted DNS transports, such as DNS over HTTPS or DNS over TLS, protect queries between a client and resolver from some forms of observation or modification.

## Related topics

- [[networking-fundamentals]] introduces IP and network services.
- [[ip-addressing-and-subnetting]] explains the addresses returned by DNS.
- [[network-security]] covers protection of network services.
- [[network-troubleshooting]] includes name-resolution checks.

## Further reading

[ICANN DNS resources](https://www.icann.org/resources/pages/dns-2012-02-25-en) and [RFC 1034](https://www.rfc-editor.org/rfc/rfc1034).
