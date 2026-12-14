# Continuous Compliance Readiness

An open dataset that rates how ready each requirement in three common security frameworks is for continuous compliance, explains why many are not ready, and suggests a measurable restatement for each.

Frameworks covered:

- PCI DSS v4.0.1 (Requirements 1 to 12)
- ISO/IEC 27001:2022 Annex A (controls 5.1 to 8.34)
- SOC 2 Trust Services Criteria (2017 criteria, 2022 revised points of focus)

## Why this exists

Continuous compliance means a system checks control state all the time, from live evidence, instead of an auditor sampling it once a year. Most framework requirements were written for periodic, human-led audits. Many cannot be checked by a machine as written, because they depend on intent, judgment, a calendar interval or a document rather than a measurable state. This project finds those requirements, says why, and proposes wording a machine could verify.

## Method

For each requirement:

1. Record its id and a short paraphrase written by the maintainers. No framework text is copied.
2. Identify what evidence a system could collect continuously, and from where (cloud API, identity provider, configuration management, logs, ticketing).
3. Rate readiness on the scale below.
4. Tag each reason it falls short with one or more gap codes.
5. Write a measurable restatement: an observable state, a threshold and a check frequency.

Ratings reflect the requirement as written, not any organization's implementation.

## Rating scale

| Rating | Meaning |
|---|---|
| `machine-verifiable` | A system can confirm compliance from live state with no human judgment. |
| `partial` | Some of it can be checked continuously; the rest needs a person or a document. |
| `human-judgment` | It depends on intent, adequacy or context that only a person can assess. |

## Gap codes

| Code | Meaning |
|---|---|
| `PERIODIC` | Tied to a calendar interval ("at least annually", "periodically") instead of a state that is always true. |
| `JUDGMENT` | Uses words like "appropriate", "adequate" or "as needed" with no test. |
| `NO-THRESHOLD` | No measurable limit, count or time bound. |
| `DOC-EVIDENCE` | Evidence is a policy, plan or record of a meeting, not a system state. |
| `SCOPE` | What is in scope is not defined well enough to enumerate. |
| `OUTCOME-ONLY` | States a goal with no observable control behind it. |

## Data layout

```
data/
  pci-dss-4.0.1/      req-01.yaml ... req-12.yaml
  iso27001-2022/      a5-organizational.yaml, a6-people.yaml, a7-physical.yaml, a8-technological.yaml
  soc2-tsc/           cc1.yaml ... cc9.yaml, a1.yaml, c1.yaml, pi1.yaml, p.yaml
```

## Entry format

```yaml
- id: "A.5.18"
  framework: iso27001-2022
  paraphrase: "Grant, review, change and remove access rights according to the access policy."
  readiness: partial
  evidence:
    - signal: "Accounts with no matching approved request or role assignment"
      source: "Identity provider and ticketing system"
    - signal: "Access still active after the person's end date"
      source: "HR system joined to identity provider"
  gaps: [PERIODIC, DOC-EVIDENCE]
  why: "Review happens at set intervals and the evidence is a signed review record, not current access state."
  restatement: "Every active account maps to an approved role, and access for leavers is removed within 24 hours, checked daily."
```

## Copyright

PCI DSS, ISO/IEC 27001 and the SOC 2 Trust Services Criteria are copyrighted by their publishers. This repository contains only requirement identifiers and original paraphrases and analysis. Read the official documents for the actual requirement text.

## Status

Work in progress. Ratings are added a few requirements at a time. Issues and pull requests that challenge a rating are welcome.
