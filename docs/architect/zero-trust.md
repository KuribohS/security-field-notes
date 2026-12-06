---
tags:
  - architect
  - zero trust
  - identity
---

# Zero Trust Without the Marketing

<span class="lvl lvl-2">INTERMEDIATE</span> · ~12 min read

"Zero Trust" has been stretched by vendors until it means "whatever we sell". Strip the marketing away
and what's left is a simple, useful idea:

> **Network location is not a reason to trust anything.** Every access request is evaluated on its own merits —
> who is asking, from what device, for what resource, under what conditions.

## The old model and why it broke

The classic model was a castle: a hard perimeter (firewall, VPN) and a soft, trusted inside. Once you're
in, you can reach most things. That model broke because:

- users work from everywhere, and the "inside" now includes home networks and cafés,
- applications moved to SaaS and cloud — outside the castle,
- attackers who phish one user land *inside* the castle with that user's trust.

## The core principles

Based on NIST SP 800-207, reduced to what matters in practice:

1. **Verify explicitly.** Authenticate and authorize every request using all available signals: identity,
   device health, location, behavior, data sensitivity.
2. **Least privilege.** Just enough access, ideally just in time. Standing admin rights are a liability.
3. **Assume breach.** Design as if an attacker is already inside. Segment, log, and limit blast radius.

## The building blocks

```mermaid
flowchart LR
    U[User + Device] -->|request| PEP[Policy Enforcement Point]
    PEP <-->|decision| PDP[Policy Decision Point]
    PDP --- IdP[(Identity)]
    PDP --- DEV[(Device posture)]
    PDP --- TI[(Risk signals)]
    PEP -->|allowed| R[Resource]
```

| Building block | What it means in practice | Typical implementation |
|---|---|---|
| Strong identity | Phishing-resistant MFA, no shared accounts | Entra ID / Okta + FIDO2 |
| Device trust | Only managed, compliant devices reach sensitive data | Intune / MDM compliance |
| Policy engine | Context-aware access decisions | Conditional Access policies |
| Segmentation | Workloads can only talk to what they need | Micro-segmentation, ZTNA instead of flat VPN |
| Visibility | Every decision is logged and reviewed | SIEM, sign-in logs, XDR |

## Where to start (and where not to)

!!! tip "Start with identity, not the network"
    The highest return for most organizations is: phishing-resistant MFA for admins → MFA for everyone →
    device compliance for sensitive apps → removing standing admin rights. All of that happens before you
    touch a single network segment.

**Don't** start with:

- buying a "Zero Trust platform" before you know what you want to enforce,
- micro-segmentation of everything — start with your crown jewels,
- policies that only work for the happy path. Plan break-glass accounts and test them.

## Zero Trust is a direction, not a destination

No organization "has" Zero Trust. You move toward it, one access path at a time. A useful maturity question
for each critical application is simply:

> *If an attacker owns a random employee laptop on our network today, can they reach this?*

If the answer is "yes, because they're on the network" — that's your next project.

## Further reading

- [NIST SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final)
- [CISA Zero Trust Maturity Model](https://www.cisa.gov/zero-trust-maturity-model)
