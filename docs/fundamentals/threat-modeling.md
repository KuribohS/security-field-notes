---
tags:
  - fundamentals
  - threat modeling
  - STRIDE
---

# Threat Modeling 101

<span class="lvl lvl-1">BASICS</span> · ~10 min read

Threat modeling sounds like something that needs a workshop, a consultant and a whiteboard full of
arrows. It doesn't. At its core it's four questions:[^1]

1. **What are we working on?**
2. **What can go wrong?**
3. **What are we going to do about it?**
4. **Did we do a good job?**

Everything else — STRIDE, attack trees, data flow diagrams — is a technique for answering one of those questions.

## 1. What are we working on?

Draw it. A data flow diagram (DFD) with four elements is enough:

```mermaid
flowchart LR
    U([User]) -->|login, HTTPS| W[Web App]
    W -->|SQL| D[(Database)]
    W -->|API call| P([Payment Provider])
    subgraph Trust boundary: our cloud
        W
        D
    end
```

- **External entities** (users, third parties) — things you don't control
- **Processes** (your app, a service)
- **Data stores** (databases, buckets, file shares)
- **Data flows** — and especially where they cross a **trust boundary**

!!! note "Trust boundaries are where the bugs live"
    Most interesting threats sit on the arrows that cross a boundary: user → app, app → third party,
    internal network → internet. Start there.

## 2. What can go wrong? — STRIDE

STRIDE is a mnemonic that maps neatly onto the security properties from the [CIA article](cia-triad.md):

| Threat | Violates | Example question |
|---|---|---|
| **S**poofing | Authenticity | Can someone pretend to be a user or a service? |
| **T**ampering | Integrity | Can data be modified in transit or at rest? |
| **R**epudiation | Non-repudiation | Can someone deny an action because we don't log it? |
| **I**nformation disclosure | Confidentiality | Can data leak through errors, logs, backups? |
| **D**enial of service | Availability | Can someone exhaust resources or lock accounts? |
| **E**levation of privilege | Authorization | Can a normal user become an admin? |

Walk each element and each boundary-crossing flow through the six letters. You'll be surprised how
much you find in 30 minutes.

## 3. What are we going to do about it?

For each threat, you have four options:

- **Mitigate** — add a control (MFA, input validation, rate limiting)
- **Eliminate** — remove the feature or data entirely (often the best and most overlooked option)
- **Transfer** — make it someone else's problem (insurance, a managed provider — with contracts)
- **Accept** — consciously, documented, with an owner and a review date

## 4. Did we do a good job?

Revisit the model when the system changes. A threat model that's never updated is a historical document.

## Takeaways

- Threat modeling is a habit, not an event.
- A rough model done today beats a perfect model never done.
- The goal isn't a document — it's a better design and a shared understanding of risk.

[^1]: These four questions come from Adam Shostack's *Threat Modeling: Designing for Security* and the
    [Threat Modeling Manifesto](https://www.threatmodelingmanifesto.org/).
