# MetLife — Self-Service and Claims Digitisation (US Life \& Dental)

### Product Owner, end to end · Feb 2022 – Jan 2023 · TCS

## Problem

Policyholders moved between portals and waited on manual responses. Dental providers phoned to check eligibility, struggled to see benefits and limits, and resubmitted claims because of missing or incorrect information.

## Discovery

Business requirements were the starting point, not the full problem. I combined them with stakeholder and operations input, customer and provider feedback, workflow analysis, application analytics and claims data to set baselines and find bottlenecks.

## What I owned

Roadmap and MVP scope · epics, stories and acceptance criteria · backlog · close work with UAT · release coordination with Release Management · post-launch outcomes.

## MVP

Policy and coverage lookup · digital service requests · eligibility and benefits lookup · digital claim submission · automated validation · claim tracking · downstream claims integration.

## Later releases: AI with people in control

Document classification, field extraction, validation against claim and policy data, and detection of missing or inconsistent information, using pre-trained models configured for insurance documents. **Claims teams kept final decisions** and reviewed low-confidence, complex and disputed cases. Also: exception routing, proactive notifications and personalised reminders.

## Rollout and measurement

Pilot → phased rollout → broad production. Tracked claims turnaround, manual intervention, extraction and classification accuracy, first-time-right submissions, resubmissions, eligibility-check time, self-service adoption and satisfaction. Most indicators improved across releases.

## What I'd do differently

Set AI benchmarks before release, measure precision and recall by document type, and feed reviewer corrections back into evaluation.

## Reference design (how such a platform typically works — not MetLife's actual implementation)

```
Policyholders / dental providers → self-service experience → identity and access
→ policy, coverage, eligibility and benefits services → claims submission and workflow
→ document intelligence: classify, extract, validate → rules, completeness checks, exception routing
→ human review for exceptions and final decisions → downstream claims processing → status and notifications
```

[← Overview](README.md)

