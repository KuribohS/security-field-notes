---
tags:
  - engineer
  - detection engineering
  - Sigma
  - CI/CD
---

# Detection as Code

<span class="lvl lvl-2">INTERMEDIATE</span> · ~12 min read

Most SOCs start with detections clicked together in a SIEM UI. That works until you have fifty of them,
nobody knows who changed what, and a "small tweak" silently breaks your best rule. Detection as Code
applies normal software practices to detections: **version control, review, testing, automated deployment.**

## Why bother?

| Problem in the UI world | Detection-as-code answer |
|---|---|
| "Who changed this rule and why?" | Git history + pull request discussion |
| Rule broke after a tweak | Tests run before merge |
| Same logic rebuilt for each tool | One source format (e.g. Sigma) → converted per backend |
| Knowledge lives in one person's head | Rule metadata: ATT&CK mapping, FP notes, triage steps |
| Staging vs. production drift | CI/CD deploys exactly what's in `main` |

## Anatomy of a good detection

A detection is more than a query. Store it with everything an analyst needs:

```yaml
title: Encoded PowerShell command line
id: 2f0c4a3e-0000-4000-8000-000000000001   # generate a real UUID per rule
status: test
description: Detects PowerShell started with an encoded command, often used to hide payloads.
author: KuribohS
date: 2026-12-06
tags:
  - attack.execution
  - attack.t1059.001
logsource:
  category: process_creation
  product: windows
detection:
  selection_img:
    Image|endswith:
      - '\powershell.exe'
      - '\pwsh.exe'
  selection_cli:
    CommandLine|contains:
      - ' -enc '
      - ' -EncodedCommand '
  condition: selection_img and selection_cli
falsepositives:
  - Some management agents and installers use encoded commands
level: medium
```

The `falsepositives` field is the analyst's best friend — and it should be updated every time triage
closes an alert as benign.

## A minimal repository layout

```text
detections/
├── rules/
│   ├── windows/
│   ├── identity/
│   └── cloud/
├── tests/              # sample events that MUST / MUST NOT match
├── docs/               # triage guides linked from rules
└── .github/workflows/
    └── validate.yml    # lint + convert + test on every PR
```

## The lifecycle

```mermaid
flowchart LR
    I[Idea / incident lesson] --> W[Write rule + tests]
    W --> PR[Pull request + review]
    PR --> CI[CI: lint, convert, test]
    CI --> S[Deploy to staging / audit mode]
    S --> T[Tune on real data]
    T --> P[Promote to production]
    P --> M[Monitor FP rate]
    M -->|drift / FPs| W
```

!!! tip "Start small"
    You don't need the full pipeline on day one. Step one is simply: **export your existing rules into a
    Git repo.** Step two is requiring a pull request to change them. Tests and automated deployment come later.

## Common pitfalls

- **Testing only the positive case.** Always include events that must *not* match.
- **No owner.** Every rule needs someone who answers for its false-positive rate.
- **Converting blindly.** Sigma conversion is good, not perfect — review the generated backend query.
- **Never retiring rules.** Dead rules cost money and attention. Review yearly.

## Further reading

- [SigmaHQ](https://github.com/SigmaHQ/sigma) — the rule format and community rule set
- [MITRE ATT&CK](https://attack.mitre.org/) — for mapping and coverage
