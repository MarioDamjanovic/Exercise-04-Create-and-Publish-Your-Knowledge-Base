---
title: Threat Modeling
date: 2026-12-07
---
# Threat Modeling

Threat modeling is a structured way to identify what needs protection, how it could be attacked, and which safeguards would reduce risk. It helps teams make security decisions early instead of waiting until a product or system is deployed.

## Start with the system

Define the system's purpose and boundaries. Identify important assets such as personal information, credentials, business records, devices, and services. Then map users, administrators, external services, network connections, and trust boundaries.

A data-flow diagram can show where information enters, how it moves, where it is stored, and which components process it. This helps reveal places where an attacker might cross a trust boundary.

## Identify threats and weaknesses

Teams can use structured approaches such as STRIDE to consider spoofing, tampering, repudiation, information disclosure, denial of service, and elevation of privilege. The framework is a brainstorming aid, not a guarantee that every threat has been found.

Assess likelihood and impact using the organization's context. A threat involving sensitive customer data may deserve more attention than an issue affecting a noncritical test environment.

## Select and validate mitigations

Possible mitigations include strong authentication, least-privilege access, encryption, input validation, secure defaults, network segmentation, monitoring, and reliable backups. Choose controls that address the actual threat and verify that they work through testing and review.

Threat models should be updated when architecture, dependencies, data, or business requirements change.

## Related topics

- [[network-security]] explains network-level safeguards.
- [[password-security]] covers identity and authentication.
- [[secure-coding-principles]] describes application-level defenses.
- [[incident-response]] explains what to do when preventive controls fail.

## Further reading

[Microsoft threat modeling guidance](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool) and [OWASP Threat Modeling](https://owasp.org/www-community/Threat_Modeling).
