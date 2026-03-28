# FORTRESS — Identity & Access Governance Review Platform

Structured reviews of identity and access posture for academic and portfolio demonstration. FORTRESS focuses on **least privilege**, **periodic access review** simulation, and **governance-ready documentation** aligned with common enterprise IAM practices.

---

## Summary

FORTRESS models how organizations validate that directory accounts, role assignments, and approval workflows match policy. The work product is **analyst-ready findings** and **remediation tracking** artifacts suitable for governance or internal audit conversations.

---

## Problem statement

- Access listings often drift from intended roles (stale groups, excessive privileges, inconsistent naming).
- Periodic reviews are hard to evidence without clear samples, criteria, and documented outcomes.
- Teams need a repeatable way to **sample users and groups**, **flag anomalies**, and **tie recommendations** to control objectives (e.g., least privilege, segregation of duties awareness).

---

## Scope & objectives

1. Review directory-style access listings (exported or simulated) for **privilege concentration** and **role inconsistency**.
2. Run **simulated periodic access reviews**: validate that approvals and tickets exist where policy requires them.
3. Produce **structured reports**: anomalies, recommended remediations, and traceability for follow-up.

---

## Methodology

| Phase | Activities |
| --- | --- |
| **Inventory** | Collect user, group, and role-assignment views; normalize into review worksheets. |
| **Anomaly detection (manual / rules)** | Flag dormant high-privilege accounts, shared/generic roles, and users with overlapping sensitive access. |
| **Review simulation** | Cross-check sampled changes against approval workflow evidence (tickets, timestamps). |
| **Reporting** | Document findings in a consistent format: severity, evidence, owner, suggested remediation. |

---

## Tools & techniques

- **Spreadsheets / structured tables** for access matrices and sampling.
- **Policy-aligned checklists** (least privilege, need-to-know, periodic review).
- **Documentation templates** for governance transparency and remediation tracking.

*(No live production directory is required for this portfolio project; samples may be anonymized or synthetic.)*

---

## Deliverables

- Access review **findings summary** (sample format in [`docs/sample-findings-outline.md`](docs/sample-findings-outline.md)).
- **Remediation tracking** table structure (owner, due date, status).
- Optional: anonymized screenshots or redacted excerpts where allowed.

---

## Outcomes (what “good” looks like)

- Clear **separation between** “compliant,” “needs review,” and “remediate” items.
- Findings that an interviewer can trace from **evidence → conclusion → action**.
- Artifacts that reinforce resume bullets on **IAM**, **access reviews**, and **governance**.

---

## Repository map

```
.
├── README.md                 # This file
└── docs/
    └── sample-findings-outline.md
```

---

## Interview talking points

- How you **sample** users and groups without reviewing every account every time.
- How you **validate** approval workflow evidence under time constraints.
- How you **communicate** risk to technical and non-technical stakeholders through documentation.

---

## Disclaimer

This repository supports **education and job-search portfolio** use. It does not describe access to any specific employer or university production system. All examples are illustrative or anonymized.

---

## Author

**Mehul Nikumbh** — MS Information Systems (Cybersecurity), CSULB  
GitHub: [@mehulnikumbh19](https://github.com/mehulnikumbh19)
