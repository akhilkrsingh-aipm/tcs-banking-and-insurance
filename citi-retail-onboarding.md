# Citi — US Retail Digital Checking \& Savings Onboarding

### Product Owner · End-to-end onboarding ownership · TCS

## Product

Digital onboarding for US retail **checking and savings accounts**, serving both **new-to-bank** and **existing** Citi customers: capturing and validating customer information, coordinating identity and KYC checks, routing to a decision and opening the account.

## Problem

Customers were dropping off during onboarding, submitting incomplete or inconsistent information, and some applications needed manual intervention, slowing turnaround. The objective was to reduce friction and incomplete applications and improve completion and processing efficiency, while keeping every required verification and compliance control.

## What I owned

* The onboarding **backlog and its prioritisation**.
* Writing and refining **epics, features and user stories**; sprint planning and refinement with engineering.
* Working with **business, compliance and operations** stakeholders.
* **Weekly product performance reviews** using dashboards and BI reports.
* Production issues and continuous improvement.

## How I ran product performance

Every week I compared trends across reporting periods, investigated any deterioration and drilled into **stage-by-stage funnel drop-offs and the reasons behind them**. I tracked seven indicators:

|Indicator|What it told me|
|-|-|
|Application completion / conversion|How many customers finished the journey|
|Abandonment / drop-off|Where they left|
|Average onboarding turnaround time|How fast the process ran|
|KYC success / exception rate|Where verification created friction|
|Manual review / intervention rate|How much operational effort applications needed|
|First-time-right / incomplete applications|Application quality and rework|
|Complaints / support contacts|Friction the funnel didn't show|

## What we changed

The funnel analysis pointed to four improvement areas, which I translated into backlog work:

1. **Fewer screens and steps** in the journey
2. **Simpler forms and less repeated data entry**
3. **Clearer instructions and validation messages**
4. **Save-and-resume**, so customers didn't have to restart

## Outcome

We reviewed the same seven indicators after each release. **Across successive releases, all seven moved in the right direction, and the improvement was sustained.** I don't quote percentages without the original reporting data.

## The trade-off I managed

Conversion versus compliance. The aim was to remove *avoidable* friction from data capture and journey design while preserving every required identity, KYC and compliance check. Changes that touched controls went through compliance and operations first.

## Reference design (how such a platform typically works — not Citi's actual implementation)

```
Customer web/mobile → channel/API layer → onboarding application (capture, validation, save/resume, status)
→ workflow/orchestration → identity/KYC · fraud/risk · compliance screening · customer data reuse
→ decision (approve / decline / manual review) → core banking account creation → confirmation
Cross-cutting: application state, audit, security, monitoring, analytics
```

[← ](README.md)Overview

