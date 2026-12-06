---
tags:
  - analyst
  - SOC
  - triage
  - KQL
---

# Alert Triage Methodology

<span class="lvl lvl-1">BASICS</span> · ~10 min read

An alert is a question, not an answer. The detection says *"something here matched a pattern"* — your
job is to find out whether that something matters. Good triage is fast, consistent and documented.

## The five questions

For every alert, work through these in order. Most alerts get resolved by question 3.

```mermaid
flowchart TD
    A[Alert fires] --> Q1{1. What exactly<br/>triggered?}
    Q1 --> Q2{2. Who / what<br/>is involved?}
    Q2 --> Q3{3. Is this expected<br/>for this entity?}
    Q3 -->|Yes, explainable| FP[Close as benign / FP<br/>+ tuning note]
    Q3 -->|No / unsure| Q4{4. What happened<br/>before and after?}
    Q4 --> Q5{5. What's the<br/>blast radius?}
    Q5 --> E[Escalate / contain]
```

### 1. What exactly triggered?

Read the detection logic, not just the title. "Suspicious PowerShell" can mean twenty different things.
Know which field matched which condition.

### 2. Who and what is involved?

Identify the **entities**: user, device, IP, file hash, process, mailbox, cloud resource.
For each: Is it a privileged account? A server or a laptop? A known admin jump host?

### 3. Is this expected for this entity?

This is the core of triage. Context beats indicators:

- Does this user normally do this? (An admin running `whoami /all` is Tuesday. HR doing it is not.)
- Is there a change ticket, a deployment, a pentest?
- Has this exact alert fired for this entity before — and how was it closed?

### 4. What happened before and after?

Zoom out ±30 minutes, then ±24 hours. Look at the parent process, the logon session, the network
connections. One example in Microsoft Defender advanced hunting:

```kql
// Everything a suspicious process and its children did around the alert time
let suspectDevice = "LAPTOP-0123";
let alertTime = datetime(2026-12-01T09:14:00Z);
DeviceProcessEvents
| where DeviceName == suspectDevice
| where Timestamp between ((alertTime - 30m) .. (alertTime + 30m))
| project Timestamp, AccountName, InitiatingProcessFileName,
          FileName, ProcessCommandLine
| order by Timestamp asc
```

### 5. What's the blast radius?

If this is real: which other users, devices or data could be affected? Same hash elsewhere? Same
sender to other mailboxes? Same IP signing in to other accounts?

## Classify and document

Every alert ends with a verdict and a reason:

| Verdict | Meaning | Required follow-up |
|---|---|---|
| **True positive** | Malicious or policy-violating activity | Incident handling |
| **Benign true positive** | Detection worked, activity is legitimate | Consider exclusion / tuning |
| **False positive** | Detection logic matched wrongly | Tuning ticket for engineering |
| **Undetermined** | Not enough data to decide | Note what's missing → logging gap |

!!! warning "Undetermined is a valid verdict"
    Don't force a verdict. "We couldn't tell because process command lines aren't logged on servers" is
    one of the most valuable findings a SOC can produce — it's a direct input for the
    [Engineer track](../engineer/index.md).

## A minimal triage note

```text
Alert:     <name / ID>
Entities:  user=…, device=…, ip=…
Trigger:   <which condition matched>
Context:   <expected? ticket? history?>
Timeline:  <key events, timestamps in UTC>
Verdict:   TP | BTP | FP | Undetermined
Reason:    <one or two sentences>
Next:      <escalated to … / tuning ticket … / none>
```

Short, consistent notes beat long, creative ones. The next analyst should be able to read it in 30 seconds.
