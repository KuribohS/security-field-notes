---
tags:
  - fundamentals
  - concepts
---

# The CIA Triad and Beyond

<span class="lvl lvl-1">BASICS</span> · ~8 min read

Ask ten people what "secure" means and you'll get ten answers. The security field settled on a simple
model decades ago, and it still holds up: **Confidentiality, Integrity, Availability**.

## The three properties

**Confidentiality**
:   Only the people (and systems) who should see information can see it.
    *Broken by:* data leaks, stolen credentials, misconfigured cloud storage, shoulder surfing.
    *Protected by:* access control, encryption, data classification, least privilege.

**Integrity**
:   Information and systems are not changed in unauthorized or undetected ways.
    *Broken by:* tampering, malware modifying files, a manipulated bank transfer, a poisoned software update.
    *Protected by:* hashing and signatures, change management, write-once logs, code signing.

**Availability**
:   Systems and data are there when they're needed.
    *Broken by:* ransomware, DDoS, a failed backup, a single expired certificate.
    *Protected by:* redundancy, backups (tested ones!), capacity planning, incident response.

!!! tip "Availability is a security property"
    People new to security often treat outages as "an IT problem". But ransomware is, at its core, an
    attack on availability — and for many organizations it's the attack that actually hurts. A hospital
    that can't open patient records has a security incident, even if no data left the building.

## The properties pull against each other

This is the part that makes security a discipline instead of a checklist:

- Encrypt everything and lose the key → perfect confidentiality, zero availability.
- Require four approvals for every change → great integrity, slow recovery during an incident.
- Make everything accessible from everywhere → great availability, bad confidentiality.

Good security work is mostly **deciding which property matters most for this system** and accepting
trade-offs on the others — deliberately, not by accident.

## Beyond CIA

Over time, people added properties the triad doesn't cover well:

| Property | Question it answers | Example |
|---|---|---|
| **Authenticity** | Is this really who/what it claims to be? | Signed emails, certificate validation |
| **Non-repudiation** | Can someone deny they did this? | Audit logs, digital signatures |
| **Accountability** | Can we trace an action to a person? | Named accounts instead of shared admin |
| **Privacy** | Is personal data used only as intended? | GDPR purpose limitation, data minimization |

## Try it yourself

Pick a system you know (your email account, a webshop, your company's HR tool) and answer:

1. Which of C, I or A would hurt most if it failed?
2. What's the most realistic way it could fail?
3. What's one control that already protects it — and one that's missing?

That's already the beginning of [threat modeling](threat-modeling.md).
